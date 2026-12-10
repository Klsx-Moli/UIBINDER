# PENDING — UIBINDER (2026-12-10)

| # | Pendiente | Bloqueo |
|---|---|---|
| P-01 | Revisar y fusionar PR #1 | Revisión humana |
| P-02 | Añadir `npm test` (vitest) y typecheck de `apps/desktop` a CI | Requiere resolver el build de Vite en el runner |
| P-03 | Publicar `requirements-ocr.txt` como extra instalable (`pip install .[ocr]`) | Decisión de empaquetado |
| P-04 | Activar alertas de dependencias | Cambia configuración del repositorio |

## Incógnitas

| # | Incógnita | Qué la resolvería |
|---|---|---|
| Q-01 | Si el motor OCR funciona igual en Windows con `onnxruntime` frente a `onnxruntime-directml` | Ejecutar el job `ocr` en la matriz de Windows |
