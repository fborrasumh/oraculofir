# Contraste de hipótesis y elección de la prueba

**Bioestadística, Epidemiología y Salud pública** · 13 preguntas oficiales en 10 de 18 exámenes · previsión 2027: 0.9 preguntas · tendencia: sube

![Preguntas por año, 2009 a 2026](estadistica-04.svg)

Explica los errores de tipo I y II, el valor p y qué prueba conviene a cada diseño. El FIR pregunta definiciones casi literales y la prueba adecuada según normalidad, varianzas e independencia.

## Lo que pregunta el FIR

- El error de tipo I es rechazar la hipótesis nula cuando es verdadera; su probabilidad es α. <sub>(2×: 2016·210, 2023·185)</sub>
- El error de tipo II es aceptar (no rechazar) la hipótesis nula cuando es verdadera la alternativa. <sub>(1×: 2017·208)</sub>
  - _Nota: La opción 2 de esa pregunta, aceptar la nula siendo falsa, equivale a lo mismo._
- El valor p es la probabilidad de observar diferencias iguales o mayores que las halladas en la muestra si la hipótesis nula fuese cierta. <sub>(1×: 2013·208)</sub>
- Si el intervalo de confianza del 95 % de una diferencia de medias incluye el 0, como (−3,2; 1,4), la diferencia no es estadísticamente significativa. <sub>(1×: 2026·182)</sub>
- Para contrastar una media con varianza desconocida, muestra pequeña y población normal se usa la t de Student. <sub>(1×: 2010·232)</sub>
- Con dos medias independientes, normalidad (Kolmogorov-Smirnov p > 0,05) y varianzas desiguales (Levene p < 0,05), corresponde el test t de Welch. <sub>(1×: 2026·181)</sub>
- Para estudiar la asociación entre dos variables cualitativas, como vacunarse y tener gripe, se usa una tabla de contingencia con una prueba de independencia. <sub>(2×: 2011·233, 2014·207)</sub>
- La U de Mann-Whitney compara dos muestras independientes que no cumplen criterios de normalidad. <sub>(1×: 2023·187)</sub>
- El contraste de rangos con signo de Wilcoxon es no paramétrico y su hipótesis se refiere a la mediana. <sub>(1×: 2011·234)</sub>
- La prueba de Kruskal-Wallis es una prueba no paramétrica de comparación de variables cuantitativas. <sub>(1×: 2024·188)</sub>

## Desarrollo

### Lógica del contraste

- Hipótesis nula (H0): no hay diferencia o asociación. Alternativa (H1): sí la hay.
- Se rechaza H0 si p < α, que suele fijarse en 0,05 antes del estudio.
- No rechazar H0 no demuestra que sea cierta: puede faltar tamaño muestral.
- Trampa FIR: el valor p no es la probabilidad de que H0 sea cierta.

### Errores y potencia

- α: probabilidad de error de tipo I, un falso positivo.
- β: probabilidad de error de tipo II, un falso negativo.
- Potencia = 1 − β: probabilidad de detectar una diferencia que existe.
- La potencia crece con el tamaño muestral y con la magnitud del efecto, y baja si hay mucha variabilidad.

### Pruebas paramétricas

- Dos medias independientes: t de Student si las varianzas son iguales; t de Welch si no lo son.
- Dos medias apareadas: t para datos apareados.
- Tres o más medias independientes: ANOVA, seguida de comparaciones múltiples corregidas.
- Requisitos: normalidad, o muestras grandes, e independencia de las observaciones.

### Pruebas no paramétricas

- Dos grupos independientes: U de Mann-Whitney.
- Dos grupos apareados: Wilcoxon de rangos con signo.
- Tres o más grupos independientes: Kruskal-Wallis. Apareados: Friedman.
- Trabajan con rangos, por lo que resisten mejor los valores atípicos.

### Variables cualitativas

- Chi-cuadrado de independencia: compara frecuencias observadas y esperadas.
- Grados de libertad = (filas − 1) × (columnas − 1); en una tabla 2 × 2 hay 1.
- Test exacto de Fisher si las frecuencias esperadas son pequeñas.
- Datos apareados: McNemar.

### Pruebas previas

- Normalidad: Shapiro-Wilk o Kolmogorov-Smirnov; p > 0,05 no la rechaza.
- Homogeneidad de varianzas: Levene; p < 0,05 indica varianzas distintas.
- Intervalo de confianza: una diferencia es significativa si excluye el 0, y una razón (OR, RR) si excluye el 1.

## Tarjetas de repaso

<details><summary>¿Qué es un error de tipo I?</summary>Rechazar la hipótesis nula siendo cierta.</details>

<details><summary>¿Qué es un error de tipo II?</summary>No rechazar la hipótesis nula siendo cierta la alternativa.</details>

<details><summary>¿Qué prueba se usa con normalidad y varianzas distintas?</summary>La t de Welch.</details>

<details><summary>¿Qué prueba compara dos muestras independientes no normales?</summary>La U de Mann-Whitney.</details>

<details><summary>¿Qué prueba asocia dos variables cualitativas?</summary>Tabla de contingencia con prueba de independencia.</details>

<details><summary>¿Qué indica un IC 95 % de la diferencia de medias que contiene el 0?</summary>Que no hay diferencia significativa.</details>

<details><summary>¿Qué medida contrasta el test de Wilcoxon?</summary>La mediana.</details>


---
_Elaborado por Claude Opus 5.6. Hechos extraídos de las respuestas oficiales del FIR; cita = año·número de pregunta. Las novedades citan su guía._
