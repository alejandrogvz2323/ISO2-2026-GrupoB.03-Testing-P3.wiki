# Paso 3 · Implementación de las pruebas en JUnit (Problema 3: riego)
 
| | |
|---|---|
| Paso 3 (implementación en JUnit) | **Pareja 2: Lucas y David** |
| Diseño implementado | Paso 2 de la **pareja 1 (Carlos y Ana)**, documento `ISO2-2026-GrupoB2.03-Testing-P3` |
| Código probado | Paso 1 de la **pareja 3 (Alejandro y Roberto)** |
| Rama | `hotfix/paso3-pruebas-junit` |
| Herramientas | JUnit 5.11.3 (`@Nested`, `@ParameterizedTest` con `@CsvFileSource`/`@CsvSource`), Maven Surefire 3.5.2, JaCoCo 0.8.12 |
 
## Cómo se ejecutan
 
```bash
mvn clean test
```
 
- Resultados de Surefire: `target/surefire-reports/`
- Informe de JaCoCo: `target/site/jacoco/index.html`
 
## Organización de las pruebas
 
Cada técnica del Paso 2 está en una clase `@Nested` y cada caso lleva el identificador del documento de diseño en el nombre que muestra JUnit. Los casos de las tablas grandes están en CSV, en `src/test/resources/riego/`, con los mismos datos que el Paso 2.
 
| Clase de prueba | Unidad | Técnica (apartado del Paso 2) | Casos |
|---|---|---|---|
| `RecomendadorRiegoTest` · Each use | U2 | Each use (6): EU-1 a EU-27 | 27 |
| `RecomendadorRiegoTest` · Pairwise | U2 | Pairwise (7): PW-1 a PW-469 | 469 |
| `RecomendadorRiegoTest` · Cobertura de decisiones | U2 | Decisiones (8): DC-1 a DC-12 | 12 |
| `RecomendadorRiegoTest` · Cobertura MC/DC | U2 | MC/DC (9): MCDC-0 a MCDC-24 | 25 |
| `RecomendadorRiegoTest` · Franja de insolación | U3 | Valores de la hora (4), límites exactos opcionales y hallazgo 2 | 13 |
| `LecturaSensoresTest` | U1 | Valores límite válidos e inválidos (4), condiciones SH, ST y SR | 18 |
| `LectorDatosTest` | U4 | Valores de la tabla de U4 (4) y fin de la entrada | 34 |
| `AplicacionRiegoTest` | U5 | Integración con una consola simulada: consulta correcta, reintentos y fin de la entrada | 9 |
| `ConsolaEstandarTest` | — | Lectura y escritura con flujos en memoria | 3 |
| `MainTest` | — | Arranque del programa | 1 |
| **Total** | | | **611** |
 
Si se espera una excepción se usa `assertThrowsExactly`, para que el test falle si sale la clase padre `LecturaInvalidaException` en vez de la concreta (o al revés).
 
## Resultados (Surefire)
 
`mvn clean test` (07/12/2026):
 
```
Tests run: 611, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```
 
| Clase de prueba | Tests |
|---|---|
| `RecomendadorRiegoTest` (EachUse 27, Pairwise 469, CoberturaDecisiones 12, CoberturaMcdc 25, FranjaInsolacion 13) | 546 |
| `LecturaSensoresTest` (ValoresValidos 5, ValoresInvalidos 13) | 18 |
| `LectorDatosTest` (LeerDecimal 9, LeerSiNo 10, LeerHora 11, FinDeEntrada 4) | 34 |
| `AplicacionRiegoTest` (AtenderConsulta 4, Ejecutar 5) | 9 |
| `ConsolaEstandarTest` | 3 |
| `MainTest` | 1 |
 
## Cobertura (JaCoCo)
 
| Paquete | Instrucciones | Ramas | Líneas | Métodos | Clases |
|---|---|---|---|---|---|
| `es.uclm.iso2.riego.dominio` | 98 % | 98 % | 66 de 67 | 21 de 22 | 7 de 7 |
| `es.uclm.iso2.riego.ui` | 100 % | 100 % | 75 de 75 | 17 de 17 | 5 de 5 |
| `es.uclm.iso2.riego` | 100 % | n/a | 2 de 2 | 1 de 1 | 1 de 1 |
| **Total** | **99 % (547 de 550)** | **98 % (58 de 59)** | **143 de 144** | **39 de 40** | **13 de 13** |
 
Se supera de sobra el 80 % pedido. Solo quedan dos cosas sin cubrir, las dos del paquete `dominio`:
 
- **1 rama de 59:** la condición `!lluvia` de la regla de «Riego Intenso» (D4) nunca vale F. Para llegar a esa regla con lluvia haría falta humedad < 20, pero entonces la regla anterior ya devuelve «No Regar». Es el caso que el Paso 2 ya señala como imposible en MC/DC (apartado 9.8): ningún caso de prueba puede cubrirla.
- **1 método (3 instrucciones):** `Recomendacion.toString()`. El programa muestra la recomendación con `getDescripcion()`, así que no se llama, y el Paso 2 no diseña casos para el enumerado.
 
## Fallos encontrados al implementar el diseño
 
| Id | Dónde | Descripción | Qué hemos hecho |
|---|---|---|---|
| PF-1 | Each use, TC 6 | Humedad 9,9, 5,1 ºC, sin lluvia, 12:01. El Paso 2 espera **Sin Acción**, pero la hora está en la franja y la humedad es menor que 10, así que el código devuelve **Riego Crítico**, como dice la regla. | Corregido el resultado esperado en `each-use.csv` |
| PF-2 | Each use, TC 17 | Humedad 50 y temperatura 70 ºC. El Paso 2 espera **Sin Acción**, pero 70 está fuera de [-40, 60] y el constructor lanza **TemperaturaInvalidaException** (en el pairwise, el TC 305 con los mismos valores sí lo tiene bien). | Corregido el resultado esperado en `each-use.csv` |
| PF-3 | Each use, TC 22 | Humedad 99,9 y -10 ºC. El Paso 2 espera **Sin Acción**, pero humedad > 60 y temperatura < 5 dan **Drenaje de Emergencia**. | Corregido el resultado esperado en `each-use.csv` |
 
Los tres fallos estaban en el resultado esperado del diseño, no en el código. Las demás tablas (pairwise, decisiones y MC/DC) coinciden con lo que devuelve el código.
 
## Observaciones
 
- **Pairwise incompleto entre temperatura y lluvia.** En la tabla del apartado 7 la lluvia va alternando sí/no en el mismo orden que la temperatura, así que cada temperatura sale solo con un valor de lluvia (por ejemplo, -50 siempre con sí y -40,1 siempre con no). Faltan 18 de los 36 pares temperatura-lluvia. Los demás pares están todos. Hemos implementado la tabla tal cual está en el diseño.
- **Hallazgo 1 del Paso 2 confirmado** (U4-30): `leerHora("24:00")` devuelve 00:00 sin avisar.
- **Hallazgo 2 del Paso 2 confirmado** (FR-13): `estaEnFranjaInsolacion(null)` lanza `NullPointerException`.
- **U5 no tenía casos en el Paso 2.** Los de `AplicacionRiegoTest` los hemos añadido para recorrer el flujo de la consola y llegar a la cobertura pedida.
- **Comprobación de que las pruebas detectan errores.** Cambiamos a propósito `humedad < 40` por `humedad <= 40` en «No Regar» y la franja para que empiece después de las 12:00. Fallaron 17 casos (MCDC-15, FR-4 y varios del pairwise), y al deshacer el cambio vuelven a pasar todos.