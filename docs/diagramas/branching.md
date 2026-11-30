# Estrategia de branching: Git Flow

La justificación (por qué Git Flow y no trunk-based o GitHub Flow) está en [ADR-001](../adr/ADR-001-estrategia-de-branching.md). Resumen: cada ambiente tiene su rama, y así se ve en el historial qué versión corre en cada uno; las releases pasan por test antes de llegar a prod.

```mermaid
gitGraph
    commit id: "baseline"
    branch develop
    checkout develop
    commit id: "setup"
    branch feature/DEVOPS-25-ci
    checkout feature/DEVOPS-25-ci
    commit id: "DEVOPS-25: pipeline"
    commit id: "fix por revisión"
    checkout develop
    merge feature/DEVOPS-25-ci id: "PR #10 → dev"
    branch feature/DEVOPS-29-promocion
    checkout feature/DEVOPS-29-promocion
    commit id: "DEVOPS-29"
    checkout develop
    merge feature/DEVOPS-29-promocion id: "PR #28 → dev"
    branch release/1.0
    checkout release/1.0
    commit id: "→ test" type: HIGHLIGHT
    checkout main
    merge release/1.0 id: "PR #31 → prod" type: HIGHLIGHT
    checkout develop
    merge release/1.0 id: "release → develop"
    commit id: "sigue el desarrollo"
```

## Ramas

| Rama | Vida | Sale de | Entra a | Despliega en | Protección |
|---|---|---|---|---|---|
| `main` | permanente | — | — | **prod** (con aprobación) | PR obligatorio, 1 aprobación de otro integrante (CODEOWNERS), checks requeridos, solo *merge commit* |
| `develop` | permanente | `main` | `release/*` | **dev** | PR obligatorio, 1 aprobación, checks requeridos |
| `feature/DEVOPS-XX-descripcion` | corta (una tarea de Jira) | `develop` | `develop` por PR | — (CI completo en el PR) | — |
| `release/x.y` | corta | `develop` | `main` por PR (y `develop`) | **test** | — |
| `hotfix/descripcion` | corta | `main` | `main` y `develop` | prod (por el PR a `main`) | — |

## Convenciones

- **Commits:** `DEVOPS-XX: descripción` (la clave de Jira enlaza el commit con la tarea).
- **PRs:** a `develop`, con descripción, revisión del otro integrante y todos los checks en verde. Ejemplos con comentarios de revisión: [#10](https://github.com/tero-devops-maurivarela002/tero-app/pull/10) y [#28](https://github.com/tero-devops-maurivarela002/tero-app/pull/28).
- **Release a `main`:** siempre con *merge commit* (no squash), porque `gate-prod` toma el SHA de la release del segundo padre del merge. Si se usara squash, `gate-prod` falla antes de pedir aprobación y prod no cambia.
- Lo mismo vale en tero-infra: `develop` → dev, `main` → test y prod.
