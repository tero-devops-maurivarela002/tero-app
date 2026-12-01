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
| **Sprints 3 a 5** (desde el 17/11): AWS, Terraform, CD, observabilidad, informes y documentación final | Desde el 17/11, con permiso del autor, **creó las ramas, los commits y los PRs** directamente (siguiendo ADR-001: `feature/DEVOPS-XX-...` a `develop`). Escribió el Terraform, los scripts de CD, la Lambda, los runbooks, los informes y esta documentación. Los commits llevan el trailer `Co-Authored-By: Claude`. | **Revisó cada PR archivo por archivo** (con la segunda cuenta de GitHub, como pide la branch protection) y le preguntó a la IA lo que no entendía o le parecía raro antes de aprobar, decidió cuándo mergear, manejó el lab de AWS Academy (credenciales, prender/apagar, aprobaciones de prod), confirmó los mails de SNS, sacó las capturas de evidencia y movió las tareas en Jira. |

En todos los sprints la IA también se usó para:

- **Guías paso a paso** para probar cada cambio localmente (`docker compose`, tests, `terraform test`) y para hacer las tareas en AWS que solo puede hacer el autor (prender el lab, actualizar credenciales, aprobar en prod, revisar la consola, disparar alarmas a propósito).
- **Explicar conceptos** y el porqué de cada decisión. Varias decisiones se discutieron entre el autor y la IA antes de tomarlas (por ejemplo, alternativas, costos y límites de AWS Academy), y la elección final fue del autor.
- **Diagnosticar errores** a partir de logs del pipeline o de AWS.

Cómo se verificó cada resultado: con el pipeline (tests, Gitleaks, Semgrep, Trivy, Sonar, Checkov), `terraform plan`/`apply` real, Newman contra cada ambiente, alarmas disparadas a propósito y las capturas de `docs/evidencias/`.

## Errores de la IA y cómo se detectaron

La IA se equivocó varias veces. Todos estos errores los frenó el pipeline o una prueba real, no llegaron a prod, y están en las [lecciones aprendidas](lecciones-aprendidas.md):

- Para que SonarCloud no corriera en `release/*`, salteó el **job** entero; GitHub salteó también todo lo que dependía de él y `deploy-test` no corrió (PR #29). Se corrigió salteando los pasos (#30).
- El deploy a prod esperaba con `services-stable`, que vuelve antes de que el rollout termine; con 2 tareas por servicio fallaba aunque el deploy estaba bien (#32).
- Las reglas de Semgrep que eligió no detectaron un XSS en ui y admin; apareció en una revisión manual.
- Asumió que se podía usar Cloud Map en AWS Academy; el primer `apply` lo desmintió y se cambió a un ALB interno (ADR-003).

## Riesgos que se tuvieron en cuenta

- **Alucinaciones:** la IA afirmó cosas falsas (ver los errores de arriba); por eso nada se dio por bueno sin una prueba real.
- **Privacidad:** no se guardaron credenciales ni datos personales en los repos ni en la memoria de la herramienta.
- **Propiedad intelectual:** el código base de Tero es el que entregó la cátedra; lo que agregó la IA quedó identificado en git y revisado en un PR. Las dependencias y las GitHub Actions de terceros se declaran con versión fija (las actions, por SHA).
- **Sesgos:** las propuestas de la IA se contrastaron con lo visto en clase y con la documentación oficial, y para cada herramienta se compararon alternativas antes de elegir (ver los ADRs).

## Criterios

- La IA propone, escribe y explica; **el autor revisa, decide, mergea y puede justificar cada cambio** en la defensa.
- Nada se da por bueno sin una prueba real: el pipeline, un `terraform plan`/`apply`, una corrida de Newman, una alarma disparada o una captura.
- Ninguna credencial quedó en el repo, en los PRs ni en la memoria del proyecto de Claude. Las credenciales temporales del lab, si se pegaron en el chat para diagnosticar, vencen solas a las pocas horas.
- Cada cambio de la IA está identificado en git (trailer `Co-Authored-By: Claude` en los commits desde el Sprint 3) y pasó por un PR revisado.
