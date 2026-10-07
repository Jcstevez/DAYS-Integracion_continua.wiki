# Evidencias

Resumen de todo lo que pasó en el repositorio, en orden cronológico, y comparación de los tres tipos de rojo que provoqué.

## Historial de ejecuciones

Todas las ejecuciones del 7 de octubre de 2026, en [Actions](https://github.com/Jcstevez/DAYS-Integracion_continua/actions):

![Historial de las primeras 5 ejecuciones](images/20-historial-5-ejecuciones.png)

| CI | Commit | Mensaje del commit | Evento / rama | Job principal | Pruebas | Cobertura de líneas | Resultado |
|---|---|---|---|---|---|---|---|
| #1 | `1a34115` | Paso 2: primer pipeline en verde con integrantes.txt | push · `main` | 27 s | 11 (plantilla) | 100 % (16/16) | 🟢 |
| #2 | `e539684` | Paso 3 (RED): prueba de notaNecesariaTercerCorte sin implementación | push · `main` | 11 s | no llegó a ejecutarlas | no se generó | 🔴 compilación |
| #3 | `d5f0a54` | Paso 3 (GREEN): implementa notaNecesariaTercerCorte | push · `main` | 15 s | 27 | 100 % (24/24) | 🟢 |
| #4 | `2c2a83d` | Paso 4 (RED por cobertura): agrega concepto() sin pruebas | push · `main` | 19 s | 27 | **75 % (24/32)** | 🔴 cobertura |
| #5 | `7d72560` | Paso 4 (GREEN): pruebas de concepto() con aserciones en cada frontera | push · `main` | 22 s | 38 | 100 % (32/32) | 🟢 |
| #6 | `aa29466` | Retos opcionales: matriz Java 17/21 y badge del pipeline | push · `main` | 19 s | 38 (×3 jobs) | 100 % | 🟢 |
| #7 | `8c3f552` | Demo: rompe una prueba a propósito para bloquear el Pull Request | push · `demo/pr-bloqueado` | 29 s | 38 (1 fallo) | no se generó | 🔴 pruebas |
| PR #1 | `8c3f552` | mismo commit, hacia `main` | pull_request | — | — | — | 🔴 merge bloqueado |

El historial de commits del fork queda así (cada fase del ciclo en su propio commit):

![Repositorio con 18 commits y 5 por delante del original](images/21-repositorio-18-commits.png)

## Los tres tipos de rojo, lado a lado

Un pipeline en rojo no es un solo problema: según la fase de `mvn verify` donde muere, dice algo distinto.

| | 🔴 Compilación | 🔴 Pruebas fallidas | 🔴 Cobertura |
|---|---|---|---|
| **Run** | CI #2 | CI #7 | CI #4 |
| **Fase de Maven** | `test-compile` | `test` (Surefire) | `verify` (`jacoco:check`) |
| **Mensaje clave** | `cannot find symbol` | `expected: <1.0> but was: <0.0>` | `Rule violated … lines covered ratio is 0.75, but expected minimum is 0.80` |
| **¿Se ejecutaron las pruebas?** | No | Sí: 38, 1 falló | Sí: 27 pasaron |
| **¿Hay reporte de cobertura?** | No | No (JaCoCo no llega a correr) | Sí (75.0 %, 24 de 32) |
| **Resumen del run** | «No se generó reporte de cobertura» | «No se generó reporte de cobertura» | «Cobertura de líneas: 75.0 % (24 de 32)» |
| **Artefacto `reportes`** | Ninguno (`Artifacts: —`) | Sí, con `surefire-reports/` | Sí, con Surefire y JaCoCo |
| **Qué anotación aparece** | 10 errores `cannot find symbol` con archivo y línea | Test fallido con su nombre y línea | Solo `Process completed with exit code 1` |
| **Dónde mirar** | Anotaciones del run | Log: bloque `Failures:` | Log: `[WARNING] Rule violated` |
| **Qué significa** | El programa no se puede construir | El programa se comporta mal | El código nuevo no tiene pruebas |

Para cada uno, el análisis del log está en [TDD Red → Green](TDD-Red-Green) (compilación), [Rama protegida](Rama-protegida) (pruebas) y [Cobertura](Cobertura) (umbral).

## Cómo reviso un pipeline en rojo

1. En **Actions**, abro la ejecución y miro el **resumen**: el porcentaje de cobertura o el mensaje «No se generó reporte» ya orientan.
2. Reviso las **anotaciones**: en los errores de compilación traen archivo y línea.
3. Entro al job **`Build, pruebas y cobertura`**, expando el paso **«Compilar, probar y verificar cobertura»** y busco `Tests run:` y `[ERROR]` / `[WARNING] Rule violated`.
4. Descargo el artefacto **`reportes`** (sección *Artifacts*), lo descomprimo y abro `site/jacoco/index.html` para ver qué métodos y líneas quedaron sin cubrir.

## Cómo reproducir el pipeline en local

```bash
mvn -B verify
```

Ejecuta lo mismo que el pipeline: compila, corre las pruebas, genera el reporte en `target/site/jacoco/index.html` y falla si la cobertura de líneas es menor al 80 %.

## Índice de capturas

| # | Captura | Dónde está explicada |
|---|---|---|
| 01–06 | Fork, Actions habilitado, CI #1 y su reporte JaCoCo | [El pipeline](El-pipeline) |
| 07–12 | CI #2 (rojo por compilación) y CI #3 (verde) | [TDD Red → Green](TDD-Red-Green) |
| 13–19, 32 | CI #4 (rojo por cobertura) y CI #5 (verde) con sus reportes JaCoCo | [Cobertura](Cobertura) |
| 20–22 | Historial, repositorio y badge del README | esta página y [El pipeline](El-pipeline) |
| 23 | CI #6: matriz Java 17 y 21 | [El pipeline](El-pipeline) |
| 24–27 | Ruleset `proteger-main` | [Rama protegida](Rama-protegida) |
| 28–31 | CI #7 (rojo por pruebas) y Pull Request #1 bloqueado | [Rama protegida](Rama-protegida) |
