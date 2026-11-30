# Runbook: rollback (volver a la versión anterior)

- **Tarea:** DEVOPS-55
- **Relacionado:** [despliegue-dev.md](../cd/despliegue-dev.md) (cómo funciona el CD), [promocion.md](../cd/promocion.md) (test y prod), [rotación de secretos](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/runbooks/rotacion-de-secretos.md) (el otro runbook de "Hacer"), runbooks de alertas de [disponibilidad](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/runbooks/alerta-disponibilidad.md) y [errores/latencia](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/runbooks/alerta-errores-y-latencia.md)

## Cuándo hacer rollback

Después de un deploy, si pasa alguna de estas cosas (son los disparadores que se vieron en clase, T03.0):

- Salta la alarma de **errores 5xx** o de **latencia p95** y empezó justo con el deploy.
- Salta la alarma de **disponibilidad** (`HealthyHostCount < 1`) o las tareas nuevas arrancan y se caen.
- El smoke test o Newman del pipeline falla contra el ambiente.
- Un usuario reporta que algo que andaba dejó de andar.

Regla: **primero se vuelve atrás, después se investiga.** Volver a una versión que ya anduvo tarda unos minutos; arreglar el bug en caliente puede tardar horas.

## Por qué el rollback es seguro en Tero

- Cada versión es una imagen en ECR con **tag = SHA del commit**, y los repositorios son **IMMUTABLE**: `tero/ui:<sha>` es siempre la misma imagen. Volver a un SHA es volver exactamente a lo que corría.
- ECR guarda las **últimas 30 imágenes** de cada servicio (lifecycle policy de tero-infra).
- El despliegue cambia **solo la imagen** de la task definition: variables, secretos, logs y CPU/memoria quedan como los dejó Terraform.
- ECS hace *rolling update* con `minimum_healthy_percent = 100`: las tareas viejas no se bajan hasta que las nuevas están sanas, así que **no hay corte**.
- Ya hay un rollback **automático**: el *deployment circuit breaker* de ECS. Si las tareas nuevas no llegan a arrancar, ECS vuelve solo a la revisión anterior (y el job de deploy falla avisando). El rollback manual es para el caso en que la versión nueva **arranca pero anda mal**.

## Paso 1. Encontrar la versión a la que se vuelve

Cualquiera de estas tres formas da el SHA completo (40 caracteres):

1. **GitHub → Deployments** (o *Environments* → `dev`/`test`/`production`): cada deploy del CI queda registrado con su commit. El anterior al actual es el que se busca.
2. **Historial de la rama del ambiente** (`develop` = dev, `release/*` = test, `main` = prod):
   ```bash
   git log --first-parent --format='%H %s' -5 origin/develop
   ```
   En `main` el SHA de la imagen es el del **segundo padre** del merge (la release), no el del merge: `git log --first-parent --format='%H %P %s' -5 origin/main` y usar el segundo hash de `%P`.
3. **ECS** (lo que corrió de verdad), en CloudShell:
   ```bash
   AMB=dev   # dev | test | prod
   for rev in $(aws ecs list-task-definitions --family-prefix tero-$AMB-ui --sort DESC \
                  --max-items 5 --query 'taskDefinitionArns[]' --output text); do
     echo "${rev##*/} $(aws ecs describe-task-definition --task-definition "$rev" \
       --query 'taskDefinition.containerDefinitions[0].image' --output text | sed 's/.*://')"
   done
   ```
   La primera línea es la versión actual; la siguiente con **otro SHA** es la anterior (puede haber dos revisiones seguidas con el mismo SHA: es el apply de Terraform registrando una revisión equivalente, no es un deploy).

En **test y prod** volver solo a un SHA que **ya haya estado en ese ambiente**: así se respeta la promoción dev → test → prod (esa imagen ya pasó por todos los gates).

## Paso 2. Hacer el rollback

### Opción A (recomendada): workflow "Rollback" de GitHub Actions

1. tero-app → **Actions** → **Rollback** → **Run workflow** (rama `develop`).
2. `ambiente`: `dev`, `test` o `prod`. `sha`: el SHA completo del paso 1.
3. En **prod** el job queda en *Waiting*: un revisor del environment `production` toca **Review deployments → Approve** (la misma aprobación manual que un deploy normal).
4. El workflow:
   - valida que el SHA tenga 40 caracteres;
   - anota en el resumen del run desde qué versión se vuelve;
   - corre `scripts/desplegar-ecs.sh <amb> <sha>`, que **verifica que las 6 imágenes existan en ECR** antes de tocar nada, registra las revisiones nuevas, espera a que los 6 servicios queden estables y con el rollout `COMPLETED`, y hace el smoke test (`/health`, `/`, `/api/catalog/products`);
   - corre Newman (carpeta de solo lectura) contra el ambiente.
