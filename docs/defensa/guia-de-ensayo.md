# Guía de ensayo de la defensa

- **Tarea:** DEVOPS-57
- **Formato (letra):** ~25 minutos con "el auditor", en tres partes: **Hacer** (10 min), **Resolver** (8 min) y **Explicar** (7 min). Se puede consultar la documentación propia y la oficial. Es obligatoria y eliminatoria.

Esta guía es el ayuda-memoria: qué te pueden pedir, dónde está la respuesta y qué decir. Cada ejercicio tiene que poder hacerse **en vivo**.

## Antes de la defensa (checklist)

- [ ] *Start Lab* en AWS Academy y actualizar los 3 secrets `AWS_*` en **los dos repos** ([prender-el-lab.md](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/runbooks/prender-el-lab.md)).
- [ ] Dev arriba (*tero-infra → Actions → Terraform → dev → apply*) y la tienda respondiendo (`alb_url`).
- [ ] Tener a mano **dos SHAs** que hayan estado en dev (el actual y el anterior) para el rollback: *tero-app → Deployments → dev*.
- [ ] Mail de alertas confirmado (suscripción de SNS).
- [ ] Pestañas abiertas: README de tero-app, Actions de los dos repos, consola de ECS (cluster `tero-dev`), CloudWatch (dashboard `tero-dev-operacion` y alarmas), Jira.
- [ ] Al terminar: destruir dev y *End Lab* (crédito).

## 1. Hacer (10 minutos)

### "Volvé a la versión anterior"

Runbook: [rollback.md](../runbooks/rollback.md).

1. *tero-app → Deployments → dev*: copiar el SHA del deploy anterior (completo).
2. *Actions → Rollback → Run workflow* → `dev` + SHA.
3. Mientras corre, explicar: las imágenes son **inmutables con tag = SHA**, así que volver a un SHA es volver exactamente a lo que corría; el script solo cambia la imagen de la task definition y ECS hace *rolling update* sin corte (`minimum_healthy_percent = 100`); el circuit breaker hace rollback solo si las tareas nuevas no arrancan.
4. Mostrar el verde (smoke + Newman) y en ECS que el `PRIMARY` corre `:<sha-anterior>`.
5. Cerrar con: "después se revierte el PR en `develop`, si no el próximo merge vuelve a traer el bug".

Alternativa sin GitHub: `./scripts/desplegar-ecs.sh dev <sha>` desde CloudShell, o *ECS → Update service → revisión anterior* (con la advertencia de que una revisión vieja trae toda su configuración).

### "Rotá una credencial"

Runbook: [rotacion-de-secretos.md](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/runbooks/rotacion-de-secretos.md).

- **Contraseña del admin (la más visible):** rama en tero-infra → subir `admin_secret_version` en `envs/dev.tfvars` → PR → mostrar el plan (solo el secreto y la task definition de `admin`) → merge → apply. Verificar con `aws secretsmanager get-secret-value --secret-id tero-dev/admin` y entrar al admin con la nueva.
- **Contraseña de la base:** igual con `db_password_version`; el plan tiene que mostrar RDS *update in-place* (si dice *replace*, **no** mergear).
- **Qué explicar:** la contraseña la genera Terraform con atributos *write-only*: no está en el repo, ni en el plan, ni en el state, ni en la task definition (solo el ARN). `SECRETS_VERSION` cambia la task definition y fuerza tareas nuevas, que leen el secreto al arrancar.
- **Más rápido:** las credenciales de AWS del pipeline (procedimiento C) o el `SONAR_TOKEN` (procedimiento D, con revocación del viejo).

### "Interpretá este cambio de infra"

Leer un `terraform plan` (en el PR de tero-infra o en el run de *Terraform → plan*):

