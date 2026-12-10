# REPO_REPORT — UIBINDER (2026-12-10)

**Rama base:** `main`. **No existía ningún workflow**: `git ls-tree origin/main .github/workflows` devuelve vacío. Un repositorio sin CI en el que la suite solo pasaba en la máquina del autor.

## Línea base medida (Linux, Python 3.12)

| Comprobación | Antes | Después |
|---|---|---|
| `pytest` | 84 pasan, **7 fallan** | **91 pasan**, 0 fallan |
| OCR (`tests/test_ocr.py`) | 5 fallan | 5 pasan (motor instalado) |
| Analizador AST (`tests/test_analyzers.py`) | 2 fallan | pasan (`npm install`) |
| CI | **no existe** | Ubuntu + Windows × 3.11/3.12, más job de OCR |

## Causas raíz

1. **Ruta de fuente de Windows incrustada.** `make_text_image()` usaba `C:/Windows/Fonts/arialbd.ttf`. Sustituida por un resolvedor portable (`synthetic_font`) que prueba Arial de Windows/macOS, DejaVu y Liberation, y cae en la fuente escalable de Pillow.
2. **Motor OCR implementado pero no declarado.** `backend/vision/ocr.py` importa `rapidocr_onnxruntime`, ausente de `requirements.txt` y de cualquier extra. El fallo era "OCR no disponible" en toda instalación limpia. Ahora hay `requirements-ocr.txt` y las pruebas se **omiten con mensaje accionable** si el extra falta, en vez de fallar sin explicación.
3. **Puente Node sin declarar como prerrequisito de prueba.** Sin `npm install`, el backend degrada al fallback regex —correcto en producción, inservible para esas aserciones—. Las pruebas se omiten con motivo y CI instala las dependencias.

## Verificación

```
npm install                          -> 104 paquetes
pip install -r requirements-ocr.txt  -> engine: rapidocr
pytest                               -> 91 passed
```

## Resumen ejecutivo

El repositorio no tenía CI y su suite fallaba en 7 casos en una máquina limpia. Las tres causas eran de portabilidad (ruta de fuente de Windows, extra OCR no declarado, puente Node no documentado), no de lógica de producto. Ahora la suite pasa completa en Linux y existe pipeline en Ubuntu y Windows. Riesgo GREEN: pruebas, documentación y un fichero de dependencias opcionales. Siguiente acción: revisar el PR #1 y añadir el typecheck del frontend a CI, que hoy no se ejecuta.

## Verificación en CI de esta rama

| Workflow | Run | Resultado |
|---|---|---|
| CI | `48436727324` | **success** |

Medido el 2026-12-10 sobre `agent/Klsx-Moli/UIBINDER/20261210/fase0-baseline`. No es una promesa: es el resultado del pipeline del repositorio sobre estos commits.
