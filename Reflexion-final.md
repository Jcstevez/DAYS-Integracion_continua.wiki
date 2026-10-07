# Reflexión final

## ¿Qué diferencia hay entre un pipeline en rojo por compilación, por pruebas fallidas y por cobertura?

Son tres fallos en tres momentos distintos del mismo `mvn verify`, y cada uno dice algo diferente. Los provoqué los tres y los tengo en el historial (ver la [comparación lado a lado](Evidencias)).

- **Por compilación** (`test-compile`, CI #2): el código no se puede construir. Mi prueba llamaba a `notaNecesariaTercerCorte` antes de que existiera y el pipeline murió en 11 s con 10 anotaciones `cannot find symbol` y sin ejecutar ninguna prueba ni generar reporte. Dice: *el programa ni siquiera existe como tal.*
- **Por pruebas fallidas** (`test`, Surefire, CI #7): compila y las pruebas corren, pero una aserción no se cumple: `expected: <1.0> but was: <0.0>`, 1 fallo de 38. Hay reporte de pruebas y se sabe exactamente qué caso falló y con qué valores, pero JaCoCo ni siquiera corre. Dice: *el programa existe pero se comporta mal.* Es el rojo que mantiene bloqueado mi Pull Request.
- **Por cobertura** (`verify`, `jacoco:check`, CI #4): compila y **las 27 pruebas pasan**, pero el 25 % de las líneas ejecutables no las ejecuta ninguna prueba (24 de 32 = 0.75 < 0.80). Es el más engañoso porque nada «se rompió». Dice: *el código nuevo entró sin pruebas.*

La utilidad práctica es el diagnóstico: según el tipo de rojo ya sé en qué mirar (anotaciones, bloque `Failures:` del log o el reporte de JaCoCo) antes de abrir el código.

## ¿Qué garantiza y qué no garantiza un 80 % de cobertura?

**Garantiza** que la mayor parte del código se ejecuta en las pruebas y que no se puede agregar un método nuevo sin probarlo sin que el pipeline reaccione: lo comprobé en CI #4, donde `concepto()` sin pruebas bajó la cobertura a 75 % y el build falló.

**No garantiza** que lo ejecutado esté *verificado*: una prueba sin `assert` suma cobertura sin comprobar nada. Tampoco garantiza que se hayan probado las fronteras, y depende de **qué se mide**. En el reporte de CI #4 las *instrucciones* estaban en 80 % y las *ramas* en 57 %, pero el build falló porque la regla mide *líneas* (75 %). El mismo código, con otro contador, habría pasado.

Por eso las pruebas de `concepto()` no buscan «tocar líneas»: cada una verifica el valor devuelto y las fronteras se prueban a ambos lados (4.5 y 4.4, 4.0 y 3.9, 3.0 y 2.9). El porcentaje es un piso, no una prueba de calidad.

## ¿Por qué el umbral se define en el `pom.xml` y no en el YAML?

Porque el umbral es una regla del **proyecto**, no del servidor de CI:

- **Es el mismo en todos lados:** `mvn verify` da el mismo resultado en mi computador y en el runner. Si estuviera en el YAML, podría pasar en local y fallar en el servidor (o al revés).
- **Se versiona con el código que protege:** cambiar el 0.80 es un cambio revisable en el mismo commit que el código que lo motiva.
- **Sobrevive a un cambio de plataforma:** si mañana el proyecto migra de GitHub Actions a GitLab CI, solo se reescribe el ejecutor y la regla no se toca.
- **Es un solo valor con nombre:** `jacoco.cobertura.minima` en `<properties>`, fácil de encontrar y de ajustar.

El YAML decide *cuándo y dónde* se ejecuta el pipeline; el `pom.xml` decide *qué significa que el código esté bien*.

## ¿Qué tendríamos que agregarle a este pipeline para cumplir la entrega 3 del proyecto?

Hoy el pipeline cubre la base: build, pruebas unitarias, umbral de cobertura, reportes, caché, matriz de versiones y rama protegida. Para la entrega 3 faltaría:

1. **Pruebas de integración del Corte 2 dentro del pipeline** (por ejemplo con Testcontainers, que necesita Docker; el runner `ubuntu-latest` ya lo trae, a diferencia de mi máquina local donde no corría) y un reporte de cobertura combinado de unitarias + integración.
2. **Construcción de la imagen Docker** en el pipeline, con etiquetas por commit.
3. **Escaneos de seguridad (DevSecOps):** análisis estático del código, de dependencias vulnerables y de la imagen Docker, con la posibilidad de bloquear el pipeline según la severidad.
4. **Despliegue continuo (CD)** hacia el entorno definido, con las credenciales guardadas en *GitHub Secrets* y no en el código.
5. **Umbral de cobertura del dominio de al menos 70 %** (aquí ya uso 80 %) y un pipeline completo que tarde menos de 10 minutos, apoyándose en la caché de dependencias (el de este taller tarda unos 30 segundos).
6. **Protección de `main` más estricta:** además del Pull Request y los checks obligatorios, la **aprobación de otro integrante** del equipo. Aquí la dejé sin exigir porque trabajé solo.
7. **Más checks obligatorios** en el ruleset a medida que existan (integración, escaneo de seguridad), y revisar que cada uno se llame igual en el workflow y en el ruleset, o el check «no aparece» o queda esperando para siempre.

## Lo que aprendí

- **Un pipeline en rojo no es un problema, es información.** El mismo `mvn verify` me dijo en qué fase estaba mi error, y el log lo decía con nombre y línea.
- **El orden importa en TDD.** Ver el rojo primero (CI #2) y después el verde (CI #3) como commits separados hace visible el ciclo a todo el equipo, no solo a quien lo hizo; y un rojo por la razón correcta (falta el método) es muy distinto de un rojo por descuido.
- **Mirar qué mide cada número.** El 80 % de líneas, el 80 % de instrucciones y el 57 % de ramas del mismo reporte cuentan historias distintas.
- **Un ruleset solo protege lo que se le pide.** El check obligatorio funciona porque su nombre coincide exacto con el del job, y por eso la matriz de Java va en un job separado.

## Dificultades reales del taller

- **El primer intento de Pull Request iba al repositorio del profesor.** En un fork, el botón «Compare & pull request» propone por defecto el repositorio original (`CesarAVegaF312`): el comparador mostraba 7 commits y 6 archivos en vez de 1 commit y 1 archivo. Lo cancelé y abrí el PR dentro de mi propio fork con `compare/main...demo/pr-bloqueado`, que es donde vive el ruleset que quería demostrar.
- **Identidad de los commits.** Configuré el correo institucional (`juanesot@unisabana.edu.co`) en git antes de hacer el primer commit para que la autoría del historial coincida con `integrantes.txt`.
- **Configurar el ruleset después de los primeros runs.** El check `Build, pruebas y cobertura` solo se puede elegir como obligatorio cuando GitHub ya lo ha visto ejecutarse al menos una vez.