| Símbolo | Significa | Qué mirar |
|---|---|---|
| `+` create | se crea | ¿es lo que se esperaba? |
| `~` update in-place | se modifica sin recrear | normalmente seguro |
| `-/+` must be replaced | se **destruye y se vuelve a crear** | en RDS = **pérdida de datos** si no hay snapshot; en task definition es normal (son inmutables) |
| `-` destroy | se borra | ¿por qué? |
| `(known after apply)` | valor que AWS decide al crear | |
| `(write-only attribute)` | secreto que no se muestra ni se guarda | |

Ensayo: subir `service_desired_count` de 1 a 2 en `envs/dev.tfvars` en una rama, abrir el PR (sin mergear) y leer el plan: 6 `aws_ecs_service` con `~ desired_count = 1 -> 2`, nada más.

## 2. Resolver (8 minutos)

Pensar en voz alta: **qué falló → dónde lo veo → causa probable → qué hago**.

### Un pipeline en rojo

| Job que falla | Dónde mirar | Causa típica | Qué hacer |
|---|---|---|---|
| `gitleaks` | log del job: archivo, línea, regla | un secreto commiteado | **rotarlo** (sacarlo no alcanza, queda en el historial), sacarlo del código; si es falso positivo, allowlist en `.gitleaks.toml` con motivo |
| `build-test (svc)` | log del servicio | no compila o falla un test | arreglar; nunca saltear el test |
| `semgrep` | log / pestaña *Security* | patrón inseguro (XSS, SQLi, Dockerfile como root) | arreglar; si es falso positivo, `.semgrepignore` o `nosemgrep` con motivo |
| `trivy-fs` | tabla de CVEs del log | dependencia CRITICAL/HIGH **con parche** | subir la versión; si no aplica, `.trivyignore` **con comentario** y fecha de revisión |
| `sonarcloud` | link al análisis | cobertura de código nuevo < 80 % u otra condición | agregar tests / corregir el issue |
| `integration` | reporte JUnit de Newman (artefacto) | servicios que no se hablan, contrato roto | ver qué request falló y los logs de ese servicio en compose |
| `docker-build (svc)` | tabla de Trivy image | CVE en la imagen base | subir la base o `apk upgrade`; si no tiene parche, no bloquea |
| `deploy-dev` en "Credenciales de AWS" o `DescribeTaskDefinition` | log del paso | secrets vencidos o dev destruido | actualizar secrets / recrear dev y *Re-run failed jobs* |
| `deploy-dev` "corre ... en vez de ..." | log + ECS → *Deployments* / *Events* | el circuit breaker hizo rollback: la tarea nueva no arranca | logs del servicio en CloudWatch (`/tero/dev/<svc>`) |
| `deploy-test` / `gate-prod` | log de `verificar-gate.sh` | ese SHA no pasó `integration-dev`/`integration-test` (commit directo en la release, merge con squash) | arreglar por `develop` y adelantar la release; merge a `main` con *merge commit* |
| `checkov` (infra) | log: ID de la regla y recurso | recurso inseguro | arreglarlo o `#checkov:skip=ID:motivo` documentado en `checkov.md` |

Referencia: [quality-gates.md](../quality-gates.md).

### Una alarma disparada

| Alarma | Runbook | Primeros pasos |
|---|---|---|
| `tero-<amb>-disponibilidad` | [alerta-disponibilidad.md](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/runbooks/alerta-disponibilidad.md) | ECS → servicio `ui` → *Events* y tareas detenidas (motivo); target group *unhealthy*; logs. ¿Coincide con un deploy? → rollback |
| `tero-<amb>-errores-5xx` / `latencia-p95` | [alerta-errores-y-latencia.md](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/runbooks/alerta-errores-y-latencia.md) | Dashboard: qué servicio, desde cuándo; Logs Insights: `filter level="ERROR"` por servicio; CPU/memoria en Container Insights. ¿Deploy reciente? → rollback |
| Mail de vulnerabilidades de ECR | [alertas-escaneo-ecr.md](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/seguridad/alertas-escaneo-ecr.md) | Qué imagen (SHA) y qué CVE; ¿tiene parche? → subir la dependencia o `apk upgrade`, nueva imagen; si no, excepción documentada |

