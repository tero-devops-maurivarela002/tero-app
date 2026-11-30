# Arquitectura en AWS

Un ambiente (dev, test o prod) es una copia de esta arquitectura, creada por Terraform desde [tero-infra](https://github.com/tero-devops-maurivarela002/tero-infra) con su propio `envs/<ambiente>.tfvars`. ECR y la Lambda de seguridad son compartidos por los tres ambientes (carpeta `global/`).

```mermaid
flowchart TB
    user(["Cliente (navegador)"])
    adminuser(["Administrador<br/>(solo desde admin_allowed_cidrs)"])

    subgraph aws["AWS us-east-1 (cuenta de AWS Academy)"]
        subgraph vpc["VPC tero-&lt;amb&gt; (10.10/16 dev · 10.20/16 test · 10.30/16 prod), 2 zonas"]
            subgraph pub["Subnets públicas"]
                alb["ALB público<br/>:80 → ui · :8081 → admin"]
                nat["NAT Gateway"]
            end
            subgraph priv["Subnets privadas (sin IP pública)"]
                subgraph ecs["ECS Fargate · cluster tero-&lt;amb&gt;"]
                    ui["ui"]
                    admin["admin"]
                    catalog["catalog"]
                    carts["carts"]
                    orders["orders"]
                    checkout["checkout"]
                    dbinit["db-init<br/>(tarea única tras cada apply)"]
                end
                ialb["ALB interno<br/>:8001 catalog · :8002 carts<br/>:8003 orders · :8004 checkout"]
                rds[("RDS PostgreSQL 16<br/>catalogdb · cartdb · orders")]
                redis[("ElastiCache Redis")]
            end
        end

        sm["Secrets Manager<br/>tero-&lt;amb&gt;/database · tero-&lt;amb&gt;/admin"]
        cw["CloudWatch<br/>logs JSON · Container Insights<br/>dashboard · alarmas"]
        sns["SNS tero-&lt;amb&gt;-alertas"]

        subgraph global["Compartido (global/)"]
            ecr["ECR tero/&lt;servicio&gt;<br/>tag = SHA, inmutable, scan on push"]
            eb["EventBridge<br/>ECR Image Scan"]
            lambda["Lambda<br/>tero-alertas-escaneo-ecr"]
            snssec["SNS tero-seguridad"]
        end
    end

    mail(["Mail del equipo"])

    user -->|HTTP :80| alb
    adminuser -->|HTTP :8081| alb
    alb --> ui
    alb --> admin
    ui -->|"/api/*"| ialb
    checkout --> ialb
    ialb --> catalog & carts & orders & checkout
    catalog & carts & orders & admin & dbinit --> rds
    checkout --> redis
    sm -.->|"secretos al arrancar la tarea"| ecs
    ecs -.->|"pull de imágenes (vía NAT)"| ecr
    ecs -.->|logs y métricas| cw
    cw -->|alarma| sns --> mail
    ecr --> eb --> lambda -->|"CRITICAL/HIGH"| snssec --> mail
```

## Decisiones que se ven en el diagrama

| Qué | Por qué | Dónde se explica |
|---|---|---|
| ECS Fargate | Sin servidores que administrar; Academy no deja crear roles, y Fargate funciona con `LabRole`. | [ADR-003](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-003-ecs-base-de-datos-y-secretos.md) |
| ALB interno en lugar de Service Connect o Cloud Map | Academy no permite Cloud Map. El ALB interno da un DNS estable por servicio (un puerto cada uno) y health checks. | ADR-003 |
| Servicios, base y Redis en subnets privadas | Observación C del auditor: nada de la capa de datos es accesible desde internet; los security groups solo aceptan tráfico desde los servicios. | [módulo network](https://github.com/tero-devops-maurivarela002/tero-infra/tree/develop/modules/network) |
| Secrets Manager | Observación A: las contraseñas no están en el repo, ni en el state, ni en la task definition (solo el ARN). | [runbook de rotación](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/runbooks/rotacion-de-secretos.md) |
| Un NAT en dev y test, uno por zona en prod | Costo: el NAT es de lo más caro del ambiente. En prod se prioriza disponibilidad. | `envs/*.tfvars` |
| ECR y Lambda compartidos | La misma imagen se promueve entre ambientes: se publica y escanea una sola vez. | [ADR-002](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-002-backend-de-terraform.md), [alertas-escaneo-ecr.md](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/seguridad/alertas-escaneo-ecr.md) |

## Diferencias entre ambientes

| | dev | test | prod |
|---|---|---|---|
| Tareas por servicio | 1 | 1 | 2 |
| NAT Gateway | 1 | 1 | 1 por zona |
| RDS | single-AZ | single-AZ | Multi-AZ, deletion protection |
| Redis | 1 nodo | 1 nodo | 1 nodo + 1 réplica |
| ALB | — | — | deletion protection |
| Se despliega desde | `develop` | `release/*` | `main` (con aprobación) |

Los valores exactos están en [variables-y-outputs.md](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/terraform/variables-y-outputs.md).
