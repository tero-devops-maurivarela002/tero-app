# Tero: de la laptop a AWS con DevOps

Tero es una tienda en línea con **6 microservicios** (ui, catalog, carts, orders, checkout y admin), PostgreSQL y Redis. Al empezar el proyecto solo corría con `docker compose` en las laptops, con contraseñas en el repo y sin tests ni pipeline ([assessment inicial](docs/assessment.md)).

Este repositorio, junto con [tero-infra](https://github.com/tero-devops-maurivarela002/tero-infra), es la solución del **obligatorio de DevOps (ORT, agosto 2026)**: CI/CD con gates de calidad y seguridad, imágenes endurecidas en ECR, despliegue en **ECS Fargate** a tres ambientes (dev, test y prod), infraestructura en **Terraform**, observabilidad en **CloudWatch** y una **Lambda** que avisa de vulnerabilidades en las imágenes.

| Repositorio | Qué tiene |
|---|---|
| **tero-app** (este) | Código de los 6 servicios, Dockerfiles, `docker-compose.yml` local, pipeline de CI/CD (`.github/workflows/`), tests de integración (Newman) y la documentación del proyecto. |
| [**tero-infra**](https://github.com/tero-devops-maurivarela002/tero-infra) | Terraform (red, ALB, RDS, Redis, ECS, ECR, monitoreo, Lambda), su pipeline, los runbooks de operación y los ADRs de infraestructura. |

## Contenido

1. [Observaciones del auditor y cómo se resolvieron](#observaciones-del-auditor-y-cómo-se-resolvieron)
2. [Prerrequisitos](#prerrequisitos)
3. [Desplegar en AWS paso a paso](#desplegar-en-aws-paso-a-paso)
4. [Operación: rollback, rotación de credenciales y alertas](#operación-rollback-rotación-de-credenciales-y-alertas)
5. [Mapa de la documentación](#mapa-de-la-documentación)
6. [Correr Tero en local](#correr-tero-en-local)
7. [Variables de entorno](#variables-de-entorno)
8. [Arquitectura de la aplicación](#arquitectura-de-la-aplicación)
9. [Estructura del repositorio](#estructura-del-repositorio)

## Observaciones del auditor y cómo se resolvieron

| # | Observación del auditor | Control implementado | Evidencia |
|---|---|---|---|
| A | Contraseñas de la base y del admin en archivos del repo | `.env` fuera del repo (`.env.example` sin valores); en AWS, **Secrets Manager** inyectado en las task definitions y generado por Terraform con atributos *write-only* (no queda en el state); **Gitleaks** sobre todo el historial hace fallar el build; las credenciales filtradas se **rotaron** | [gitleaks.md](docs/seguridad/gitleaks.md), [informe de seguridad §2](docs/informe-seguridad.md#2-hallazgos-de-secretos), [ADR-003 (infra)](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-003-ecs-base-de-datos-y-secretos.md), [runbook de rotación](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/runbooks/rotacion-de-secretos.md), capturas `docs/evidencias/sprint2/gitleaks-*.png` |
| B | Imágenes de un solo paso, sobre bases completas y corriendo como root | Dockerfiles **multi-stage**, bases mínimas (`distroless` para Go, `alpine` para Node, `slim` para Python), **usuario no-root**, `.dockerignore` por servicio; **Trivy image** escanea cada imagen **antes** de publicarla | `src/*/Dockerfile`, [trivy-image.md](docs/seguridad/trivy-image.md), [informe de seguridad §3.2](docs/informe-seguridad.md#32-imágenes-trivy-image-devops-33) |
| C | Base de datos y Redis publicados en puertos del host | En local no publican puertos (`docker compose exec` para entrar); en AWS, RDS y ElastiCache en **subnets privadas** con security groups que solo aceptan tráfico desde los servicios | `docker-compose.yml`, [módulo network (infra)](https://github.com/tero-devops-maurivarela002/tero-infra/tree/develop/modules/network), `docs/evidencias/sprint1/DEVOPS-24.png` |
| D | No hay tests ni análisis de código ni de dependencias | Tests unitarios en los 6 servicios, **Newman** (flujo de compra) en el pipeline y contra cada ambiente, **SonarCloud** con quality gate, **Semgrep** (SAST), **Trivy fs** (SCA), **Checkov** sobre Terraform y **Dependabot** | [quality-gates.md](docs/quality-gates.md), [tests de integración](docs/testing/tests-de-integracion.md), [informe de calidad](docs/informe-calidad.md), [informe de seguridad](docs/informe-seguridad.md) |
| E | No se sabe qué versión corre y no se puede repetir un deploy | Imágenes con **tag = SHA de git** en ECR **inmutable**; pipeline como código; promoción de la **misma imagen** dev → test → prod con gates y aprobación manual; IaC; cada deploy es una **revisión** nueva de la task definition, y el rollback es volver a un SHA | [despliegue a dev](docs/cd/despliegue-dev.md), [promoción](docs/cd/promocion.md), [runbook de rollback](docs/runbooks/rollback.md), `docs/evidencias/sprint4/DEVOPS-29-*.png` |
| F | Métricas expuestas que nadie recolecta | **Logs JSON** centralizados en CloudWatch (un log group por servicio y ambiente), **Container Insights**, **dashboard** por ambiente y **alarmas** de disponibilidad, errores 5xx y latencia p95 con aviso por mail (SNS) y **runbook** cada una; además la Lambda avisa de CVEs críticos en ECR | [logs-json.md](docs/observabilidad/logs-json.md), [runbooks de alertas (infra)](https://github.com/tero-devops-maurivarela002/tero-infra/tree/develop/docs/runbooks), [alertas de ECR (infra)](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/seguridad/alertas-escaneo-ecr.md), evidencias de Sprint 4 en tero-infra |

## Prerrequisitos

**Para correr en local:** Docker 24+ y Docker Compose v2.20+ (ver [Correr Tero en local](#correr-tero-en-local)).

**Para desplegar en AWS:**

- Una cuenta de **AWS Academy** (Learner Lab) en `us-east-1`. Todo usa el rol `LabRole`, porque Academy no deja crear roles IAM.
- Las credenciales temporales del lab (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`) cargadas como *secrets* de GitHub Actions en **los dos repos**. Vencen con cada sesión del lab.
- En tero-app: secret `SONAR_TOKEN` (Actions y Dependabot) y los environments `dev`, `test` y `production` (este último con *required reviewers*).
- En tero-infra: secrets `ADMIN_ALLOWED_CIDRS` (IP desde la que se entra al panel admin) y, opcional, `ALERT_EMAIL` (a quién le llegan las alarmas).
- Para correr algo a mano: AWS CloudShell dentro del lab (trae AWS CLI; Terraform se instala como dice el [README de tero-infra](https://github.com/tero-devops-maurivarela002/tero-infra#en-aws-cloudshell)).

## Desplegar en AWS paso a paso

**Primera vez en una cuenta nueva** (en tero-infra, desde CloudShell):

1. Crear el bucket del state: `./scripts/crear-bucket-state.sh` (es lo único fuera de Terraform; ver [ADR-002](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-002-backend-de-terraform.md)).
2. Crear lo compartido (repositorios de ECR y la Lambda de seguridad): `terraform apply` en `global/` ([README de tero-infra](https://github.com/tero-devops-maurivarela002/tero-infra#recursos-compartidos-ecr)).
3. Correr el CI de tero-app sobre `develop` (*Actions → CI → Run workflow*) para publicar la primera versión de las 6 imágenes en ECR.
4. Crear dev: en tero-infra, *Actions → Terraform → Run workflow* → `dev` → `apply` (o `./scripts/terraform-ambiente.sh dev apply`). El pipeline también inicializa las bases (`db-init`).

**Cada sesión del lab** (el lab se apaga solo y las credenciales vencen): seguir el runbook [prender-el-lab.md](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/runbooks/prender-el-lab.md), que actualiza los secrets, recrea dev si se destruyó y vuelve a correr el último deploy.

**Día a día (Git Flow, ver [ADR-001](docs/adr/ADR-001-estrategia-de-branching.md)):**

| Acción | Qué pasa | Ambiente |
|---|---|---|
| PR a `develop` | Gitleaks, build y tests, Semgrep, Trivy fs, SonarCloud, Newman con compose y build + Trivy de las imágenes. Todos son *required checks*: si uno falla, no se puede mergear. | — |
| Merge a `develop` | Lo mismo, y además publica las imágenes en ECR (tag = SHA), las despliega en **dev** y corre Newman contra dev. | dev |
| Push a `release/x.y` | Despliega en **test** la imagen de ese SHA (ya probada en dev) y corre Newman contra test. | test |
| Merge de la release a `main` (merge commit) | `gate-prod` verifica que ese SHA pasó Newman en test, pide **aprobación manual** y despliega en **prod** la misma imagen; después, smoke test de solo lectura. | prod |

Detalle de cada etapa en [despliegue-dev.md](docs/cd/despliegue-dev.md) y [promocion.md](docs/cd/promocion.md). La infraestructura sigue el mismo flujo en tero-infra (`develop` → dev, `main` → test y prod con aprobación).

**Cuidar el crédito del lab:** test y prod se prenden solo para probar una release y se destruyen después; dev se destruye al final de cada sesión (*Actions → Terraform → destroy*). ECR y la Lambda (`global/`) quedan.

## Operación: rollback, rotación de credenciales y alertas

| Situación | Runbook |
|---|---|
| Volver a la versión anterior | [docs/runbooks/rollback.md](docs/runbooks/rollback.md): *Actions → Rollback* con ambiente y SHA (en prod, con aprobación). |
| Rotar una contraseña, el token de Sonar o las credenciales de AWS | [rotacion-de-secretos.md (infra)](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/runbooks/rotacion-de-secretos.md) |
| Alarma de disponibilidad | [alerta-disponibilidad.md (infra)](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/runbooks/alerta-disponibilidad.md) |
| Alarma de errores 5xx o latencia | [alerta-errores-y-latencia.md (infra)](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/runbooks/alerta-errores-y-latencia.md) |
| Mail de vulnerabilidades en una imagen de ECR | [alertas-escaneo-ecr.md (infra)](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/seguridad/alertas-escaneo-ecr.md) |
| Un job del pipeline falló | [quality-gates.md](docs/quality-gates.md) (qué mide cada gate) y el detalle de cada herramienta en [docs/seguridad/](docs/seguridad/) |
| Buscar en los logs | [logs-json.md](docs/observabilidad/logs-json.md) y `scripts/consultar-logs.sh` |

## Mapa de la documentación

| Tema | Documento |
|---|---|
| Punto de partida | [assessment.md](docs/assessment.md) |
| Decisiones (ADRs) | [ADR-001 branching](docs/adr/ADR-001-estrategia-de-branching.md); ADR-002 y ADR-003 en [tero-infra/docs/adr](https://github.com/tero-devops-maurivarela002/tero-infra/tree/develop/docs/adr) |
| CI y quality gates | [quality-gates.md](docs/quality-gates.md) |
| CD y promoción | [despliegue-dev.md](docs/cd/despliegue-dev.md), [promocion.md](docs/cd/promocion.md) |
| Testing | [tests-de-integracion.md](docs/testing/tests-de-integracion.md) |
| Seguridad | [informe-seguridad.md](docs/informe-seguridad.md), [gitleaks](docs/seguridad/gitleaks.md), [semgrep](docs/seguridad/semgrep.md), [trivy-fs](docs/seguridad/trivy-fs.md), [trivy-image](docs/seguridad/trivy-image.md); Checkov y la Lambda en tero-infra |
| Calidad | [informe-calidad.md](docs/informe-calidad.md) |
| Observabilidad | [logs-json.md](docs/observabilidad/logs-json.md), [validacion-labrole.md](docs/observabilidad/validacion-labrole.md); dashboard y alarmas en tero-infra |
| Infraestructura | [README de tero-infra](https://github.com/tero-devops-maurivarela002/tero-infra#readme), [variables y outputs](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/terraform/variables-y-outputs.md), [pipeline de Terraform](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/pipeline/terraform.md) |
| Evidencias por sprint | [sprint 3](docs/evidencias/sprint3/README.md), [sprint 4](docs/evidencias/sprint4/README.md) y `docs/evidencias/sprint1`, `sprint2`; las de infraestructura en `docs/evidencias/` de tero-infra |
| PRs con revisión | PR documentado #1: [#10](https://github.com/tero-devops-maurivarela002/tero-app/pull/10) (DEVOPS-25); PR documentado #2: [#28](https://github.com/tero-devops-maurivarela002/tero-app/pull/28) (DEVOPS-29) |
| Uso de IA | [uso-de-ia.md](docs/uso-de-ia.md) |

---

## Correr Tero en local

> Los nombres técnicos (servicios `catalog`, `carts`, `orders`, `checkout`, variables `RETAIL_*`, usuario de base de datos `retail_user`) se mantienen tal como los dejó el equipo de desarrollo original.

### Inicio rápido

Las credenciales no están en el repositorio. Se configuran en un archivo `.env` local, que está en `.gitignore`:

```bash
cp .env.example .env
# Completar los valores vacíos de .env, por ejemplo con:
#   openssl rand -hex 24   (contraseñas)
#   openssl rand -hex 32   (ADMIN_JWT_SECRET)
docker compose up --build
```

Si falta alguna variable obligatoria, `docker compose` no arranca y muestra cuál falta.

| Servicio | URL                   |
|----------|-----------------------|
| Tienda   | http://localhost:8080 |
| Admin    | http://localhost:8081 |

Credenciales del admin: las que definiste en `.env` (`ADMIN_USERNAME` y `ADMIN_PASSWORD`).

### Comandos útiles

```bash
# Detener los servicios
docker compose down

# Detener y eliminar volúmenes (resetear base de datos)
docker compose down -v

# Reconstruir un servicio específico
docker compose up --build <servicio>

# Ver logs de un servicio
docker compose logs -f <servicio>

# Conectarse a PostgreSQL o a Redis (no publican puertos en el host)
docker compose exec db psql -U retail_user -d catalogdb
docker compose exec redis redis-cli
```

## Variables de entorno

### UI
| Variable                        | Descripción                  | Default               |
|---------------------------------|------------------------------|-----------------------|
| `RETAIL_UI_ENDPOINTS_CATALOG`   | URL del servicio catalog     | `http://catalog:8080` |
| `RETAIL_UI_ENDPOINTS_CARTS`     | URL del servicio cart        | `http://carts:8080`   |
| `RETAIL_UI_ENDPOINTS_CHECKOUT`  | URL del servicio checkout    | `http://checkout:8080`|
| `RETAIL_UI_ENDPOINTS_ORDERS`    | URL del servicio orders      | `http://orders:8080`  |

### Catalog / Orders / Cart
| Variable                               | Descripción           | Default          |
|----------------------------------------|-----------------------|------------------|
| `RETAIL_CATALOG_PERSISTENCE_PROVIDER`  | Tipo de persistencia  | `postgres`       |
| `RETAIL_CATALOG_PERSISTENCE_ENDPOINT`  | Host:Puerto de la DB  | `db:5432`        |
| `DB_PASSWORD`                          | Contraseña PostgreSQL | sin default, se toma de `POSTGRES_PASSWORD` en `.env` |

### Checkout
| Variable                                   | Descripción              | Default               |
|--------------------------------------------|--------------------------|------------------------|
| `RETAIL_CHECKOUT_PERSISTENCE_PROVIDER`     | Tipo de persistencia     | `redis`               |
| `RETAIL_CHECKOUT_PERSISTENCE_REDIS_URL`    | URL de Redis             | `redis://redis:6379`  |
| `RETAIL_CHECKOUT_ENDPOINTS_ORDERS`         | URL del servicio orders  | `http://orders:8080`  |

### Admin
| Variable            | Descripción                | Default                   |
|---------------------|----------------------------|---------------------------|
| `ADMIN_USERNAME`    | Usuario administrador      | sin default (obligatoria) |
| `ADMIN_PASSWORD`    | Contraseña administrador   | sin default (obligatoria) |
| `ADMIN_JWT_SECRET`  | Secreto para tokens JWT    | sin default (obligatoria) |

En AWS los mismos valores los define Terraform en la task definition de cada servicio, y las contraseñas llegan desde Secrets Manager ([variables y outputs de tero-infra](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/terraform/variables-y-outputs.md)).

## Arquitectura de la aplicación

Cómo se comunican los servicios (igual en local y en AWS; en AWS, `ui` llega a los backends por un ALB interno). El diagrama de la arquitectura en AWS está en [docs/diagramas](docs/diagramas/).

```
          ┌──────────────────────────────────────────────────┐
          │               Usuario / Navegador                │
          └────────────────────────┬─────────────────────────┘
                                   │ HTTP
          ┌────────────────────────▼─────────────────────────┐
          │                   UI  :8080                      │
          │            Node.js 22 / Express                  │
          └───────┬──────────┬──────────┬────────────┬───────┘
                  │          │          │            │  HTTP (proxy)
        ┌─────────▼────┐ ┌───▼─────┐ ┌──▼────────┐ ┌▼──────────┐
        │   Catalog    │ │  Cart   │ │ Checkout  │ │  Orders   │
        │    :8080     │ │  :8080  │ │  :8080    │ │  :8080    │
        │  Go / Gin    │ │ Python  │ │ NestJS/TS │ │ Go / Gin  │
        └──────┬───────┘ └────┬────┘ └─────┬─────┘ └─────┬─────┘
               │              │            │  HTTP        │
               │              │            └─────────────►│
               │              │     ┌───────────────┐     │
               │              │     │    Redis 7    │◄────┤
               │              │     └───────────────┘     │
               └──────────────┴───────────────────────────┘
                                          │
        ┌─────────────────────────────────▼──────────────────────┐
        │                      PostgreSQL 16                     │
        │          catalogdb     │    cartdb    │    orders      │
        └────────────────────────────────────────────────────────┘

          ┌──────────────────────────────────────────────────┐
          │                  Admin  :8081                    │
          │            Node.js 22 / Express                  │
          └────────────────────────┬─────────────────────────┘
                                   │ SQL directo
          ┌────────────────────────▼─────────────────────────┐
          │                  PostgreSQL 16                   │
          └──────────────────────────────────────────────────┘
```

### Flujo de comunicación

| Origen     | Destino    | Protocolo | Descripción                              |
|------------|------------|-----------|------------------------------------------|
| UI         | Catalog    | HTTP REST | Listar y consultar productos             |
| UI         | Cart       | HTTP REST | Agregar, quitar y consultar carrito      |
| UI         | Checkout   | HTTP REST | Iniciar y confirmar el proceso de pago   |
| UI         | Orders     | HTTP REST | Consultar historial de órdenes           |
| Checkout   | Orders     | HTTP REST | Crear orden al confirmar checkout        |
| Checkout   | Redis      | TCP       | Persistencia de sesión de checkout       |
| Catalog    | PostgreSQL | TCP       | Base de datos `catalogdb`                |
| Cart       | PostgreSQL | TCP       | Base de datos `cartdb`                   |
| Orders     | PostgreSQL | TCP       | Base de datos `orders`                   |
| Admin      | PostgreSQL | TCP       | Acceso directo a todas las bases         |

---

### Tecnologías por servicio

| Servicio     | Lenguaje       | Framework        | Runtime         | Persistencia      | Puerto externo |
|--------------|----------------|------------------|-----------------|-------------------|----------------|
| **ui**       | TypeScript     | Express          | Node.js 22      | —                 | 8080           |
| **catalog**  | Go 1.26        | Gin + GORM       | distroless      | PostgreSQL        | —              |
| **cart**     | Python 3.12    | FastAPI          | Python slim     | PostgreSQL        | —              |
| **checkout** | TypeScript     | NestJS           | Node.js 22      | Redis             | —              |
| **orders**   | Go 1.26        | Gin + GORM       | distroless      | PostgreSQL        | —              |
| **admin**    | TypeScript     | Express          | Node.js 22      | PostgreSQL        | 8081           |
| **db**       | —              | PostgreSQL 16    | —               | —                 | —              |
| **redis**    | —              | Redis 7          | Alpine Linux    | —                 | —              |

#### Dependencias clave

| Servicio     | Dependencias destacadas                                               |
|--------------|-----------------------------------------------------------------------|
| **catalog**  | `gin-gonic/gin`, `gorm`, `go-gorm/postgres`, OpenTelemetry           |
| **cart**     | `FastAPI`, `Uvicorn`, `Pydantic`, `psycopg2`, Prometheus client       |
| **checkout** | `NestJS`, `ioredis`, `class-validator`, OpenTelemetry                 |
| **orders**   | `gin-gonic/gin`, `gorm`, `go-gorm/postgres`, Prometheus              |
| **ui**       | `express`, `http-proxy-middleware`                                    |
| **admin**    | `express`, `pg`, `jsonwebtoken`, `cookie-parser`                      |

## Estructura del repositorio

```
tero-app/
├── .github/
│   ├── workflows/ci.yml        # CI/CD: gates, imágenes, deploy a dev, test y prod
│   ├── workflows/rollback.yml  # rollback manual (ambiente + SHA)
│   ├── CODEOWNERS
│   └── dependabot.yml
├── src/
│   ├── catalog/                # Go - Catálogo de productos
│   ├── cart/                   # Python - Carrito de compras (servicio "carts")
│   ├── checkout/               # TypeScript/NestJS - Proceso de pago
│   ├── orders/                 # Go - Gestión de órdenes
│   ├── ui/                     # TypeScript/Express - Frontend
│   └── admin/                  # TypeScript/Express - Panel de administración
├── tests/integration/          # colección de Postman (Newman)
├── scripts/                    # desplegar-ecs, tests-integracion, verificar-gate, consultar-logs
├── docs/                       # ADRs, informes, runbooks, diagramas y evidencias
├── docker-compose.yml          # entorno local (sin secretos ni puertos de DB/Redis)
├── init-db.sql
├── .env.example  .gitleaks.toml  .trivyignore  .semgrepignore  sonar-project.properties
└── README.md
```
