# Lecciones aprendidas

- **Tarea:** DEVOPS-54
- **Período:** 03/11/2026 al 07/12/2026 (5 sprints de una semana, Scrum en Jira)

Lo que salió bien, lo que costó y lo que haríamos distinto. Cada lección dice **qué pasó** y **qué cambió** después, con el link a la evidencia cuando la hay.

## 1. Lo que salió bien

- **Una tarea de Jira = una rama = un PR.** Con la clave en la rama (`feature/DEVOPS-XX-...`) y en los commits, el historial cuenta la evolución del proyecto y el tablero se puede auditar contra GitHub. Hizo fácil retomar después de días sin tocar el proyecto.
- **Build once, deploy many** ([ADR-004](adr/ADR-004-promocion-de-la-misma-imagen.md)). La release `b92e060` pasó por dev, test y prod sin reconstruirse; cada ambiente exigió el verde del anterior para ese SHA. El rollback quedó casi gratis: volver a desplegar un SHA que ya está en ECR.
- **Excepciones en el código, al lado de lo que exceptúan** (`.trivyignore`, `#checkov:skip`, `.gitleaks.toml`). Se revisan en el mismo PR y el informe de seguridad las resume en vez de inventarlas al final.
- **Probar las restricciones de AWS Academy antes de diseñar.** La prueba de logs con `LabRole` (DEVOPS-47, en el Sprint 2) confirmó a tiempo que la observabilidad con CloudWatch era posible.
- **Runbooks escritos al construir, no al final.** Cada alarma tiene su runbook desde el PR que la creó, y el de "prender el lab" se usó en cada sesión.

## 2. Lo que costó y qué cambiamos

| Qué pasó | Causa | Qué cambió |
|---|---|---|
| El primer `terraform apply` falló con `AccessDeniedException` en Cloud Map | AWS Academy no permite `servicediscovery`, que también necesita Service Connect | Descubrimiento de servicios con un **ALB interno** con un puerto por servicio ([ADR-003](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-003-ecs-base-de-datos-y-secretos.md)). Lección: validar los permisos del entorno antes de elegir la arquitectura. |
| Las credenciales de AWS del pipeline vencían en cada sesión del lab y el deploy fallaba en "Credenciales de AWS" o en `DescribeTaskDefinition` | Academy da credenciales temporales (~4 h) | Runbook [prender-el-lab.md](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/runbooks/prender-el-lab.md) con el orden exacto: secrets → Terraform → re-run del CI. |
| Después de recrear dev, catalog y carts quedaban caídos | La creación de las bases (`db-init`) era un paso manual que se olvidaba | El pipeline de Terraform corre `db-init` después de cada apply (idempotente). Lección: si un paso manual se repite, se automatiza. |
| Mergear un PR de app y uno de infra a la vez dejó revisiones de task definition cruzadas | El CD (app) y el apply (infra) registraban revisiones en paralelo | El CD compara la **imagen** que corre, no el número de revisión, y Terraform toma el `image_tag` de lo que ya corre. Regla de trabajo: **nunca mergear app e infra al mismo tiempo**. |
| SonarCloud falló en `release/1.0` con *"not allowed to access data from non main branches"* | El plan Free solo analiza la rama principal y los PRs | Sonar se saltea en `release/*` y `main` (ese SHA ya pasó el gate en `develop`). Primer intento: saltear el **job**, que hizo que GitHub salteara también todos los que dependían de él (deploy-test no corrió). Arreglo: saltear los **pasos**, no el job. Evidencia: `docs/evidencias/sprint4/DEVOPS-29-*.png`. |
| En prod (2 tareas por servicio) el deploy fallaba aunque había salido bien | `aws ecs wait services-stable` vuelve antes de que el rollout quede `COMPLETED` | `desplegar-ecs.sh` espera el `rolloutState` (PR #32). Lección: con más réplicas aparecen carreras que en dev no se ven. |
| Trivy daba 0 vulnerabilidades pero el escaneo de ECR avisó CRITICAL (zlib) y HIGH (openssl) en ui, admin y checkout | Bases de datos de CVEs distintas | `apk upgrade` en los Dockerfiles de Alpine (PR #37) y la confirmación de que dos escáneres independientes valen la pena ([ADR-005](adr/ADR-005-herramientas-de-calidad-y-seguridad.md)). |
| La imagen vieja `python:3.7-slim-buster` dio **0** hallazgos en ECR | Debian 10 ya no tiene soporte: el escáner no tiene datos, no es que esté limpia | Para probar la Lambda se usó una imagen soportada con CVEs conocidos. Lección: "0 vulnerabilidades" en un sistema sin soporte es falta de datos. |
| Semgrep no detectó un XSS almacenado (`innerHTML` sin escapar) en ui y admin | Las reglas configuradas no incluían JavaScript de navegador | Se corrigió con escape explícito y se recomienda sumar `javascript.browser` ([informe de seguridad](informe-seguridad.md)). Lección: las herramientas no reemplazan la revisión. |
| Sacar los secretos del código no alcanzó | Seguían en el historial de git (commit inicial) | Se **rotaron** todas las credenciales y el commit quedó como excepción documentada en Gitleaks. |
| Al principio, los cambios a `.github/workflows/` se copiaban a mano y un PR se mergeó sin su `ci.yml` | Restricción del entorno de trabajo con IA | Se pasó a crear ramas y PRs directamente, con revisión en el PR. |

## 3. Costos y el lab

- Un ambiente prendido cuesta: dev ~USD 2,5 por día, prod ~USD 10 por día (NAT por zona, Multi-AZ, 2 tareas por servicio).
- Regla que funcionó: **dev se destruye al terminar cada sesión; test y prod solo se prenden para probar una release** y se destruyen al terminar. ECR y la Lambda quedan. Con eso, el proyecto completo usó menos de un tercio del crédito de USD 50.
- Que todo esté en Terraform es lo que hace posible destruir y recrear sin miedo (*phoenix server*): dev se recreó desde cero en cada sesión con un solo workflow.

## 4. Qué haríamos distinto

1. **Usuarios de base por servicio desde el principio.** Hoy todos usan `retail_user`, dueño de las 3 bases (hallazgo abierto 6 del [informe de seguridad](informe-seguridad.md)): si se compromete un servicio, puede tocar las bases de los otros. Cambiarlo al final cuesta más que hacerlo al crear `db-init`.
2. **Capturas del tablero en las fechas pactadas.** La de mitad del Sprint 3 no se sacó a tiempo; quedó constancia en vez de reconstruirla.
3. **Cobertura de tests del código heredado.** El gate de Sonar exige 80 % en código nuevo (se llegó a 93 %), pero el total quedó en 39 %. Con más cobertura se podría pensar en Continuous Deployment.
4. **Carga con k6** para tener evidencia automática de la alarma de latencia.
5. **TLS de punta a punta** (ALB con certificado, `sslmode=require` hacia RDS, AUTH en Redis) en una cuenta con dominio propio.

## 5. Sobre el uso de IA

El proyecto se hizo con asistencia de IA (ver [uso-de-ia.md](uso-de-ia.md)). Lo que aprendimos: la IA acelera el armado, pero **cada cambio pasó por el pipeline y por una revisión**, y varias lecciones de esta lista (el job salteado de Sonar, la carrera del rollout, el XSS) aparecieron justamente al probar en el ambiente real lo que parecía correcto en el papel.
