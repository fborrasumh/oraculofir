# Correlación, regresión, concordancia y supervivencia

**Bioestadística, Epidemiología y Salud pública** · 12 preguntas oficiales en 10 de 18 exámenes · previsión 2027: 1.0 preguntas · tendencia: sube

![Preguntas por año, 2009 a 2026](estadistica-05.svg)

Abarca el coeficiente de Pearson y sus límites, los modelos de regresión, la concordancia entre métodos y el análisis de supervivencia. La trampa habitual es confundir correlación con concordancia.

## Lo que pregunta el FIR

- El coeficiente de Pearson resume la relación lineal entre dos variables cuantitativas, como índice de masa corporal y presión arterial sistólica en una nube de puntos ascendente. <sub>(1×: 2026·184)</sub>
- Un coeficiente de Pearson de 0,95 indica una fuerte asociación lineal creciente. <sub>(1×: 2012·55)</sub>
- Si los puntos se alinean en una recta decreciente, r = −1. <sub>(1×: 2016·209)</sub>
- El cuadrado del coeficiente de Pearson es el coeficiente de determinación. <sub>(1×: 2014·208)</sub>
- El coeficiente de Spearman se calcula con las ordenaciones de los valores, por lo que apenas le afectan los valores extremos. <sub>(1×: 2021·177)</sub>
  - _Nota: La clave da por válido que comprueba relaciones lineales; en rigor mide relaciones monótonas, sean o no lineales._
- El coeficiente de Pearson no es adecuado para valorar la concordancia entre dos métodos cuantitativos; sí lo son Bland-Altman, el coeficiente de correlación intraclase y el de Lin. <sub>(1×: 2024·184)</sub>
- El coeficiente kappa evalúa la reproducibilidad de variables categóricas. <sub>(1×: 2025·185)</sub>
- En la regresión logística simple, la variable dependiente es siempre binaria. <sub>(1×: 2023·188)</sub>
- La función de riesgo de un análisis de supervivencia es una tasa de incidencia. <sub>(1×: 2024·186)</sub>
- La regresión de Cox, o de riesgos proporcionales, es un modelo semiparamétrico que no supone una distribución de los tiempos; sus coeficientes son logaritmos de razones de riesgo. <sub>(1×: 2025·210)</sub>
  - _Nota: Clave discutible: señala como incorrecto que asuma observaciones independientes, pero el modelo de Cox estándar sí lo asume._

## Desarrollo

### Coeficiente de Pearson

- Va de −1 a 1. El signo da el sentido y el valor absoluto, la fuerza.
- r = 0 indica ausencia de relación lineal, no ausencia de relación.
- El valor de r no es la pendiente: puntos perfectamente alineados con pendiente 0,7 dan r = 1.
- Trampa FIR: la correlación no demuestra causalidad.

### Coeficiente de determinación

- r² es la proporción de la variación de una variable que se explica por su relación lineal con la otra.
- Ejemplo: r = −0,9 da r² = 0,81, es decir, el 81 %.
- Se interpreta en porcentaje y nunca es negativo en la regresión lineal simple.

### Modelos de regresión

- Lineal: variable dependiente cuantitativa. Y = a + bX, donde b es el cambio de Y por unidad de X.
- Logística: dependiente binaria; la exponencial del coeficiente es la odds ratio.
- Cox: dependiente tiempo hasta un suceso; la exponencial del coeficiente es la hazard ratio.
- Las independientes pueden ser cuantitativas o cualitativas en los tres.

### Concordancia

- Dos métodos pueden tener r = 1 y no coincidir, si uno mide siempre más que el otro.
- Bland-Altman representa la diferencia frente a la media de los dos métodos.
- El kappa descuenta el acuerdo debido al azar: 1 es acuerdo perfecto y 0, el esperado por azar.
- Con categorías ordinales se usa el kappa ponderado.

### Análisis de supervivencia

- Estudia el tiempo hasta un suceso y admite datos censurados.
- Kaplan-Meier estima la curva de supervivencia; el log-rank compara curvas.
- La función de riesgo (hazard) es la tasa instantánea del suceso en quienes aún no lo han sufrido.
- Riesgos proporcionales: la razón de riesgos entre grupos es constante en el tiempo.

## Tarjetas de repaso

<details><summary>¿Qué es r al cuadrado?</summary>El coeficiente de determinación.</details>

<details><summary>¿Qué valor de r da una recta decreciente perfecta?</summary>−1.</details>

<details><summary>¿Sirve Pearson para medir concordancia?</summary>No; se usan Bland-Altman, intraclase o Lin.</details>

<details><summary>¿Qué índice mide la concordancia de variables categóricas?</summary>El kappa.</details>

<details><summary>¿Cómo es la variable dependiente en la regresión logística?</summary>Binaria.</details>

<details><summary>¿Qué es la función de riesgo?</summary>Una tasa de incidencia.</details>

<details><summary>¿Con qué se calcula el coeficiente de Spearman?</summary>Con las ordenaciones de los valores.</details>


---
_Elaborado por Claude Opus 5.6. Hechos extraídos de las respuestas oficiales del FIR; cita = año·número de pregunta. Las novedades citan su guía._
