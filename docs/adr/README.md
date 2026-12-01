# Decisiones de arquitectura (ADRs)

Cada ADR cuenta una decisión con su **contexto**, la **decisión**, las **alternativas** que se descartaron y sus **consecuencias**. La numeración es única entre los dos repos.

| ADR | Decisión | Repo |
|---|---|---|
| [ADR-001](ADR-001-estrategia-de-branching.md) | Git Flow y dos repos (app e infra) | ambos |
| [ADR-002](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-002-backend-de-terraform.md) | Backend de Terraform en S3 con lock nativo, un state por ambiente | tero-infra |
| [ADR-003](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-003-ecs-base-de-datos-y-secretos.md) | ECS Fargate, ALB interno, RDS/Redis y secretos fuera del state | tero-infra |
| [ADR-004](ADR-004-promocion-de-la-misma-imagen.md) | Promover la misma imagen (tag = SHA) con gates por SHA | tero-app |
| [ADR-005](ADR-005-herramientas-de-calidad-y-seguridad.md) | Herramientas de calidad y seguridad, y sus umbrales | tero-app |
| [ADR-006](ADR-006-tests-de-integracion-con-newman.md) | Tests de integración con Newman como gate entre ambientes | tero-app |
| [ADR-007](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-007-observabilidad-con-cloudwatch.md) | Observabilidad con CloudWatch | tero-infra |
| [ADR-008](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/adr/ADR-008-lambda-de-alertas-de-escaneo.md) | Lambda de alertas del escaneo de ECR (serverless) | tero-infra |
| [ADR-009](ADR-009-estructura-de-los-pipelines.md) | Cuántos pipelines hay y por qué | tero-app |

Lo aprendido en el camino está en [lecciones-aprendidas.md](../lecciones-aprendidas.md).
