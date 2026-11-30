# Uso de IA

- **Tarea:** DEVOPS-56
- **Alcance:** los dos repositorios (tero-app y tero-infra), el tablero de Jira y la documentación de la entrega.

La letra pide **citar las herramientas de IA y el contexto en que se usaron** (generación de código, documentación, corrección de errores, etc.). Este documento dice qué herramienta se usó, para qué en cada etapa, quién hizo qué y cómo se verificó cada resultado.

## Herramienta

**Claude** (Anthropic), a través de Claude Code (sesiones en la nube con acceso a los dos repos de GitHub) y de un proyecto de Claude con la letra del obligatorio, las presentaciones de clase y un documento de contexto con el plan de trabajo.

## Cómo se trabajó, por etapa

| Etapa | Qué hizo la IA | Qué hizo el autor |
|---|---|---|
| **Sprint 1** (03 al 09/11): assessment, branching, secretos, Dockerfiles | Tutor: explicó cada tarea y su porqué, propuso los cambios (Dockerfiles, `.env.example`, compose, ADR-001) como archivos o guías paso a paso. | Aplicó los cambios en su copia local, hizo los commits y los PRs (#7 a #9), configuró rulesets y CODEOWNERS en GitHub y cargó Jira. Un primer intento en que la IA abrió los PRs directamente (#4 a #6) se descartó: el autor prefirió hacerlos él para entender cada cambio. |
| **Sprint 2** (10 al 16/11): CI y gates de calidad y seguridad | Escribió el workflow de CI, los tests unitarios iniciales, la configuración de Gitleaks, Trivy, Semgrep y SonarCloud y su documentación; diagnosticó las fallas de los primeros runs. | Copió los archivos a su repo, commiteó y abrió los PRs (#10 a #17), creó las cuentas y tokens (SonarCloud), corrió la prueba de logs con `LabRole` en el lab. |
| **Sprints 3 a 5** (desde el 17/11): AWS, Terraform, CD, observabilidad, informes y documentación final | Desde el 17/11, con permiso del autor, **creó las ramas, los commits y los PRs** directamente (siguiendo ADR-001: `feature/DEVOPS-XX-...` a `develop`). Escribió el Terraform, los scripts de CD, la Lambda, los runbooks, los informes y esta documentación. Los commits llevan el trailer `Co-Authored-By: Claude`. | **Revisó cada PR** (con la segunda cuenta de GitHub, como pide la branch protection), decidió cuándo mergear, manejó el lab de AWS Academy (credenciales, prender/apagar, aprobaciones de prod), confirmó los mails de SNS, sacó las capturas de evidencia y movió las tareas en Jira. |

En todo el proyecto la IA también se usó para **explicar conceptos** (para la defensa) y **diagnosticar errores** a partir de logs del pipeline o de AWS.

## Uso por tarea

| Tarea(s) | Uso de la IA | Cómo se verificó |
|---|---|---|
| DEVOPS-21 assessment | Análisis del código de Tero y redacción del documento | Se levantó Tero con `docker compose` y se corrió Gitleaks sobre el historial |
| DEVOPS-17 ADR-001 | Comparación de estrategias y redacción | Revisión del autor contra la letra y lo visto en clase |
| DEVOPS-22, 23, 24, 30 | Dockerfiles multi-stage, `.dockerignore`, compose sin puertos, sacar secretos | `docker compose up` local y revisión en los PRs #7 a #9 |
| DEVOPS-25, 31, 32, 34, 38 | Workflow de CI, tests unitarios, configuración de las herramientas de seguridad y calidad | Runs del pipeline (incluido un run que falla a propósito con Gitleaks), quality gate de SonarCloud en verde |
| DEVOPS-41 a 45, 36, 26, 33, 35 | Módulos de Terraform, pipeline de Terraform, Checkov, ECR, Trivy image, secretos | `terraform test` sin AWS, `plan` en cada PR, `apply` real en dev, `terraform state pull` sin contraseñas |
| DEVOPS-27, 28, 29, 39 | CD a ECS, promoción entre ambientes, gates por SHA, colección de Newman | Promoción real de `b92e060` dev → test → prod con aprobación; Newman verde contra cada ambiente |
| DEVOPS-47, 48, 49, 50, 51 | Logs JSON, dashboard, alarmas y runbooks | Prueba con `LabRole` en el lab, consultas en Logs Insights, alarma disparada a propósito (mail de ALARM y de OK) |
| DEVOPS-46 | Lambda de alertas de ECR y sus tests | Tests unitarios en el pipeline y prueba real con una imagen vulnerable (mail recibido) |
| DEVOPS-37, 40 | Informes de seguridad y calidad, remediaciones | Re-escaneo de Trivy y ECR después de cada remediación; números de SonarCloud tomados de la consola por el autor |
| DEVOPS-52 a 55 | README, diagramas, ADRs, lecciones aprendidas, runbook y workflow de rollback | Diagramas renderizados con mermaid-cli; revisión del autor; workflow de rollback probado en dev |
| DEVOPS-12 (Jira) | Armado del backlog (épicas, tareas) y la asignación a sprints | Tablero revisado a mano; capturas de inicio y cierre |

## Errores de la IA y cómo se detectaron

La IA se equivocó varias veces. Todos estos errores los frenó el pipeline o una prueba real, no llegaron a prod, y están en las [lecciones aprendidas](lecciones-aprendidas.md):

- Para que SonarCloud no corriera en `release/*`, salteó el **job** entero; GitHub salteó también todo lo que dependía de él y `deploy-test` no corrió (PR #29). Se corrigió salteando los pasos (#30).
- El deploy a prod esperaba con `services-stable`, que vuelve antes de que el rollout termine; con 2 tareas por servicio fallaba aunque el deploy estaba bien (#32).
- Las reglas de Semgrep que eligió no detectaron un XSS en ui y admin; apareció en una revisión manual.
- Asumió que se podía usar Cloud Map en AWS Academy; el primer `apply` lo desmintió y se cambió a un ALB interno (ADR-003).

## Criterios

- La IA propone, escribe y explica; **el autor revisa, decide, mergea y puede justificar cada cambio** en la defensa.
- Nada se da por bueno sin una prueba real: el pipeline, un `terraform plan`/`apply`, una corrida de Newman, una alarma disparada o una captura.
- Ninguna credencial quedó en el repo, en los PRs ni en la memoria del proyecto de Claude. Las credenciales temporales del lab, si se pegaron en el chat para diagnosticar, vencen solas a las pocas horas.
- Cada cambio de la IA está identificado en git (trailer `Co-Authored-By: Claude` en los commits desde el Sprint 3) y pasó por un PR revisado.
