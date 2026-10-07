# TDD en el pipeline: Red → Green

Para `notaNecesariaTercerCorte(corte1, corte2)` seguí el ciclo TDD completo y lo dejé **visible en el historial de commits y en Actions**:

| Fase | Commit | Contenido del commit | Pipeline |
|---|---|---|---|
| 🔴 RED | `e539684` | **Solo** `NotaNecesariaTest.java` (ningún cambio en `src/main`) | CI #2: rojo por compilación |
| 🟢 GREEN | `d5f0a54` | **Solo** la implementación en `CalculadoraNotas.java` | CI #3: verde, 27 pruebas |

Cada fase va en su propio commit: el commit RED contiene únicamente la prueba, de modo que el rojo se ve en el pipeline *antes* de que exista cualquier implementación.

## La especificación

La nota necesaria en el tercer corte para llegar a 3.0 de definitiva, con pesos 30 % - 30 % - 40 %:

```
nota = (3.0 − 0.3·corte1 − 0.3·corte2) / 0.4      redondeada hacia ARRIBA a una décima
```

- Redondeo **hacia arriba** (no al más cercano): redondear hacia abajo dejaría al estudiante en 2.99… y reprobado.
- Si el resultado es negativo, ya aprobó: se devuelve `0.0`.
- Si pide más de 5.0, ya no es posible aprobar: `IllegalStateException`.
- Notas fuera de 0.0 – 5.0: `IllegalArgumentException`.

## Diseño de las pruebas (`NotaNecesariaTest`, 16 pruebas)

Escribí las pruebas pensando en las **fronteras** y en dónde puede equivocarse el redondeo, no solo en los casos del enunciado:

| Caso (corte 1, corte 2) | Esperado | Por qué lo incluí |
|---|---|---|
| 3.0, 3.0 | 3.0 | Caso del enunciado (1.8 acumulados → 1.2 / 0.4 = 3.0 exacto) |
| 2.0, 2.0 | 4.5 | Caso del enunciado |
| 3.5, 2.8 | 2.8 | Caso del enunciado: 2.775 **sube** a 2.8 (el redondeo normal daría 2.8 también, pero hacia abajo daría 2.7) |
| 5.0, 5.0 | 0.0 | Caso del enunciado: el cálculo da −3.0, se devuelve 0.0 |
| 1.0, 1.0 | `IllegalStateException` | Caso del enunciado: pediría 6.0 |
| **1.7, 1.7** | **5.0** | *Propio:* 4.95 sube a 5.0; es la **última combinación posible** |
| **1.6, 1.7** | `IllegalStateException` | *Propio:* pide 5.025, que sube a 5.1: **el primer valor imposible** (la frontera exacta del error) |
| **4.0, 4.0** | **1.5** | *Propio:* resultado exacto, sin que el redondeo intervenga |
| **0.0, 5.0** y **5.0, 0.0** | **3.8** (ambos) | *Propio:* 3.75 sube a 3.8; y el orden de los cortes no cambia el resultado (pesos iguales) |
| **4.5, 4.5** | **0.8** | *Propio:* 0.75 sube a 0.8 |
| **0.0, 0.0** | `IllegalStateException` | *Propio:* sin ninguna nota (necesitaría 7.5) |
| −0.1 / 5.1 / 5.5 / −2.0 | `IllegalArgumentException` | *Propio:* valida la entrada igual que `calcularDefinitiva` |

Los casos con 1.7 y 1.6 son los más importantes: si alguien cambiara `CEILING` por `HALF_UP`, el caso 1.7 / 1.7 (4.95) seguiría pasando pero 1.6 / 1.7 (5.025 → 5.0 en vez de 5.1) dejaría de lanzar la excepción y la prueba lo detectaría.

## 🔴 RED: la prueba sin implementación (CI #2)

Subí `NotaNecesariaTest.java` llamando a un método que todavía no existe (commit `e539684`).

