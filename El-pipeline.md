# El pipeline

El workflow está en [`.github/workflows/ci.yml`](https://github.com/Jcstevez/DAYS-Integracion_continua/blob/main/.github/workflows/ci.yml). En una frase: **cada vez que alguien sube código, GitHub levanta una máquina limpia, compila, corre todas las pruebas y verifica la cobertura; si algo falla, el pipeline queda en rojo.**

## Cuándo se ejecuta

```yaml
on:
  push:                      # cada push, a cualquier rama
  pull_request:
    branches: [main]         # cada Pull Request hacia main
  workflow_dispatch:         # y manualmente desde la pestaña Actions
```

- `push` a cualquier rama: así la rama `demo/pr-bloqueado` también se valida antes de abrir el Pull Request.
- `pull_request` hacia `main`: es el que alimenta el check obligatorio del ruleset (ver [Rama protegida](Rama-protegida)).
- `workflow_dispatch`: permite relanzar el pipeline sin hacer un commit.

También declaré `permissions: contents: read`: el pipeline solo necesita leer el código, así que no le doy permisos de escritura (principio de mínimo privilegio).

## Qué hace, paso a paso

El job principal se llama **`Build, pruebas y cobertura`** (ese nombre exacto es el que exige el ruleset):

| # | Paso | Qué hace |
|---|---|---|
| 1 | Descargar el código | `actions/checkout@v7` |
| 2 | Instalar Java 17 (con caché de dependencias Maven) | `actions/setup-java@v6`, distribución Temurin, `cache: maven`: las dependencias no se descargan en cada ejecución |
| 3 | Compilar, probar y verificar cobertura | `mvn -B verify`: es el paso que puede fallar |
| 4 | Resumen de cobertura | Lee `jacoco.csv` y escribe el porcentaje en el resumen de la ejecución (`if: always()`) |
| 5 | Publicar reportes de pruebas y cobertura | Sube `surefire-reports/` y `site/jacoco/` como artefacto `reportes` (`if: always()`) |

`if: always()` en los pasos 4 y 5 es deliberado: **los reportes se publican aunque las pruebas fallen**, porque justamente cuando algo se rompe es cuando más se necesitan.

### Qué hace `mvn -B verify`

`verify` recorre el ciclo de vida de Maven y cada fase aparece en el log, en este orden:

| Fase | Plugin (como sale en el log) | Qué comprueba |
|---|---|---|
| `test-compile` | `compiler:3.15.0:testCompile` | Que el código y las pruebas compilen |
| `test` | `surefire:3.5.6:test` | Que todas las pruebas JUnit pasen |
| `package` | `jar:3.5.1:jar` | Que se pueda empaquetar |
| `verify` | `jacoco:0.8.15:report` | Genera el reporte HTML de cobertura |
| `verify` | `jacoco:0.8.15:check (verificar-umbral)` | **Falla el build si la cobertura de líneas es menor que 0.80** |

Saber en qué fase murió el build es lo que permite distinguir los tres tipos de rojo (ver [Evidencias](Evidencias)).

### El umbral vive en el `pom.xml`

```xml
<jacoco.cobertura.minima>0.80</jacoco.cobertura.minima>
...
<rule>
  <element>BUNDLE</element>
  <limits>
    <limit>
      <counter>LINE</counter>
      <value>COVEREDRATIO</value>
      <minimum>${jacoco.cobertura.minima}</minimum>
    </limit>
  </limits>
</rule>
```

La regla mide **líneas** (`LINE`) del proyecto completo (`BUNDLE`) y exige una proporción cubierta mínima de 0.80. Por qué está en el `pom.xml` y no en el YAML se explica en la [Reflexión final](Reflexion-final).

## Reto opcional: matriz de versiones de Java

Agregué un segundo job, `Pruebas con Java ${{ matrix.java }}`, que corre el mismo `mvn -B verify` con Java **17 y 21** en paralelo (`fail-fast: false`, para que si una versión falla la otra igual termine y yo vea el resultado de las dos).

Lo puse en un **job aparte** y no como matriz del job principal a propósito: si convertía el job principal en matriz, su nombre cambiaría a `Build, pruebas y cobertura (17)` y el check obligatorio del ruleset dejaría de coincidir.

![Ejecución #6 con el job principal y la matriz Java 17 y 21 en verde](images/23-run6-matriz-java-17-21.png)

*CI #6 (commit `aa29466`): a la izquierda aparecen los tres jobs: `Build, pruebas y cobertura`, `Pruebas con Java 17` y `Pruebas con Java 21`, todos en verde.*

## Badge del README

El README muestra el estado del pipeline en `main` con un badge que se actualiza solo:

![README con el badge CI passing](images/22-readme-badge-passing.png)

## Primera ejecución: el pipeline en verde (CI #1)

Antes de tocar código, comprobé que el pipeline funcionaba: copié el repositorio a mi cuenta (fork), habilité Actions y subí `integrantes.txt` (commit `1a34115`).

![Fork del repositorio en la cuenta Jcstevez](images/01-fork-repositorio.png)

*Fork `Jcstevez/DAYS-Integracion_continua`, creado a partir de `CesarAVegaF312/DAYS-Integracion_continua`.*

![Actions habilitado en el fork](images/02-actions-habilitado.png)

*En un fork los workflows vienen deshabilitados; hay que habilitarlos para que corran.*

![Lista de ejecuciones con el primer run en verde](images/03-run1-lista.png)

*El primer push disparó **CI #1** y terminó en verde en 31 s.*

![Resumen de CI #1](images/04-run1-resumen-verde.png)

**Cómo leo esta captura:**

- `Triggered via push`, commit `1a34115` en `main`, **Status: Success**, duración total 31 s (el job tardó 27 s).
- El resumen que genera mi paso "Resumen de cobertura" dice **Cobertura de líneas: 100.0 % (16 de 16)**: la plantilla ya traía el código base completamente probado.
- `Artifacts: 1`: es el artefacto `reportes` con los reportes de Surefire y JaCoCo.
- En *Annotations* aparece un **aviso (notice), no un error**: `ubuntu-latest` migrará a Ubuntu 26 a partir del 19 de octubre de 2026. No afecta al pipeline hoy; si en el futuro quisiera evitar cambios inesperados, podría fijar `ubuntu-24.04` en `runs-on`.

### Descargar y leer el reporte de JaCoCo

Del artefacto `reportes` descargué el zip, lo descomprimí y abrí `site/jacoco/index.html`:

![Reporte JaCoCo del primer run](images/05-run1-jacoco-indice.png)

![Reporte JaCoCo de la clase CalculadoraNotas en el primer run](images/06-run1-jacoco-clase.png)

- Paquete `edu.unisabana.dyas.notas`: **0 de 92 instrucciones sin cubrir (100 %)** y **0 de 6 ramas sin cubrir (100 %)**.
- 16 líneas, 5 métodos y 1 clase, todos cubiertos.
- En el detalle de la clase se ven los 5 métodos de la plantilla (`static {…}`, `calcularDefinitiva`, `validar`, `aprueba` y el constructor) con barras verdes.

Con esto quedó la línea base: **pipeline en verde, 100 % de cobertura y ninguna prueba mía todavía.** A partir de aquí empieza el ciclo TDD: [TDD Red → Green](TDD-Red-Green).
