# El porqué de cada decisión

- **Tarea:** DEVOPS-57
- **Para qué:** en la defensa ("Explicar", 7 min) el auditor elige puntos de la entrega y pregunta **por qué se resolvió así** y **qué pasaría si cambian las condiciones**. Esta página junta todas las decisiones del proyecto, ordenadas por los criterios de la rúbrica, con una respuesta corta para cada pregunta. El detalle está en los [ADRs](../adr/README.md).

Cómo responder (en voz alta, en este orden): **1. el problema** (qué pedía la letra o qué observó el auditor) → **2. la decisión** → **3. qué alternativa se descartó y por qué** → **4. qué cambiaría si cambian las condiciones**.

Las condiciones que explican casi todo: **AWS Academy** (solo `LabRole`, sin Cloud Map, credenciales que vencen, USD 50 de crédito), **un integrante**, **5 semanas** y **repos públicos** en GitHub Free.

## Gestión del proyecto

| Decisión | Por qué | Descartado | ¿Y si cambia...? |
|---|---|---|---|
| **Scrum en Jira, sprints de 1 semana** | La letra pide capturas al inicio, mitad y cierre; con sprints semanales cada semana cierra un bloque (CI, infra, ambientes, docs) y se ve la evolución. Una tarea de Jira = una rama = un PR | Kanban (no da cortes claros para las capturas), Trello o GitHub Projects | Con un equipo más grande: sprints de 2 semanas, estimación y velocidad para planificar |
| **Clave de Jira en la rama y en el commit** (`feature/DEVOPS-XX`, `DEVOPS-XX: ...`) | Trazabilidad: desde una tarea se llega al código y desde el código a la tarea | Ramas sin convención | — |

## Gestión de código y ramas ([ADR-001](../adr/ADR-001-estrategia-de-branching.md))

| Decisión | Por qué | Descartado | ¿Y si cambia...? |
|---|---|---|---|
| **Dos repos** (app e infra) | Cambian con distinto ritmo y riesgo, usan herramientas distintas, y la rúbrica valora la separación de componentes | Monorepo (`app/`, `infra/`): más simple, pero cada cambio dispararía los dos pipelines | Con un solo equipo muy chico, un monorepo con filtros de paths también serviría |
| **Git Flow** (`develop` → dev, `release/*` → test, `main` → prod) | El nombre de la rama dice qué ambiente despliega: es la trazabilidad que el auditor pidió (observación E) | GitHub Flow (el mapeo a ambientes queda en tags); trunk-based (pide feature flags y mucha cobertura de tests, que Tero no tenía) | Con más madurez (cobertura alta, deploys diarios) → trunk-based con feature flags |
| **Branch protection + CODEOWNERS + 2.ª cuenta** | La letra exige un revisor distinto del autor; siendo uno solo, la revisión se hace desde una segunda cuenta | Sin revisión obligatoria | Con equipo real, CODEOWNERS por carpeta (infra, seguridad) |
| **Repos públicos** | GitHub Free no aplica rulesets en repos privados de una organización | Privados sin protección | Con plan pago, privados |
| **Release a `main` solo con merge commit** | `gate-prod` toma el SHA de la release del 2.º padre del merge | Squash (pierde el padre: `gate-prod` falla) | — |

## Contenedores y despliegue

| Decisión | Por qué | Descartado | ¿Y si cambia...? |
|---|---|---|---|
| **Dockerfiles multi-stage** | La imagen final no lleva compiladores ni dependencias de desarrollo: menos MB y menos CVEs (observación B) | Un solo stage | — |
| **Bases mínimas:** `distroless` (Go), `node:alpine` (Node), `python:slim` (Python) | Distroless no tiene shell ni gestor de paquetes (superficie mínima); catalog usa `base` porque necesita glibc (SQLite con CGO); Node y Python necesitan su runtime | Imágenes completas (`node`, `python`) | Si un CVE no tiene parche en distroless, no se puede instalar nada: queda como excepción documentada |
| **Usuario no-root** | Si comprometen el proceso, el atacante no es root en el contenedor | Correr como root | — |
| **Sacar npm/yarn de la imagen final de Node + `apk upgrade`** | Tenían CVEs HIGH propios y no se usan en ejecución; `apk upgrade` trae parches publicados después de la imagen base (lo avisó ECR) | Dejar la imagen oficial tal cual | — |
| **ECS Fargate** ([ADR-003](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-003-ecs-base-de-datos-y-secretos.md)) | Sin nodos que administrar, funciona con `LabRole`, se vio en clase, se paga por tarea | EKS (más caro y complejo para 5 semanas), EC2 con Docker (servidores a mano) | Con muchos equipos o necesidad de portabilidad → EKS |
| **ALB interno para que los servicios se encuentren** | Academy **no permite Cloud Map** (falló el primer apply), y Service Connect lo necesita | Cloud Map / Service Connect (sin costo, pero bloqueado) | Fuera de Academy → Service Connect y se ahorra el ALB interno |
| **ECR, un repo por servicio, tags inmutables** | Nativo de ECS (sin credenciales extra), escaneo al publicar, y un tag no se puede pisar | Docker Hub o GHCR | — |

