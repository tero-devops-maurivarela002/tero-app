# ADR-009: Cuántos pipelines hay y por qué

- **Estado:** Aceptado
- **Fecha:** 30/11/2026 (documenta decisiones tomadas en los Sprints 2 a 5)
- **Decisores:** Mauricio Varela
- **Tareas relacionadas:** DEVOPS-25, DEVOPS-27, DEVOPS-28, DEVOPS-29, DEVOPS-45, DEVOPS-55

## Contexto

La letra pide pipelines para **dev, test y prod** con build, tests, calidad, seguridad, publicación de imagen y deploy, **quality gates entre ambientes** y todo como código. Hay dos repos ([ADR-001](ADR-001-estrategia-de-branching.md)): la aplicación y la infraestructura. Había que decidir cuántos workflows tener, cómo dividirlos y cómo se encadenan.

## Decisión

Cuatro workflows en total, dos por repo:

| Repo | Workflow | Cuándo corre | Para qué |
|---|---|---|---|
| tero-app | **`ci.yml`** (CI/CD) | cada PR y cada push a `develop`, `release/*` y `main` | todos los gates, la imagen y el deploy al ambiente de la rama |
| tero-app | **`rollback.yml`** | a mano (*Run workflow*) | volver un ambiente a un SHA anterior |
| tero-infra | **`terraform.yml`** | cada PR y cada push a `develop` y `main`, o a mano | validar, escanear (Checkov) y aplicar la infraestructura |
| tero-infra | **`terraform-ambiente.yml`** | lo llama `terraform.yml` (reutilizable) | plan/apply/destroy de **un** ambiente |

### Por qué **un solo** workflow de CI/CD para los tres ambientes en tero-app

- **Los gates son `needs`:** si `gitleaks` falla, nada de lo que viene después corre. Con un workflow de CI y otro de CD separados, el CD tendría que dispararse con `workflow_run` y volver a averiguar si el CI pasó y para qué SHA; con `needs` lo garantiza GitHub.
- **Una sola vista por commit:** en un run se ve todo el camino de un SHA, desde el primer gate hasta el deploy. Es lo que se muestra en la defensa cuando hay que diagnosticar un pipeline rojo.
- **La rama elige el ambiente** (`if:` por rama): `develop` → dev, `release/*` → test, `main` → prod. Es Git Flow puesto en el pipeline, sin tres archivos casi iguales que mantener sincronizados.
- **Los mismos gates en todos los ambientes:** si existieran `ci-dev.yml`, `ci-test.yml` y `ci-prod.yml`, alguien podría agregar un control en uno y olvidarse del resto.

### Por qué los jobs están separados así (y no en uno solo)

- **Un job por etapa, con nombre propio** (`gitleaks`, `semgrep`, `trivy-fs`, `sonarcloud`, `integration`, `docker-build`, `deploy-*`…): cuando algo falla, el nombre del job ya dice qué etapa fue. Cada uno es un *required check* distinto en los rulesets.
- **En paralelo lo que no depende entre sí** (`build-test`, `semgrep` y `trivy-fs`; después `sonarcloud` e `integration`): el pipeline tarda lo que tarda la rama más larga, no la suma.
- **`gitleaks` primero:** si hay un secreto, no tiene sentido gastar minutos en compilar; además es lo más barato.
- **Matrix por servicio** en `build-test` y `docker-build`: los 6 servicios (4 lenguajes) corren a la vez y el log de cada uno queda separado.
- **El deploy de cada ambiente es un job propio** con su `environment` de GitHub: así queda el historial en *Deployments* y prod puede pedir aprobación sin frenar al resto.

### Por qué **rollback** es un workflow aparte

Se dispara a mano, en una emergencia, con un SHA elegido por una persona. Meterlo en `ci.yml` mezclaría lo que corre solo con lo que decide alguien, y haría más difícil leer el pipeline principal. Comparte el grupo de concurrencia `deploy-<amb>` con el CI, así nunca pisa un deploy en curso.

### Por qué la infraestructura tiene **su propio** pipeline

- Está en otro repo, cambia con otro ritmo y con otro riesgo (un `apply` mal revisado puede borrar la base; un deploy de app, no).
- Usa otras herramientas (`terraform fmt/validate/test`, Checkov) y su propio lock (el state en S3).
- **Workflow reutilizable por ambiente** (`terraform-ambiente.yml`): los tres ambientes hacen exactamente lo mismo (init, plan, apply, db-init), solo cambian los valores. Se escribe una vez y se llama tres veces; prod agrega la aprobación con su `environment`.

## Alternativas consideradas

- **Un workflow por ambiente** (`dev.yml`, `test.yml`, `prod.yml`): cada archivo es más corto, pero se triplican los gates y es fácil que diverjan.
- **CI y CD separados con `workflow_run`:** separa responsabilidades, pero pierde el encadenamiento con `needs`, complica saber qué SHA desplegar y parte en dos la vista de un commit.
- **Un solo job grande** con todos los pasos: más simple de escribir, pero no se paraleliza, un fallo no dice qué etapa fue y no se puede marcar cada gate como *required check*.
- **Infraestructura y aplicación en el mismo pipeline:** un cambio de código dispararía un `plan` y uno de infra reconstruiría imágenes; además se mezclan permisos y riesgos.

## Consecuencias

- `ci.yml` es largo (~850 líneas). Se compensa con un comentario al principio que resume las etapas y con nombres de job claros.
- Un cambio en un gate aplica a los tres ambientes a la vez (es lo que se busca).
- Los gates entre ambientes (`verificar-gate.sh`) consultan la API de Actions por SHA, porque test y prod corren en **otros** runs (otra rama) que el de dev ([ADR-004](ADR-004-promocion-de-la-misma-imagen.md)).
- Hay que evitar mergear app e infra a la vez: los dos pipelines tocan el mismo ambiente ([lecciones aprendidas](../lecciones-aprendidas.md)).
