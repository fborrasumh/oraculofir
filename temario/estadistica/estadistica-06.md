# Validez de las pruebas diagnósticas

**Bioestadística, Epidemiología y Salud pública** · 11 preguntas oficiales en 10 de 18 exámenes · previsión 2027: 1.0 preguntas · tendencia: sube

![Preguntas por año, 2009 a 2026](estadistica-06.svg)

Define sensibilidad, especificidad, valores predictivos y curva ROC. Se repite que los valores predictivos dependen de la prevalencia y que la sensibilidad y la especificidad no.

## Lo que pregunta el FIR

- La sensibilidad es la probabilidad de que la prueba sea positiva si el sujeto tiene la enfermedad: enfermos con resultado positivo entre el total de enfermos. <sub>(2×: 2014·149, 2020·161)</sub>
- La especificidad es la probabilidad de que la prueba sea negativa si el sujeto no tiene la enfermedad. <sub>(1×: 2018·207)</sub>
- Si una prueba no da ningún falso positivo, su especificidad es del 100 %. <sub>(1×: 2017·205)</sub>
- Una prueba con sensibilidad del 100 % no tiene falsos negativos, así que su valor predictivo negativo es del 100 %. <sub>(1×: 2023·186)</sub>
- Una prueba con sensibilidad del 100 % y especificidad del 50 % produce muchos falsos positivos. <sub>(1×: 2026·183)</sub>
- El valor predictivo positivo depende de la sensibilidad, de la especificidad y de la prevalencia de la enfermedad. <sub>(2×: 2019·208, 2021·159)</sub>
- Al aumentar la prevalencia, el valor predictivo positivo aumenta. <sub>(1×: 2025·186)</sub>
- Al aumentar la prevalencia, el valor predictivo negativo disminuye. <sub>(1×: 2024·208)</sub>
- Un área bajo la curva ROC de 0,50 significa que la prueba no tiene capacidad de discriminación. <sub>(1×: 2024·187)</sub>

## Desarrollo

### Tabla 2 × 2

- VP: enfermo con prueba positiva. FN: enfermo con prueba negativa.
- FP: sano con prueba positiva. VN: sano con prueba negativa.
- Sensibilidad = VP/(VP + FN). Especificidad = VN/(VN + FP).
- VPP = VP/(VP + FP). VPN = VN/(VN + FN).
- Trampa FIR: la sensibilidad divide entre los enfermos; el VPP, entre los positivos.

### Ejemplo numérico

- 1.000 personas, prevalencia del 10 %, sensibilidad del 90 % y especificidad del 90 %.
- VP = 90, FN = 10, FP = 90, VN = 810.
- VPP = 90/180 = 50 %. VPN = 810/820 = 98,8 %.
- Con una prevalencia del 50 % el VPP subiría al 90 %, sin cambiar la prueba.

### Cuándo interesa cada una

- Alta sensibilidad: cribado y enfermedades graves que no se deben pasar por alto; un negativo ayuda a descartar.
- Alta especificidad: confirmación; un positivo ayuda a afirmar el diagnóstico.
- En serie (se exigen todas positivas) sube la especificidad; en paralelo (basta una) sube la sensibilidad.

### Curva ROC

- Representa la sensibilidad frente a 1 − especificidad para todos los puntos de corte.
- El área va de 0,5, sin discriminación, a 1, discriminación perfecta.
- Si los enfermos tienen valores altos, bajar el punto de corte aumenta la sensibilidad y reduce la especificidad.
- El índice de Youden (sensibilidad + especificidad − 1) ayuda a elegir el punto de corte.

### Cocientes de probabilidad

- Positivo = sensibilidad/(1 − especificidad). Negativo = (1 − sensibilidad)/especificidad.
- No dependen directamente de la prevalencia.
- Odds posprueba = odds preprueba × cociente de probabilidad.

## Tarjetas de repaso

<details><summary>¿Qué mide la sensibilidad?</summary>La probabilidad de positivo en los enfermos.</details>

<details><summary>¿Qué mide la especificidad?</summary>La probabilidad de negativo en los no enfermos.</details>

<details><summary>¿Qué pasa con el VPP si sube la prevalencia?</summary>Aumenta.</details>

<details><summary>¿Qué pasa con el VPN si sube la prevalencia?</summary>Disminuye.</details>

<details><summary>¿Qué implica no tener falsos positivos?</summary>Especificidad del 100 %.</details>

<details><summary>¿Qué indica un área ROC de 0,50?</summary>Que la prueba no discrimina.</details>

<details><summary>¿Qué VPN tiene una prueba con sensibilidad del 100 %?</summary>Del 100 %.</details>


---
_Elaborado por Claude Opus 5.6. Hechos extraídos de las respuestas oficiales del FIR; cita = año·número de pregunta. Las novedades citan su guía._