## CI/CD ([ADR-004](../adr/ADR-004-promocion-de-la-misma-imagen.md), [ADR-009](../adr/ADR-009-estructura-de-los-pipelines.md))

| Decisión | Por qué | Descartado | ¿Y si cambia...? |
|---|---|---|---|
| **GitHub Actions** | El código ya está en GitHub; Environments con aprobación, rulesets, Dependabot; se practicó en clase | GitLab CI, Jenkins (hay que operarlo) | — |
| **Un solo workflow de CI/CD** para los 3 ambientes | Los gates se encadenan con `needs`; un run muestra todo el camino de un SHA; los mismos controles en todos los ambientes | Un workflow por ambiente (se triplican y divergen); CI y CD separados con `workflow_run` | — |
| **Un job por etapa, en paralelo lo independiente** | El nombre del job dice qué falló; cada gate es un *required check*; el pipeline tarda lo de la rama más larga | Un job con todos los pasos | — |
| **Imagen con tag = SHA, construida una vez y promovida** | Lo que llega a prod es byte a byte lo que se probó; siempre se sabe qué corre (observación E); el rollback es volver a un SHA | Reconstruir por ambiente; tags semver | Si se necesitan versiones legibles, se agrega un tag semver a la misma imagen |
| **Gates por SHA entre ambientes + aprobación en prod** | test exige `integration-dev` verde para ese SHA; prod exige `integration-test` y una persona | Continuous Deployment a prod | Con más cobertura y rollback automático probado → CD sin aprobación |
| **Rollback como workflow manual** | Es una decisión humana en una emergencia; en un clic y con la misma aprobación en prod | Solo por consola | — |
| **Test y prod solo para releases** | Prod cuesta ~USD 10 por día y el crédito es de USD 50 | Ambientes siempre arriba | En una empresa estarían siempre arriba |

## Seguridad ([ADR-005](../adr/ADR-005-herramientas-de-calidad-y-seguridad.md))

| Decisión | Por qué | Descartado | ¿Y si cambia...? |
|---|---|---|---|
| **Gitleaks sobre todo el historial** | Un secreto borrado sigue en git; si se escanea solo el último commit se escapan los viejos | TruffleHog, detect-secrets | — |
| **Rotar las credenciales filtradas** | Sacarlas del código no alcanza: siguen en el historial público | Reescribir el historial con `filter-repo` (rompe clones y no deshace la filtración) | — |
| **Semgrep (SAST) + SonarCloud (calidad)** | Semgrep cubre OWASP y Dockerfiles sin cuenta; Sonar mide calidad y cobertura del código nuevo | Solo Sonar | — |
| **Trivy fs y Trivy image, bloquean CRITICAL/HIGH con parche** | Lo pide la letra; bloquear lo que no tiene parche dejaría el pipeline rojo sin que se pueda hacer nada | Bloquear todo | Si aparece un CVE sin parche → excepción con fecha de revisión, no se ignora |
| **Escanear la imagen antes de publicarla** | Una imagen vulnerable nunca llega a ECR | Escanear después | — |
| **Checkov sobre Terraform** | Encuentra configuraciones inseguras antes del apply | tfsec | — |
| **Excepciones en el código, con motivo** | Se revisan en el mismo PR que el cambio | Excepciones en la UI de cada herramienta | — |
| **Actions fijadas por SHA + Dependabot con cooldown de 7 días** | Un tag se puede mover a código malicioso (pasó con tj-actions); el cooldown evita versiones recién publicadas | Fijar por tag (`@v4`) | — |
| **SARIF a GitHub Code Scanning** | El gate decide qué bloquea; el SARIF deja todos los hallazgos visibles en *Security* | Solo logs | — |

## Infraestructura como código ([ADR-002](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-002-backend-de-terraform.md), [ADR-003](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-003-ecs-base-de-datos-y-secretos.md))

