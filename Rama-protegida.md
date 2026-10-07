# Rama protegida (`main`)

El objetivo es que **un cambio que rompe el build no pueda llegar a `main`**, ni por descuido ni por prisa. Lo logré con un *ruleset* de GitHub (la herramienta actual para proteger ramas, en **Settings → Rules → Rulesets**) que obliga a pasar por un Pull Request y a que el pipeline esté en verde.

## El ruleset `proteger-main`

![Lista de rulesets con proteger-main activo](images/24-ruleset-lista.png)

*En Settings → Rules → Rulesets aparece `proteger-main`: «4 branch rules · targeting 1 branch».*

![Configuración del ruleset: nombre, estado, bypass y rama objetivo](images/25-ruleset-configuracion.png)

| Opción | Valor | Por qué |
|---|---|---|
| Nombre | `proteger-main` | |
| Enforcement status | **Active** | Con `Disabled` o `Evaluate` la regla no bloquearía nada |
| Bypass list | **Vacía** | Nadie puede saltarse la regla, ni siquiera yo como dueño del repositorio |
| Target branches | **Default** (`main`) | «Applies to 1 target: main» |

![Reglas activadas en el ruleset](images/26-ruleset-reglas.png)

| Regla | Estado | Qué impide |
|---|---|---|
| **Require a pull request before merging** | ✅ | Hacer push directo a `main`: todo cambio entra por una rama y un Pull Request |
| **Require status checks to pass** | ✅ | Hacer merge mientras el check obligatorio no esté en verde |
| **Restrict deletions** | ✅ | Borrar `main` |
| **Block force pushes** | ✅ | Reescribir el historial de `main` |

![Check obligatorio: Build, pruebas y cobertura](images/27-ruleset-check-requerido.png)

El check que debe pasar es **`Build, pruebas y cobertura`** (origen: *GitHub Actions*). Solo aparece en la lista de checks disponibles porque el pipeline ya se había ejecutado antes en el repositorio; por eso configuré el ruleset **después** de los primeros runs.

Dejé deliberadamente sin marcar *«Require branches to be up to date»* y no exigí aprobaciones de revisores: trabajo solo, y exigirle una aprobación a un único colaborador me dejaría yo mismo bloqueado. En el equipo del proyecto sí agregaría la aprobación de otro integrante (ver [Reflexión final](Reflexion-final)).

> El job `Pruebas con Java 17/21` (la matriz) **no** está marcado como obligatorio a propósito: solo el job principal lo es, y por eso no cambié su nombre al agregar la matriz.

## La prueba: un cambio que rompe una prueba

Creé la rama `demo/pr-bloqueado` y en un solo commit (`8c3f552`: 1 línea agregada y 1 eliminada) cambié a propósito el resultado esperado de un caso de `NotaNecesariaTest`:

```diff
-            "5.0, 5.0, 0.0",
+            "5.0, 5.0, 1.0",
```

Con 5.0 y 5.0 el estudiante ya aprobó, así que la nota necesaria es `0.0`. Al esperar `1.0` la prueba es **incorrecta a propósito** y debe fallar.

### 🔴 Tercer tipo de rojo: pruebas fallidas (CI #7)

El push a la rama disparó el pipeline (evento `push`, rama `demo/pr-bloqueado`):

