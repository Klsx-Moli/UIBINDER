# RISK_REGISTER — UIBINDER (2026-12-10)

## ORANGE

**RU-01 · Repositorio sin CI (corregido en PR #1).** No existía `.github/workflows/`. Nada impedía que `main` se rompiera: y de hecho estaba roto en 7 pruebas para cualquier instalación que no fuera la del autor.

## YELLOW

**RU-02 · El extra OCR instala ~150 MB.** Aislado en su propio trabajo de CI para no penalizar al backend. Decisión consciente, no accidental.

**RU-03 · Frontend sin verificar en CI.** `npm test` (vitest) y el typecheck de `apps/desktop` no se ejecutan: requieren resolver el build de Vite dentro del runner. Documentado como siguiente paso, **no simulado**.

**RU-04 · Pruebas que dependen de binarios externos.** Node y el motor OCR deben estar presentes o las pruebas se omiten. Un "todo verde" en un entorno sin esos binarios significa menos cobertura de la que sugiere el recuento.

## GREEN

**RU-05 · Ruta de fuente de Windows en una prueba.** Corregido con resolvedor portable.

**RU-06 · `pytest.ini` con separador de Windows.** Verificado: el fichero en Git **ya** usaba separador portable. No fue un cambio de este PR; se deja constancia para no atribuirle un arreglo que no hizo.