| Decisión | Por qué | Descartado | ¿Y si cambia...? |
|---|---|---|---|
| **Terraform** | Declarativo, se vio en clase, permite destruir y recrear (phoenix) | CloudFormation (solo AWS), scripts de CLI (imperativo) | — |
| **Backend S3 con lock nativo, una key por ambiente** | State remoto, versionado y cifrado; el lock impide dos apply a la vez; un error en dev no toca prod | DynamoDB para el lock (deprecated desde 1.10); workspaces | Si dos personas aplican a la vez, el lock lo frena |
| **Bucket del state creado a mano** | Es la única excepción que permite la letra (el huevo y la gallina) | — | — |
| **Módulos reutilizables** (`network`, `alb` ×2, `database`, `ecs-service` ×6, `monitoring`) | Se escribe una vez y se instancia; el mismo código para los 3 ambientes | Todo en un archivo | — |
| **`.tfvars` por ambiente** | Los ambientes difieren solo en valores (tareas, Multi-AZ, NAT) | Copiar el código por ambiente | — |
| **Secretos write-only + Secrets Manager** | La contraseña no está en el repo, ni en el plan, ni en el state, ni en la task definition | `manage_master_user_password` (rota solo cada 7 días y las tareas quedan con la vieja) | Para rotación automática → ese mecanismo + reinicio de tareas |
| **RDS y ElastiCache en subnets privadas** | Observación C: la capa de datos no es accesible desde internet; son gestionados (backups, Multi-AZ en prod) | Base y Redis como contenedores (sin backups) | — |
| **Un NAT en dev/test, uno por zona en prod** | El NAT es de lo más caro; en prod se prioriza disponibilidad | NAT por zona siempre | — |

## Serverless ([ADR-008](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-008-lambda-de-alertas-de-escaneo.md))

| Decisión | Por qué | Descartado | ¿Y si cambia...? |
|---|---|---|---|
| **Lambda que avisa de CVEs al publicar en ECR** | Propósito real de seguridad: segunda opinión (otra base de CVEs) sobre la imagen que va a prod. Ya detectó zlib/openssl que Trivy no vio | API Gateway (no resolvía nada real); EventBridge → SNS directo (sin detalle de CVEs) | Para bloquear en vez de avisar → que el gate de promoción consulte el escaneo de ECR |

## Testing y calidad ([ADR-006](../adr/ADR-006-tests-de-integracion-con-newman.md))

| Decisión | Por qué | Descartado | ¿Y si cambia...? |
|---|---|---|---|
| **Newman (integración) como gate** | Los errores de una migración están **entre** servicios; prueba el flujo de compra en el ambiente real | k6 (carga, no funcional), Playwright (lento y frágil), Pact (tocar 6 servicios en 4 lenguajes) | Para carga → k6 contra test |
| **Quality gate *Sonar way* sobre código nuevo** | Exige 80 % de cobertura en lo nuevo sin castigar el código heredado (*Clean as You Code*); los gates propios son de pago | Gate propio | Con plan pago, umbrales propios |

## Observabilidad ([ADR-007](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-007-observabilidad-con-cloudwatch.md))

| Decisión | Por qué | Descartado | ¿Y si cambia...? |
|---|---|---|---|
| **CloudWatch** (logs, Container Insights, dashboard, alarmas) | Nativo, nada que operar, nace y muere con el ambiente en Terraform; se validó antes que funcionara con `LabRole` | Prometheus + Grafana (hay que correrlos y se pierden en cada destroy) | Multi-cloud o muchos servicios → OpenTelemetry + Prometheus/Grafana |
| **Logs JSON con los mismos campos en los 6 servicios** | Se filtran y agrupan en Logs Insights sin parsear | Texto libre distinto por servicio | — |
| **Alarmas sobre síntomas** (disponibilidad, 5xx, p95) con varios períodos | Lo que ve el usuario; varios períodos evitan el *flapping*; la CPU queda en el dashboard para diagnosticar | Alarmas por CPU (ruido) | — |
| **Un runbook por alarma, linkeado en la alarma** | Quien recibe el mail sabe qué hacer | — | — |

## Lo que no se hizo (y por qué)

Decirlo antes de que lo pregunten demuestra criterio:

- **Un usuario de base por servicio** (hoy todos usan `retail_user`): riesgo medio, mitigado por red; se arreglaría con `db-init` creando un usuario por servicio.
- **TLS hacia RDS y AUTH en Redis:** el código de catalog/orders tiene `sslmode=disable` fijo; está documentado cómo arreglarlo.
- **HTTPS en el ALB:** Academy no da dominio, sin dominio no hay certificado.
- **Roles IAM por servicio:** Academy solo tiene `LabRole`.

Detalle: [informe de seguridad, sección 4](../informe-seguridad.md).