Consultas útiles: `./scripts/consultar-logs.sh` y [logs-json.md](../observabilidad/logs-json.md).

## 3. Explicar (7 minutos)

El auditor elige dos puntos y pregunta **por qué** y **qué pasaría si cambian las condiciones**. Todas las decisiones del proyecto, área por área, están en [por-que-de-cada-decision.md](por-que-de-cada-decision.md); las respuestas largas, en los [ADRs](../adr/README.md). Resumen de las más probables:

| Tema | Por qué así | "¿Y si cambia...?" |
|---|---|---|
| Git Flow ([ADR-001](../adr/ADR-001-estrategia-de-branching.md)) | Una rama por ambiente: el historial dice qué corre en cada uno; las releases pasan por test | *¿Y si el equipo crece o se despliega muchas veces por día?* → trunk-based con feature flags, porque Git Flow agrega fricción |
| Promoción por SHA ([ADR-004](../adr/ADR-004-promocion-de-la-misma-imagen.md)) | Lo que llega a prod es byte a byte lo que se probó | *¿Y si una release necesita un hotfix?* → `hotfix/*` desde `main`, a `main` y `develop` |
| Gates de seguridad ([ADR-005](../adr/ADR-005-herramientas-de-calidad-y-seguridad.md)) | Shift-left: el problema aparece en el PR | *¿Y si hay un CVE sin parche?* → no bloquea, se documenta con fecha de revisión; la Lambda avisa si aparece después |
| Newman ([ADR-006](../adr/ADR-006-tests-de-integracion-con-newman.md)) | Prueba que los servicios funcionan juntos en el ambiente real | *¿Y si hay que probar carga?* → k6 contra test |
| ECS Fargate + ALB interno ([ADR-003](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-003-ecs-base-de-datos-y-secretos.md)) | Sin servidores, funciona con `LabRole`; Academy no permite Cloud Map | *¿Y fuera de Academy?* → Service Connect, roles IAM por servicio, quizás EKS si hay muchos equipos |
| Secretos write-only | No quedan en repo, plan, state ni task definition | *¿Y rotación automática?* → `manage_master_user_password` + reinicio de tareas, o dos usuarios alternados |
| Backend S3 ([ADR-002](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-002-backend-de-terraform.md)) | State remoto, versionado, cifrado, lock nativo | *¿Y si dos personas hacen apply a la vez?* → el lock lo impide |
| CloudWatch ([ADR-007](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-007-observabilidad-con-cloudwatch.md)) | Nativo, sin nada que operar, nace con el ambiente | *¿Y más servicios o multi-cloud?* → OpenTelemetry + Prometheus/Grafana |
| Lambda ([ADR-008](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-008-lambda-de-alertas-de-escaneo.md)) | Segunda opinión sobre la imagen que va a prod | *¿Y si querés bloquear?* → admission control / gate que consulte el escaneo de ECR antes de promover |
| Costos | Dev se destruye cada sesión; test/prod solo para releases | *¿Y en una empresa?* → ambientes siempre arriba, autoscaling, reservas/Savings Plans |

Hallazgos abiertos que conviene mencionar antes de que los encuentren (ver [informe de seguridad](../informe-seguridad.md)): sin TLS hacia RDS, Redis sin AUTH, HTTP sin certificado (no hay dominio en Academy) y **un solo usuario de base (`retail_user`) para todos los servicios**. Para cada uno: riesgo, mitigación actual y cómo se arreglaría.

## Ensayo sugerido

1. Cronometrar cada bloque con alguien que haga de auditor, eligiendo al azar un ejercicio de cada tabla.
2. Hacer el rollback y la rotación del admin de verdad al menos una vez (con dev arriba).
3. Romper algo a propósito en una rama (un test, una dependencia vieja, un secreto falso) para ver el pipeline en rojo y practicar el diagnóstico.
