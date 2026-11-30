# ADR-004: Promover la misma imagen entre ambientes, con gates por SHA

- **Estado:** Aceptado
- **Fecha:** 23/11/2026
- **Decisores:** Mauricio Varela
- **Tareas relacionadas:** DEVOPS-26, DEVOPS-28, DEVOPS-29

## Contexto

La observación E del auditor: *no se sabe qué versión corre y no se puede repetir un deploy*. La letra pide pipelines para dev, test y prod con **quality gates entre ambientes**. Además, el lab de AWS Academy tiene crédito limitado (USD 50): test y prod no pueden estar prendidos todo el tiempo.

Si cada ambiente reconstruyera su imagen, lo que llega a prod no sería lo que se probó en test: otra corrida de `npm install` o `apk add` puede traer otra versión de una dependencia.

## Decisión

1. **Build once, deploy many.** La imagen se construye una sola vez, en el merge a `develop`, con **tag = SHA completo del commit**. ECR es **IMMUTABLE**: un tag no se puede pisar.
2. **La rama elige el ambiente** (Git Flow, [ADR-001](ADR-001-estrategia-de-branching.md)): `develop` → dev, `release/*` → test, `main` → prod. test y prod **no construyen**: despliegan la imagen de ese SHA que ya está en ECR.
3. **Gates por SHA:** antes de desplegar, `scripts/verificar-gate.sh` consulta la API de GitHub Actions y exige que **ese mismo SHA** haya pasado la prueba del ambiente anterior (`integration-dev` para entrar a test, `integration-test` para entrar a prod).
4. **Prod con aprobación manual** (environment `production` con *required reviewers*). El gate corre antes de la aprobación, así quien aprueba ve qué SHA va a salir.
5. **El deploy cambia solo la imagen** de la task definition (`scripts/desplegar-ecs.sh`): registra una revisión nueva y hace *rolling update*. Variables, secretos y recursos los maneja Terraform.
6. **Merge a `main` solo con merge commit**: el SHA a promover es el 2.º padre del merge (la punta de la release).

## Alternativas consideradas

- **Reconstruir en cada ambiente:** más simple de armar, pero rompe la garantía de que se prueba lo mismo que se despliega. Descartada.
- **Tags semver (`v1.0.0`) en lugar del SHA:** más legibles, pero agregan un paso manual y un tag se puede reusar por error. El SHA ya identifica la versión y su código. Si hiciera falta, se puede agregar un tag semver extra a la misma imagen.
- **Un workflow de "promote" manual** (elegir SHA y ambiente a mano): flexible, pero se pierde la trazabilidad rama ↔ ambiente. Se usa solo para el rollback ([runbook](../runbooks/rollback.md)).
- **Continuous Deployment a prod sin aprobación:** la clase marcó que requiere mucha madurez (cobertura alta, rollback automático, monitoreo). Con la cobertura actual (ver [informe de calidad](../informe-calidad.md)) no corresponde.

## Consecuencias

- Siempre se sabe qué corre en cada ambiente: el tag de la imagen es el commit (pestaña *Deployments* de GitHub, o la task definition en ECS).
- El **rollback** es volver a desplegar un SHA anterior, que sigue en ECR (se guardan las últimas 30 imágenes).
- Un commit hecho directo en `release/*` no puede llegar a test: no tiene `integration-dev`. Los arreglos van por `develop` y la release se adelanta (fast-forward).
- Si se mergea la release con squash, `gate-prod` falla antes de pedir aprobación: prod no cambia, pero hay que rehacer el merge. Por eso el ruleset de `main` solo permite *merge commit*.
- Que test y prod existan solo cuando se prueba una release es aceptable para un proyecto académico; en una empresa estarían siempre arriba.
