<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Paso 3 · Implementación de las pruebas en JUnit (Problema 3: riego)</h1>

  |  
-- | --
Paso 3 (implementación en JUnit) | Pareja 2: Lucas y David
Diseño implementado | Paso 2 de la pareja 1 (Carlos y Ana), documento ISO2-2026-GrupoB2.03-Testing-P3
Código probado | Paso 1 de la pareja 3 (Alejandro y Roberto)
Rama | hotfix/paso3-pruebas-junit
Herramientas | JUnit 5.11.3 (@Nested, @ParameterizedTest con @CsvFileSource/@CsvSource), Maven Surefire 3.5.2, JaCoCo 0.8.12


<p>Los tres fallos estaban en el resultado esperado del diseño, no en el código. Las demás tablas (pairwise, decisiones y MC/DC) coinciden con lo que devuelve el código.</p>
<h2>Observaciones</h2>
<ul>
<li><strong>Pairwise incompleto entre temperatura y lluvia.</strong> En la tabla del apartado 7 la lluvia va alternando sí/no en el mismo orden que la temperatura, así que cada temperatura sale solo con un valor de lluvia (por ejemplo, -50 siempre con sí y -40,1 siempre con no). Faltan 18 de los 36 pares temperatura-lluvia. Los demás pares están todos. Hemos implementado la tabla tal cual está en el diseño.</li>
<li><strong>Hallazgo 1 del Paso 2 confirmado</strong> (U4-30): <code>leerHora("24:00")</code> devuelve 00:00 sin avisar.</li>
<li><strong>Hallazgo 2 del Paso 2 confirmado</strong> (FR-13): <code>estaEnFranjaInsolacion(null)</code> lanza <code>NullPointerException</code>.</li>
<li><strong>U5 no tenía casos en el Paso 2.</strong> Los de <code>AplicacionRiegoTest</code> los hemos añadido para recorrer el flujo de la consola y llegar a la cobertura pedida.</li>
<li><strong>Comprobación de que las pruebas detectan errores.</strong> Cambiamos a propósito <code>humedad &lt; 40</code> por <code>humedad &lt;= 40</code> en «No Regar» y la franja para que empiece después de las 12:00. Fallaron 17 casos (MCDC-15, FR-4 y varios del pairwise), y al deshacer el cambio vuelven a pasar todos.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
