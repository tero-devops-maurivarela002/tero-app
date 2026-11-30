# Diagramas (DEVOPS-53)

Los diagramas están en [Mermaid](https://mermaid.js.org/), dentro de los `.md`: GitHub los dibuja solos y quedan versionados junto al código, así que se actualizan en el mismo PR que cambia lo que muestran.

| Diagrama | Qué muestra |
|---|---|
| [Arquitectura](arquitectura.md) | Cómo corre Tero en AWS: red, balanceadores, ECS Fargate, datos, secretos, observabilidad y lo compartido (ECR y la Lambda). |
| [Pipeline de CI/CD](pipeline.md) | Todas las etapas del pipeline de tero-app, con las de seguridad marcadas, los gates entre ambientes y el pipeline de Terraform. |
| [Branching](branching.md) | Git Flow: ramas, PRs, qué ambiente despliega cada una. |
| [Observabilidad](observabilidad.md) | De dónde salen los logs, métricas y alertas, y a quién le llegan. |
