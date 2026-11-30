# ADR-006: Tests de integración con Postman/Newman como gate entre ambientes

- **Estado:** Aceptado
- **Fecha:** 23/11/2026
- **Decisores:** Mauricio Varela
- **Tarea relacionada:** DEVOPS-39

## Contexto

La letra pide integrar **un** tipo de test (funcional, de integración o de carga). Tero tiene 6 servicios en 4 lenguajes; los tests unitarios (DEVOPS-25) prueban cada uno por separado, pero los errores típicos de una migración a la nube son **entre servicios**: una URL mal configurada, un servicio que no llega a la base o a Redis, un contrato JSON que cambió de un lado.

## Decisión

- Una colección de **Postman** versionada (`tests/integration/tero.postman_collection.json`) que entra por el UI, como un navegador, y recorre el **flujo de compra completo** (catálogo → carrito → checkout → orden). 13 requests, 28 aserciones, incluidos casos inválidos (422 y 400).
- Se corre con **Newman 6.2.3** (versión fija) desde `scripts/tests-integracion.sh`, igual en local, en CI y contra AWS.
- Corre en **cuatro lugares**: en cada PR contra la tienda levantada con `docker compose` (gate para construir imágenes), contra dev (`integration-dev`, gate para test), contra test (`integration-test`, gate para prod) y en prod solo la carpeta de lectura (`smoke-prod`), para no crear órdenes de prueba.

## Alternativas consideradas

- **k6 (carga):** útil para la alarma de latencia, pero no prueba que el flujo funcione. Quedó como mejora.
- **Tests end-to-end con navegador (Playwright):** más fieles a la UI, pero más lentos y frágiles para un gate.
- **Pact (contratos):** muy bueno entre servicios, pero exige tocar el código de los 6 servicios en 4 lenguajes.

## Consecuencias

- Una versión solo avanza de ambiente si su flujo de compra funciona **en el ambiente real** (ALB, ECS, RDS, ElastiCache), no solo en compose.
- La colección se puede abrir en Postman para mostrarla o depurar.
- Cada corrida crea una orden de prueba en dev y test (cliente `newman-<timestamp>`); en prod no.
- No mide rendimiento: la alarma de latencia p95 se probó a mano.
