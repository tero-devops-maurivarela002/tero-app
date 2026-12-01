# Evidencias del Sprint 5 (01 al 07/12)

| Tarea | Evidencia | Qué muestra |
|---|---|---|
| DEVOPS-55 | [DEVOPS-55-rollback-dev.png](DEVOPS-55-rollback-dev.png) | Primer uso del workflow **Rollback** (30/11/2026): dev corría `43e37dc` (merge del PR #40) y se volvió a `f99ace5` (el deploy anterior) en 3 min 52 s. El script verificó las 6 imágenes en ECR, registró una revisión nueva de cada task definition (solo cambia la imagen), esperó a que los 6 servicios quedaran estables con esa imagen y pasó el smoke test; después Newman (solo lectura) en verde. El merge siguiente a `develop` volvió a desplegar la punta de la rama, como explica el [runbook](../../runbooks/rollback.md). |
| DEVOPS-15 | [DEVOPS-15-tablero-sprint5-cierre.png](DEVOPS-15-tablero-sprint5-cierre.png) | Tablero de Jira al cierre del Sprint 5 (30/11 al 07/12): las 6 tareas (DEVOPS-15, 52, 53, 54, 55 y 57) en **Listo**, 14 puntos completados, 0 en curso y 0 pendientes. |