5. Usa el mismo grupo de concurrencia que el deploy del CI (`deploy-<amb>`): si hay un deploy corriendo, el rollback espera a que termine en lugar de pisarlo.

Requisito: los secrets `AWS_*` del repo tienen que estar al día (en AWS Academy vencen en cada sesión del lab; ver *Procedimiento C* del runbook de rotación).

### Opción B: el mismo script desde CloudShell

Si GitHub Actions no está disponible (o los secrets vencieron y no hay tiempo de actualizarlos):

```bash
git clone https://github.com/tero-devops-maurivarela002/tero-app.git && cd tero-app
./scripts/desplegar-ecs.sh dev <sha-anterior>     # o test / prod
```

Hace exactamente lo mismo que la opción A (sin la aprobación de prod: usarlo en prod solo en una emergencia y dejarlo anotado).

### Opción C: volver a la revisión anterior de la task definition (consola o CLI)

Es la forma "nativa" de ECS y sirve para **un solo servicio** (por ejemplo, si solo se rompió `checkout`):

- **Consola:** ECS → Clusters → `tero-<amb>` → Services → el servicio → **Update service** → *Revision*: la anterior → **Update**.
- **CLI:**
  ```bash
  aws ecs update-service --cluster tero-dev --service checkout --task-definition tero-dev-checkout:<revisión-anterior>
  aws ecs wait services-stable --cluster tero-dev --services checkout
  ```

Ojo: una revisión vieja tiene **toda** la configuración vieja, no solo la imagen. Si en el medio hubo un `terraform apply` que cambió variables o secretos, se vuelven atrás también. Por eso las opciones A y B (que cambian solo la imagen) son las preferidas. Además, el pipeline de Terraform toma el `image_tag` de `tero-<amb>-ui`: si se volvió atrás un servicio que no es `ui`, el próximo apply lo deja otra vez en el SHA de `ui`.

## Paso 3. Verificar

- El run del workflow quedó verde (smoke test + Newman).
- ECS → el servicio → *Deployments*: el `PRIMARY` es la revisión nueva con el SHA anterior y está `COMPLETED`.
- CloudWatch → dashboard `tero-<amb>-operacion`: los 5xx y la latencia vuelven a lo normal; la alarma pasa a **OK** (puede tardar unos minutos, por los períodos de evaluación).

## Paso 4. Después del rollback (importante)

El rollback es un **parche de emergencia**: el código malo sigue en la rama.

- **Dev:** el próximo merge a `develop` despliega la punta de la rama otra vez. Hay que **revertir el PR** que trajo el problema (*GitHub → el PR → Revert*, que abre un PR nuevo con `git revert`) o mergear el arreglo. El revert pasa por todo el pipeline (tests, Trivy, Sonar, Newman) como cualquier cambio.
- **Test y prod:** la corrección sigue Git Flow (ADR-001): arreglo en `develop` → nueva `release/*` → test → `main` → prod, o un `hotfix/*` desde `main`.
- **Terraform no pisa el rollback:** el pipeline de tero-infra toma el `image_tag` de la última revisión de `tero-<amb>-ui`, o sea, la versión a la que se volvió. Si se corre `terraform apply` a mano, pasarle ese mismo SHA (`-var="image_tag=<sha>"`).
- **Base de datos:** Tero no tiene migraciones de esquema versionadas; un rollback de imagen no toca los datos. Si en el futuro una versión cambia el esquema, el rollback tiene que ser compatible con el esquema nuevo (migraciones *expand/contract*).
- Anotar el incidente: qué se vio, a qué SHA se volvió, link al run del rollback y al PR de la corrección.

## Resumen para la defensa ("volvé a la versión anterior")

1. Buscar el SHA anterior: **Deployments** del repo o `git log --first-parent origin/develop`.
2. **Actions → Rollback → Run workflow** → ambiente + SHA (en prod, aprobar).
3. Esperar el verde (smoke + Newman) y mostrar en ECS que corre la imagen `:<sha-anterior>`.
4. Explicar que funciona porque las imágenes son inmutables con tag = SHA, y que después se revierte el PR para que el próximo deploy no vuelva a traer el bug.