![Historial con CI #2 en rojo](images/07-run2-lista.png)

*CI #2 («Paso 3 (RED): prueba de notaNecesariaTercerCorte sin implementación») terminó en rojo en 16 s; CI #1 sigue en verde.*

![Resumen de CI #2](images/08-run2-resumen-rojo-compilacion.png)

**Cómo leo esta captura:**

- **Status: Failure**, duración total 16 s; el job `Build, pruebas y cobertura` falló a los **11 s**, muy pronto: no llegó a ejecutar ni una prueba.
- El resumen no muestra un porcentaje, sino el mensaje de mi paso de resumen: **«No se generó reporte de cobertura (¿falló la compilación o las pruebas?)»**. JaCoCo nunca corrió.
- **`Artifacts: —`**: no hay artefacto, porque no existía ni `surefire-reports/` ni `site/jacoco/` (el paso de publicación tiene `if-no-files-found: ignore`, así que no estorba).

![Anotaciones con cannot find symbol](images/09-run2-anotaciones-cannot-find-symbol.png)

- Las anotaciones dicen **`cannot find symbol`** y apuntan a `src/test/java/edu/unisabana/dyas/notas/NotaNecesariaTest.java` en las líneas **22, 27, 41, 47, 52 y 58**. Son exactamente las 6 líneas de la prueba donde llamo a `notaNecesariaTercerCorte(...)`.
- Aparecen 10 anotaciones, no 6, porque Maven imprime cada error de compilación dos veces (durante la compilación y en el resumen `COMPILATION ERROR`) y GitHub solo muestra las primeras 10.

**Por qué este es un rojo válido de TDD:** falla *por la razón correcta*. El error no es un descuido mío en la sintaxis, sino que el método que la prueba exige todavía no existe. Es el mismo punto de partida que tiene cualquier función antes de escribirse.

## 🟢 GREEN: la implementación mínima que cumple (CI #3)

En el commit `d5f0a54` agregué solo la implementación:

```java
public double notaNecesariaTercerCorte(double corte1, double corte2) {
    BigDecimal acumulado = validar(corte1, "corte 1").multiply(PESO_CORTE_1)
            .add(validar(corte2, "corte 2").multiply(PESO_CORTE_2));
    BigDecimal necesaria = NOTA_APROBATORIA.subtract(acumulado)
            .divide(PESO_CORTE_3, 1, RoundingMode.CEILING)
            .max(NOTA_MINIMA);
    if (necesaria.compareTo(NOTA_MAXIMA) > 0) {
        throw new IllegalStateException(
                "Ya no es posible aprobar: se necesitaría " + necesaria + " en el tercer corte");
    }
    return necesaria.doubleValue();
}
```

Decisiones de diseño:

- **`BigDecimal` y no `double`:** con `double`, la cuenta `(3.0 - (0.3*4.0 + 0.3*4.0)) / 0.4` da `1.5000000000000002`, y al redondear hacia arriba a una décima saldría **1.6 en lugar de 1.5**; con 3.0 y 3.0 daría `3.0000000000000004` → **3.1 en lugar de 3.0**. Por eso mis pruebas incluyen casos de resultado exacto (4.0 / 4.0 → 1.5 y 3.0 / 3.0 → 3.0): son los que delatarían ese error. Es la misma razón por la que `calcularDefinitiva` de la plantilla ya usa `BigDecimal`.
- **`RoundingMode.CEILING`** a una cifra decimal: implementa el «hacia arriba» de la especificación.
- **`.max(NOTA_MINIMA)`** en lugar de un `if (necesaria < 0)`: expresa «nunca menos de 0.0» en una sola expresión; el caso 5.0 / 5.0 de las pruebas lo cubre.
- **`validar(...)` reutilizado:** la validación de rango es la misma de `calcularDefinitiva`, así que el mensaje de error y el comportamiento son consistentes.

![Resumen de CI #3 en verde](images/10-run3-resumen-verde.png)

**Cómo leo esta captura:** Status **Success** a los 20 s (el job tardó 15 s) y **Cobertura de líneas: 100.0 % (24 de 24)**. Pasé de 16 a 24 líneas ejecutables: las 8 líneas nuevas del método quedaron todas cubiertas por las pruebas que ya existían.

![Pasos del job en CI #3](images/11-run3-pasos-del-job.png)

Todos los pasos del job salen en verde. El que importa es **«Compilar, probar y verificar cobertura»** (8 s). Su log:

![Log de CI #3: 27 pruebas, 0 fallos](images/12-run3-log-27-pruebas.png)

```
[INFO] Compiling 2 source files with javac [debug release 17] to target/test-classes
[INFO] Running edu.unisabana.dyas.notas.NotaNecesariaTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0 ... in edu.unisabana.dyas.notas.NotaNecesariaTest
[INFO] Running edu.unisabana.dyas.notas.CalculadoraNotasTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0 ... in edu.unisabana.dyas.notas.CalculadoraNotasTest
[INFO] Tests run: 27, Failures: 0, Errors: 0, Skipped: 0
[INFO] --- jacoco:0.8.15:check (verificar-umbral) @ calculadora-notas ---
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

**Análisis del log:**

- `Compiling 2 source files`: ahora sí compilan las clases de prueba (`NotaNecesariaTest` y `CalculadoraNotasTest`); en el rojo anterior este paso era el que fallaba.
- **16 + 11 = 27 pruebas, 0 fallos:** mis 16 casos nuevos más las 11 de la plantilla. Ninguna se rompió al agregar la implementación.
- `jacoco:check` pasa («All coverage checks have been met») y el build termina en `BUILD SUCCESS`.

**Resultado del ciclo:** el mismo conjunto de pruebas que estaba en rojo por compilación (CI #2) pasa a verde con solo agregar el código (CI #3), sin tocar las pruebas. Eso es lo que demuestra el ciclo Red → Green. Lo que sigue es qué pasa cuando el código crece *sin* pruebas: [Cobertura](Cobertura).
