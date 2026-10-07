# Umbral de cobertura (80 %)

## Cómo está configurado

JaCoCo mide la cobertura en cada `mvn verify` y **hace fallar el build** si la proporción de **líneas cubiertas** del proyecto es menor que `0.80` (configuración completa en [El pipeline](El-pipeline)). Mi paso «Resumen de cobertura» lee `target/site/jacoco/jacoco.csv` y publica el porcentaje en el resumen de cada ejecución.

La demostración tiene dos tiempos: primero agrego código **sin pruebas** y el pipeline me frena; después escribo las pruebas y el pipeline vuelve a verde.

## 🔴 RED por cobertura: código nuevo sin pruebas (CI #4)

En el commit `2c2a83d` agregué el método `concepto(double definitiva)` (Excelente / Sobresaliente / Aprobado / Reprobado) **sin ninguna prueba**.

![Resumen de CI #4 en rojo por cobertura](images/13-run4-resumen-rojo-cobertura.png)

**Cómo leo esta captura:**

- **Status: Failure**, 23 s en total (el job duró 19 s), pero esta vez **sí hay resumen de cobertura: 75.0 % (24 de 32)**. Las 8 líneas de `concepto()` suman 32 líneas ejecutables y solo se cubren las 24 de antes.
- 24 / 32 = **0.75**, por debajo del 0.80 exigido.
- La única anotación de error es genérica: `Process completed with exit code 1`. El motivo está en el log.
- `Artifacts: 1`: a diferencia del rojo por compilación, aquí sí hay reporte para revisar.

![Log de CI #4: Rule violated](images/14-run4-log-rule-violated.png)

```
[INFO] Running edu.unisabana.dyas.notas.NotaNecesariaTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0 ...
[INFO] Running edu.unisabana.dyas.notas.CalculadoraNotasTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0 ...
[INFO] Tests run: 27, Failures: 0, Errors: 0, Skipped: 0
[INFO] --- jacoco:0.8.15:report (reporte) @ calculadora-notas ---
[INFO] --- jacoco:0.8.15:check (verificar-umbral) @ calculadora-notas ---
[WARNING] Rule violated for bundle calculadora-notas: lines covered ratio is 0.75, but expected minimum is 0.80
[INFO] BUILD FAILURE
[ERROR] Failed to execute goal org.jacoco:jacoco-maven-plugin:0.8.15:check (verificar-umbral) on project
        calculadora-notas: Coverage checks have not been met.
Error: Process completed with exit code 1.
```

**Análisis del log:**

- **Las 27 pruebas pasan** (`Failures: 0, Errors: 0`). Este es el rojo más engañoso: nada «se rompió», simplemente hay código que ninguna prueba ejecuta.
- Se alcanza la fase `verify`: el reporte de JaCoCo **sí se genera** (`jacoco:report`) y luego el plugin que falla es **`jacoco:check`**, no Surefire ni el compilador.
- El mensaje es explícito y trae los dos números: `lines covered ratio is 0.75, but expected minimum is 0.80`.

### Qué muestra el reporte HTML de JaCoCo

Descargué el artefacto de este run y abrí `site/jacoco/index.html`:

![Reporte JaCoCo del run en rojo](images/15-run4-jacoco-indice-rojo.png)

![Detalle de CalculadoraNotas con concepto(double) en 0 %](images/16-run4-jacoco-concepto-0.png)

- En el detalle de la clase, **`concepto(double)` aparece en rojo con 0 % de instrucciones y 0 % de ramas**: sus **8 líneas sin cubrir (8 de 8)**, que son las 8 líneas que faltan en el total (`Missed 8` de `32`), con 4 de 4 puntos de complejidad ciclomática sin recorrer y 1 método sin ejecutar.
- Los demás métodos siguen en 100 %: `notaNecesariaTercerCorte`, `calcularDefinitiva`, `validar`, `aprueba` y el inicializador estático.
- **Hallazgo:** en esta misma pantalla la cobertura de *instrucciones* es del **80 %** (31 de 161 sin cubrir) y la de *ramas* es del **57 %**, pero el pipeline falló. La regla de este taller mide **líneas** (75 %), no instrucciones. Si hubiera configurado otro contador, el mismo código habría pasado o fallado distinto. El «80 %» solo significa algo si se dice *de qué*.

## 🟢 GREEN: pruebas con aserciones en cada frontera (CI #5)

En el commit `7d72560` agregué `ConceptoTest` con 11 pruebas. No busqué «tocar» las líneas para subir el porcentaje: cada línea cubierta va acompañada de una **aserción sobre el valor devuelto**, y probé **a ambos lados de cada frontera** (4.5, 4.0 y 3.0), que es donde suelen estar los errores de `>=` contra `>`.

| Entrada | Resultado esperado | Qué protege |
|---|---|---|
| 5.0 y **4.5** | Excelente | 4.5 es la frontera inferior de «Excelente» |
| **4.4** y **4.0** | Sobresaliente | 4.4 está justo debajo; 4.0 es la frontera inferior |
| **3.9** y **3.0** | Aprobado | 3.0 es la frontera inferior de «Aprobado» |
| **2.9** y 0.0 | Reprobado | 2.9 está justo debajo de aprobar |
| −0.1 y 5.1 | `IllegalArgumentException` | Rechaza definitivas fuera de rango |
| `calcularDefinitiva(4.0, 3.5, 2.0)` = 3.1 | «Aprobado» y `aprueba(3.1)` verdadero | `concepto()` es coherente con la regla de aprobación existente |

![Resumen de CI #5 en verde](images/17-run5-resumen-verde.png)

**Cómo leo esta captura:** Status **Success**, **Cobertura de líneas: 100.0 % (32 de 32)**. Las mismas 32 líneas que en el rojo, pero ahora todas cubiertas.

![Log de CI #5: 38 pruebas](images/18-run5-log-38-pruebas.png)

```
[INFO] Running edu.unisabana.dyas.notas.ConceptoTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0 ... in edu.unisabana.dyas.notas.ConceptoTest
[INFO] Running edu.unisabana.dyas.notas.NotaNecesariaTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0 ...
[INFO] Running edu.unisabana.dyas.notas.CalculadoraNotasTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0 ...
[INFO] Tests run: 38, Failures: 0, Errors: 0, Skipped: 0
[INFO] --- jacoco:0.8.15:check (verificar-umbral) @ calculadora-notas ---
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

**Análisis del log:** 11 + 16 + 11 = **38 pruebas, 0 fallos**, y el `jacoco:check` que en CI #4 había dicho `Rule violated` ahora dice `All coverage checks have been met`.

![Reporte JaCoCo del run en verde](images/32-run5-jacoco-indice-verde.png)

![Detalle de CalculadoraNotas: 7 métodos en verde](images/19-run5-jacoco-clase-verde.png)

En el reporte: **0 de 161 instrucciones y 0 de 14 ramas sin cubrir**, 32 líneas, 7 métodos (los 7 en verde, incluido `concepto(double)`).

## Antes y después

| | CI #3 | CI #4 (rojo) | CI #5 (verde) |
|---|---|---|---|
| Código nuevo | `notaNecesariaTercerCorte` | `concepto()` sin pruebas | pruebas de `concepto()` |
| Pruebas ejecutadas | 27 | 27 | 38 |
| Líneas cubiertas | 24 de 24 | **24 de 32** | 32 de 32 |
| Cobertura de líneas | 100 % | **75 % (0.75 < 0.80)** | 100 % |
| `jacoco:check` | ✅ | ❌ `Rule violated` | ✅ |
| Resultado | 🟢 | 🔴 | 🟢 |

La conclusión práctica: el umbral convierte «olvidé probar esto» en un error que se ve en el mismo push, en lugar de descubrirlo semanas después. Y como la regla se cumple con **aserciones reales** y no solo con ejecutar líneas, el 100 % de CI #5 sí significa algo.
