# Flujo de observabilidad

```mermaid
flowchart LR
    subgraph ecs["ECS Fargate (tero-<amb>)"]
        svc["6 servicios<br/>logs JSON a stdout"]
    end
    alb["ALB público"]

    subgraph cw["CloudWatch"]
        logs["Log groups<br/>/tero/&lt;amb&gt;/&lt;servicio&gt;"]
        li["Logs Insights<br/>consultas guardadas"]
        ci["Container Insights<br/>CPU, memoria, tareas"]
        albm["Métricas del ALB<br/>RequestCount, 5xx, TargetResponseTime"]
        dash["Dashboard<br/>tero-&lt;amb&gt;-operacion"]
        al1["Alarma disponibilidad<br/>HealthyHostCount &lt; 1"]
        al2["Alarma errores 5xx"]
        al3["Alarma latencia p95"]
    end
    sns["SNS tero-&lt;amb&gt;-alertas"]
    mail(["Mail del equipo"])
    rb["Runbook de cada alarma"]

    svc -->|"driver awslogs"| logs --> li
    svc --> ci
    alb --> albm
    ci & albm --> dash
    albm --> al1 & al2 & al3
    al1 & al2 & al3 -->|"ALARM y OK"| sns --> mail
    mail -.->|"el mail trae el link"| rb
```

Detalle: [logs-json.md](../observabilidad/logs-json.md) y los runbooks de [disponibilidad](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/runbooks/alerta-disponibilidad.md) y [errores y latencia](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/runbooks/alerta-errores-y-latencia.md). La alerta de seguridad de ECR (Lambda) está en el [diagrama de arquitectura](arquitectura.md).
