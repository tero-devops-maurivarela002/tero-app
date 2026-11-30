# Pipeline de CI/CD

El pipeline está en [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml). Cada etapa es un job con nombre propio, encadenado con `needs`: si un gate falla, lo que viene después no corre y no se publica ni se despliega nada. Las etapas de **seguridad** están en rojo, las de **calidad y tests** en azul y las de **entrega** en verde.

```mermaid
flowchart TB
    pr(["PR o push"])

    subgraph ci["CI: corre en cada PR y en cada push"]
        gitleaks["gitleaks<br/>secretos en TODO el historial"]
        build["build-test ×6<br/>compila + tests unitarios + cobertura"]
        semgrep["semgrep<br/>SAST (OWASP Top 10)"]
        trivyfs["trivy-fs<br/>SCA: CRITICAL/HIGH con parche"]
        sonar["sonarcloud<br/>quality gate Sonar way"]
        integ["integration<br/>Newman con docker compose"]
        docker["docker-build ×6<br/>build + Trivy image<br/>push a ECR (tag = SHA)"]
    end

    subgraph dev["develop → dev"]
        ddev["deploy-dev<br/>ECS rolling update + smoke"]
        idev["integration-dev<br/>Newman contra dev"]
    end

    subgraph test["release/* → test"]
        dtest["deploy-test<br/>gate: integration-dev verde<br/>para ese SHA"]
        itest["integration-test<br/>Newman contra test"]
    end

    subgraph prod["main → prod"]
        gate["gate-prod<br/>integration-test verde<br/>para el SHA de la release"]
        aprob{{"aprobación manual<br/>environment production"}}
        dprod["deploy-prod<br/>misma imagen, sin rebuild"]
        smoke["smoke-prod<br/>Newman solo lectura"]
    end

    ecrscan["ECR scan on push<br/>→ Lambda → mail"]

    pr --> gitleaks
    gitleaks --> build & semgrep & trivyfs
    build --> sonar & integ
    build & semgrep & trivyfs & sonar & integ --> docker
    docker -->|"push a develop"| ddev --> idev
    docker -.->|"imagen nueva en ECR"| ecrscan
    idev -.->|"mismo SHA"| dtest
    docker -->|"push a release/*"| dtest --> itest
    itest -.->|"mismo SHA"| gate
    docker -->|"merge a main"| gate --> aprob --> dprod --> smoke

    classDef seg fill:#fde2e1,stroke:#c62828,color:#000
    classDef cal fill:#e3f0fd,stroke:#1565c0,color:#000
    classDef ent fill:#e5f5e8,stroke:#2e7d32,color:#000
    class gitleaks,semgrep,trivyfs,docker,ecrscan seg
    class build,sonar,integ,idev,itest,smoke cal
    class ddev,dtest,gate,dprod ent
```

## Las etapas de seguridad (shift-left)

Siguen el pipeline de seguridad que se vio en clase (T09.0), lo más temprano posible:

| Etapa de clase | Herramienta | Job | Qué frena |
|---|---|---|---|
| Gestión de secretos | Gitleaks | `gitleaks` | Cualquier secreto en el historial completo (`fetch-depth: 0`). |
| SAST (code) | Semgrep, y SonarCloud para calidad | `semgrep`, `sonarcloud` | Hallazgos ERROR o WARNING; quality gate *Failed*. |
| SCA (build) | Trivy fs y Dependabot | `trivy-fs` | CVE CRITICAL o HIGH con parche disponible en las dependencias. |
| Imagen (antes de publicar) | Trivy image | `docker-build` | CVE CRITICAL o HIGH con parche en la imagen: no se publica en ECR. |
| IaC scan (test) | Checkov | `checkov` (tero-infra) | Hallazgos de Terraform sin justificar. |
| Run (después de publicar) | ECR scan + Lambda | fuera del pipeline | No frena: avisa por mail si una imagen ya publicada tiene CRITICAL/HIGH (ej. un CVE nuevo). |

Umbrales y motivos: [quality-gates.md](../quality-gates.md). Hallazgos y excepciones: [informe-seguridad.md](../informe-seguridad.md).

## Gates entre ambientes

La imagen se construye **una sola vez** (en `develop`) y se promueve por SHA. Cada ambiente exige que el anterior haya pasado su prueba con **ese mismo SHA** (`scripts/verificar-gate.sh` consulta la API de Actions):

```mermaid
flowchart LR
    a["dev<br/>integration-dev ✔"] -->|"release/x.y"| b["test<br/>integration-test ✔"] -->|"merge a main + aprobación"| c["prod<br/>smoke-prod ✔"]
```

Detalle: [promocion.md](../cd/promocion.md).

## Pipeline de la infraestructura (tero-infra)

```mermaid
flowchart LR
    p(["PR o push en tero-infra"]) --> v["validate<br/>fmt · validate · terraform test<br/>tests de la Lambda"]
    p --> ck["checkov<br/>IaC scan"]
    v & ck --> dev["dev<br/>plan en PR · apply al mergear a develop<br/>+ db-init"]
    v & ck --> t["test<br/>plan en PR · apply al mergear a main"]
    t --> pr{{"aprobación manual"}} --> pd["prod<br/>apply + db-init"]

    classDef seg fill:#fde2e1,stroke:#c62828,color:#000
    class ck seg
```

Detalle: [pipeline de Terraform](https://github.com/tero-devops-maurivarela002/tero-infra/blob/develop/docs/pipeline/terraform.md).
