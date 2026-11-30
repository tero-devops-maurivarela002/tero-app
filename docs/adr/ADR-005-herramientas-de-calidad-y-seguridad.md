# ADR-005: Herramientas de calidad y seguridad en el pipeline, y sus umbrales

- **Estado:** Aceptado
- **Fecha:** 15/11/2026
- **Decisores:** Mauricio Varela
- **Tareas relacionadas:** DEVOPS-31, DEVOPS-32, DEVOPS-33, DEVOPS-34, DEVOPS-36, DEVOPS-38

## Contexto

Observaciones A y D del auditor: había secretos en el repo y no había análisis de código ni de dependencias. La letra pide SCA que **bloquee CRITICAL o HIGH con fix disponible**, escaneo de imagen **antes de publicarla**, SAST, un detector de secretos que **haga fallar el build** y umbrales de calidad que actúen como gate. Restricciones: repos públicos en GitHub, presupuesto cero en licencias y un integrante.

## Decisión

Un gate por etapa del pipeline de seguridad visto en clase (T09.0), todos como *required checks* de los rulesets:

| Etapa | Herramienta | Umbral que bloquea |
|---|---|---|
| Secretos | **Gitleaks**, con `fetch-depth: 0` (todo el historial) | 1 o más secretos no exceptuados |
| SAST | **Semgrep** (`p/default`, `p/owasp-top-ten` y `p/dockerfile`) | hallazgos ERROR o WARNING |
| Calidad | **SonarCloud**, quality gate *Sonar way* sobre código nuevo | gate *Failed* (cobertura ≥ 80 %, ratings A, duplicación ≤ 3 %) |
| SCA | **Trivy fs** (binario con checksum verificado) + **Dependabot** | CRITICAL o HIGH con parche (`--ignore-unfixed`) |
| Imagen | **Trivy image** antes del push a ECR | CRITICAL o HIGH con parche: la imagen no se publica |
| IaC | **Checkov** sobre Terraform (en tero-infra) | cualquier hallazgo sin `#checkov:skip` justificado |
| Runtime | **ECR scan on push** + Lambda (tero-infra) | no bloquea: avisa por mail |

Reglas comunes: las actions se fijan **por SHA de commit** (no por tag) y las **excepciones viven en el código**, al lado de lo que exceptúan y con su motivo (`.gitleaks.toml`, `.trivyignore`, `.semgrepignore`, `#checkov:skip`), así se revisan en el mismo PR.

## Alternativas consideradas

- **TruffleHog o detect-secrets** en vez de Gitleaks: equivalentes; Gitleaks es el visto en el lab T09-02 y tiene action oficial.
- **Solo SonarCloud** como SAST: su análisis de seguridad en el plan Free es limitado y no cubre Dockerfiles ni workflows; Semgrep sí, y corre sin cuenta.
- **Snyk o Grype** en vez de Trivy: Trivy cubre dependencias, imágenes e IaC con una sola herramienta y sin cuenta.
- **tfsec** en vez de Checkov: tfsec está siendo absorbido por Trivy; Checkov es el del lab T09-05.
- **Bloquear todas las severidades o incluir las sin parche:** el pipeline quedaría rojo por cosas que el equipo no puede arreglar (ej. CVEs de Debian sin parche). Se bloquea lo accionable y lo demás se documenta como excepción con fecha de revisión.
- **Quality gate propio en SonarCloud:** solo en planes pagos; *Sonar way* aplica a código nuevo (*Clean as You Code*) y no castiga el código heredado de Tero.

## Consecuencias

- Un PR no se puede mergear con un secreto, un CVE accionable, un hallazgo de SAST o código nuevo sin tests: las fallas aparecen en el PR, no en prod (*shift-left*).
- Hay **dos opiniones independientes** sobre cada imagen (Trivy en el build, ECR después de publicar).
- Mantenimiento: excepciones con fecha de revisión, Dependabot con cooldown de 7 días para no actualizar a versiones recién publicadas (ataques de cadena de suministro).
- Límites conocidos: Semgrep no detectó el XSS de `innerHTML` en ui y admin (lo encontró una revisión manual; ver [informe de seguridad](../informe-seguridad.md)); SonarCloud Free no analiza ramas `release/*` ni `main` (el SHA ya se analizó en `develop`).
