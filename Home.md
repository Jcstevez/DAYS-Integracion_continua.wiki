# Taller de Integración Continua con GitHub Actions

[![CI](https://github.com/Jcstevez/DAYS-Integracion_continua/actions/workflows/ci.yml/badge.svg)](https://github.com/Jcstevez/DAYS-Integracion_continua/actions/workflows/ci.yml)

| | |
|---|---|
| **Estudiante** | Juan Camilo Estevez Otalora (trabajo individual) |
| **Correo institucional** | juanesot@unisabana.edu.co |
| **GitHub** | [@Jcstevez](https://github.com/Jcstevez) |
| **Curso** | Diseño y Arquitectura de Software, Universidad de La Sabana |
| **Profesor** | César Augusto Vega Fernández |
| **Repositorio entregado** | <https://github.com/Jcstevez/DAYS-Integracion_continua> (fork propio) |
| **Pull Request de la demo** | <https://github.com/Jcstevez/DAYS-Integracion_continua/pull/1> (abierto, sin merge a propósito) |

## Qué construí

Un pipeline de Integración Continua con GitHub Actions para un proyecto Java 17 + Maven que, en cada commit, **compila, ejecuta las pruebas JUnit, mide la cobertura con JaCoCo y falla si la cobertura de líneas baja del 80 %**. Sobre ese pipeline trabajé con TDD real (cada fase Red y Green en su propio commit), forcé a propósito los tres tipos de fallo que puede tener un pipeline (compilación, pruebas y cobertura) y protegí `main` con un ruleset para que ningún cambio en rojo pueda entrar.

## Las 7 ejecuciones del pipeline

| CI | Commit | Qué hice | Resultado | Cobertura de líneas |
|---|---|---|---|---|
| #1 | `1a34115` | Primer pipeline con `integrantes.txt` | 🟢 verde | 100 % (16 de 16) |
| #2 | `e539684` | **RED:** solo la prueba de `notaNecesariaTercerCorte` | 🔴 `cannot find symbol` (compilación) | no se generó |
| #3 | `d5f0a54` | **GREEN:** implemento `notaNecesariaTercerCorte` | 🟢 27 pruebas | 100 % (24 de 24) |
| #4 | `2c2a83d` | **RED por cobertura:** agrego `concepto()` sin pruebas | 🔴 `Rule violated … 0.75 … 0.80` | 75 % (24 de 32) |
| #5 | `7d72560` | **GREEN:** `ConceptoTest` con aserciones en cada frontera | 🟢 38 pruebas | 100 % (32 de 32) |
| #6 | `aa29466` | Retos opcionales: matriz Java 17/21 y badge | 🟢 3 jobs verdes | 100 % |
| #7 | `8c3f552` | Rama `demo/pr-bloqueado`: rompo una prueba a propósito | 🔴 `expected: <1.0> but was: <0.0>` | no se generó |

## Contenido de la Wiki

1. [El pipeline](El-pipeline): cómo está armado el workflow, qué hace cada paso y el primer run en verde.
2. [TDD Red → Green](TDD-Red-Green): el rojo por compilación y el verde que lo resuelve, con el análisis de cada log.
3. [Cobertura](Cobertura): el umbral del 80 %, el rojo por cobertura y cómo se resolvió.
4. [Rama protegida](Rama-protegida): el ruleset de `main`, el rojo por pruebas fallidas y el Pull Request bloqueado.
5. [Evidencias](Evidencias): tabla completa de ejecuciones y comparación de los tres tipos de rojo.
6. [Reflexión final](Reflexion-final): las cuatro preguntas del taller y lo que aprendí.

## Qué es mío y qué venía en la plantilla

Para que se pueda evaluar solo lo que agregué:

| Venía en la plantilla | Lo agregué yo |
|---|---|
| `CalculadoraNotas` con `calcularDefinitiva`, `aprueba` y `validar` | `notaNecesariaTercerCorte` (implementación escrita después de su prueba) |
| `CalculadoraNotasTest` (11 pruebas) | `NotaNecesariaTest` (16 pruebas: 5 del enunciado y 11 casos propios) |
| `ci.yml` con el job `Build, pruebas y cobertura` | Job `Pruebas con Java 17/21` (matriz) y el badge del README |
| `pom.xml` con JaCoCo y el umbral | Método `concepto()` y `ConceptoTest` (11 pruebas con aserciones en las fronteras 4.5, 4.0 y 3.0) |
| Estructura del repositorio | `integrantes.txt`, ruleset `proteger-main`, Pull Request de la demo y esta Wiki |

> Las capturas son de mi repositorio, tomadas el 7 de octubre de 2026. Cada captura está acompañada del análisis del log que muestra.