![Resumen de CI #7: fallo con matriz también en rojo](images/28-run7-resumen-rojo-pruebas.png)

**Cómo leo esta captura:**

- **Status: Failure**, 33 s, commit `8c3f552` en `demo/pr-bloqueado`.
- Fallan los tres jobs: `Build, pruebas y cobertura`, `Pruebas con Java 17` y `Pruebas con Java 21`: la prueba rota falla igual en las dos versiones de Java, así que el problema es la prueba y no el entorno.
- El resumen vuelve a decir **«No se generó reporte de cobertura»**: igual que en el rojo por compilación, pero por otro motivo (ver análisis del log).
- `Artifacts: 1`: aquí sí hay artefacto, porque Surefire alcanzó a generar `surefire-reports/` y el paso de publicación corre con `if: always()`.

![Log de CI #7: expected 1.0 but was 0.0](images/29-run7-log-expected-1.0-was-0.0.png)

*(Extracto del log del paso «Compilar, probar y verificar cobertura».)*

```
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0 ... in edu.unisabana.dyas.notas.ConceptoTest
[ERROR] Tests run: 16, Failures: 1, Errors: 0, Skipped: 0 <<< FAILURE! -- in edu.unisabana.dyas.notas.NotaNecesariaTest
[ERROR] edu.unisabana.dyas.notas.NotaNecesariaTest.calculaLaNotaNecesariaEnElTercerCorte(double, double, double)[4] -- Time elapsed: 0.010 s <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <1.0> but was: <0.0>
        at edu.unisabana.dyas.notas.NotaNecesariaTest.calculaLaNotaNecesariaEnElTercerCorte(NotaNecesariaTest.java:22)
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0 ... in edu.unisabana.dyas.notas.CalculadoraNotasTest
[ERROR]   NotaNecesariaTest.calculaLaNotaNecesariaEnElTercerCorte:22 expected: <1.0> but was: <0.0>
[ERROR] Tests run: 38, Failures: 1, Errors: 0, Skipped: 0
[ERROR] BUILD FAILURE
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.5.6:test (default-test)
        on project calculadora-notas: There are test failures.
Error: Process completed with exit code 1.
```

**Análisis del log:**

- **Compila:** llega hasta ejecutar pruebas, a diferencia del rojo de compilación (CI #2).
- **Dice exactamente cuál falló:** `calculaLaNotaNecesariaEnElTercerCorte(...)[4]` es la **cuarta invocación** de la prueba parametrizada (`5.0, 5.0, …`), en `NotaNecesariaTest.java` línea 22.
- **`expected: <1.0> but was: <0.0>`:** *expected* es lo que dice mi prueba (el valor que cambié) y *was* es lo que devolvió el código (`0.0`, que es lo correcto). El código está bien y la prueba es la equivocada, justo como lo diseñé.
- **38 pruebas ejecutadas, 1 fallo:** las otras 37 pasan, incluidas las 11 de `ConceptoTest` y las 11 de `CalculadoraNotasTest`.
- **Quien falla es Surefire (`maven-surefire-plugin:3.5.6:test`)**, en la fase `test`. Como esa fase viene *antes* de `verify`, el reporte de JaCoCo (`jacoco:report`) y el umbral (`jacoco:check`) **nunca se ejecutan**. Por eso el resumen dice «No se generó reporte de cobertura».

### El Pull Request bloqueado (PR #1)

Abrí el Pull Request [#1](https://github.com/Jcstevez/DAYS-Integracion_continua/pull/1) de `demo/pr-bloqueado` hacia `main`, dentro de mi propio fork.

![Pull Request con todos los checks fallidos](images/30-pr1-checks-fallidos.png)

**Cómo leo esta captura:**

- Arriba: **«Checks failing»** y «Open»: el PR está abierto, esperando.
- En el bloque de checks: **«All checks have failed · 6 failing checks»**. Son seis porque el workflow corre con dos eventos (`push` de la rama y `pull_request` hacia `main`) y cada uno ejecuta los tres jobs.
- Los dos `Build, pruebas y cobertura` (el de `push` y el de `pull_request`) llevan la etiqueta **Required**: son los que el ruleset exige.

![Botón de merge deshabilitado](images/31-pr1-merge-bloqueado.png)

**Cómo leo esta captura:** debajo de los checks, el botón **Merge pull request está gris y deshabilitado**. GitHub no deja integrar el cambio mientras el check obligatorio esté en rojo. Es lo que prometía el ruleset: aunque yo mismo, dueño del repositorio, quisiera hacer merge, no puedo.

**Dejé el Pull Request abierto y sin merge**, como evidencia. Para desbloquearlo bastaría con corregir la prueba (volver a `0.0`): el pipeline pasaría a verde y el botón se habilitaría.

## Lo que garantiza y lo que no

- ✅ Ningún cambio con pruebas rotas, sin compilar o con cobertura menor a 80 % puede entrar a `main` por Pull Request.
- ✅ Por el ruleset, tampoco se puede hacer push directo a `main`, borrarla ni reescribir su historial.
- ⚠️ No revisa la *calidad* de las pruebas, y el check solo protege lo que el pipeline mide. Esa es la razón por la que en un equipo se suma la revisión de otra persona.
