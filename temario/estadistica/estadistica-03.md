# Distribuciones de probabilidad y estimación

**Bioestadística, Epidemiología y Salud pública** · 11 preguntas oficiales en 9 de 18 exámenes · previsión 2027: 0.3 preguntas · tendencia: baja

![Preguntas por año, 2009 a 2026](estadistica-03.svg)

Trata de las leyes binomial, de Poisson y normal, el error estándar y los intervalos de confianza. El FIR pide reconocer la binomial en un enunciado y calcular el error estándar de la media.

## Lo que pregunta el FIR

- El número de éxitos en n ensayos independientes con la misma probabilidad sigue una distribución binomial, por ejemplo los pacientes que responden entre 10 tratados. <sub>(2×: 2009·60, 2014·209)</sub>
- Para calcular la probabilidad de que en un grupo de 15 personas haya exactamente 7 enfermos, con un 10 % de afectados, se usa la distribución binomial. <sub>(1×: 2012·53)</sub>
- La ley de Poisson describe bien las características poco frecuentes (π < 0,05) en muestras muy grandes (n ≥ 100). <sub>(1×: 2020·176)</sub>
- Con n grande, la proporción muestral sigue aproximadamente una normal de media p y varianza p(1 − p)/n. <sub>(1×: 2016·207)</sub>
- El error estándar de la media es la desviación estándar dividida entre la raíz de n: con varianza 25 y n = 100, vale 5/10 = 0,50. <sub>(1×: 2019·207)</sub>
- El intervalo de confianza del 95 % estima la media de la población, no el rango donde está el 95 % de los individuos. <sub>(1×: 2009·58)</sub>
  - _Nota: La clave habla de un 95 % de probabilidad de que la media esté en el intervalo. En rigor frecuentista, el 95 % es la proporción de intervalos que contendrían la media al repetir el muestreo._
- En un intervalo de predicción de una proporción, α es la probabilidad de no contener las proporciones muestrales p. <sub>(1×: 2021·161)</sub>

## Desarrollo

### Distribución binomial

- Condiciones: n fijo, dos resultados posibles, probabilidad p constante e independencia entre ensayos.
- Media = n·p; varianza = n·p·(1 − p).
- Probabilidad de k éxitos: combinaciones de n sobre k × p^k × (1 − p)^(n − k).
- Ejemplo: con n = 10 y p = 0,8, la media es 8 y la varianza, 1,6.

### Distribución de Poisson

- Modela sucesos raros por unidad de tiempo, espacio o población.
- Tiene un solo parámetro, λ, que es a la vez la media y la varianza.
- Aproxima a la binomial cuando n es grande y p pequeña, con λ = n·p.

### Distribución normal

- Es simétrica, con forma de campana y definida por la media y la desviación estándar.
- Entre la media ± 1,96 desviaciones estándar está el 95 % de los valores.
- La normal tipificada tiene media 0 y desviación 1: z = (x − μ)/σ.
- Teorema central del límite: la media muestral tiende a la normal al crecer n, sea cual sea la distribución de origen, si su varianza es finita.

### Desviación estándar y error estándar

- La desviación estándar mide la variabilidad entre individuos.
- El error estándar mide la precisión de la estimación y baja al aumentar n.
- Para reducir el error estándar a la mitad hay que multiplicar n por 4.
- Trampa FIR: si el enunciado da la varianza, primero hay que sacar la raíz cuadrada.

### Intervalo de confianza

- Para la media: media ± z × error estándar; con σ desconocida y n pequeño se usa la t de Student.
- Más confianza da un intervalo más ancho; más tamaño muestral, uno más estrecho.
- Con dos muestras independientes y varianzas iguales, la t tiene n1 + n2 − 2 grados de libertad.

### Confianza y predicción

- Intervalo de confianza: parte de la muestra y busca el parámetro.
- Intervalo de predicción: parte del parámetro conocido y busca los valores que darán las muestras.
- α es siempre el complemento: 1 − α es el nivel de confianza o de predicción.

## Tarjetas de repaso

<details><summary>¿Qué distribución siguen los éxitos en n ensayos independientes?</summary>La binomial.</details>

<details><summary>¿Qué ley se usa con sucesos raros y muestras muy grandes?</summary>La de Poisson.</details>

<details><summary>¿Cómo se calcula el error estándar de la media?</summary>Desviación estándar entre la raíz de n.</details>

<details><summary>¿Cuál es la varianza de una proporción muestral?</summary>p(1 − p)/n.</details>

<details><summary>¿Varianza 25 y n = 100: qué error estándar hay?</summary>0,50.</details>

<details><summary>¿Qué estima un intervalo de confianza de la media?</summary>La media de la población.</details>


---
_Elaborado por Claude Opus 5.6. Hechos extraídos de las respuestas oficiales del FIR; cita = año·número de pregunta. Las novedades citan su guía._
