# Modelos compartimentales y análisis no compartimental

**Biofarmacia y Farmacocinética** · 10 preguntas oficiales en 9 de 18 exámenes · previsión 2027: 0.5 preguntas · tendencia: estable

![Preguntas por año, 2009 a 2026](biofarmacia-12.svg)

Modelo bicompartimental, sus constantes y volúmenes, y el método de los momentos (MRT, MAT). El FIR pregunta definiciones exactas.

## Lo que pregunta el FIR

- En el modelo bicompartimental, la constante híbrida alfa rige la fase de disposición rápida y engloba distribución, retorno y eliminación. <sub>(1×: 2014·108)</sub>
- En el modelo bicompartimental intravenoso, la constante del paso del compartimento uno al cero es la constante de eliminación. <sub>(1×: 2019·117)</sub>
- En un fármaco bicompartimental, el volumen en función del área (Vβ) es mayor que el volumen en estado de equilibrio estacionario (Vss). <sub>(1×: 2014·113)</sub>
- El volumen en equilibrio estacionario, el extrapolado y el volumen beta o de área son volúmenes aparentes de distribución total. <sub>(1×: 2017·118)</sub>
- El Vss se calcula con las constantes de transferencia entre compartimento central y periférico, cuando la cantidad en el periférico es máxima. <sub>(1×: 2018·115)</sub>
- Las microconstantes de distribución, como la del compartimento 1 al 2, solo se obtienen con tratamiento compartimental. <sub>(1×: 2021·95)</sub>
- El análisis no compartimental se aplica a fármacos con cinética lineal, no a los no lineales. <sub>(1×: 2022·111)</sub>
- La constante de Michaelis-Menten es la concentración a la que la velocidad es la mitad de la máxima; no es la mitad de la velocidad máxima. <sub>(1×: 2022·111)</sub>
- El tiempo medio de residencia (MRT) es el tiempo en que se elimina el 63,2 % de una dosis intravenosa. <sub>(1×: 2025·120)</sub>
- El tiempo medio de absorción coincide con el tiempo medio de residencia en el lugar de absorción cuando el fármaco se administra en disolución. <sub>(2×: 2016·40, 2020·99)</sub>

## Desarrollo

### Modelo bicompartimental

- Compartimento central: plasma y órganos muy irrigados; periférico: tejidos menos irrigados.
- C = A·e^(−αt) + B·e^(−βt), con α mayor que β.
- Microconstantes: k12 (distribución), k21 (retorno) y k10 (eliminación).
- α + β = k12 + k21 + k10; α·β = k21·k10.

### Volúmenes en dos compartimentos

- Volumen central: Vc = dosis/(A + B).
- Vss = Vc·(1 + k12/k21).
- Orden de menor a mayor: Vc, Vss, Varea, Vextrapolado.
- El volumen aparente crece desde Vc hasta hacerse constante en la fase terminal.

### Método de los momentos

- AUC es el momento de orden cero y AUMC, el de orden uno.
- MRT = AUMC/AUC en bolo intravenoso.
- En monocompartimental, MRT = 1/k: pasado ese tiempo queda e^(−1), un 36,8 %.
- Ventaja: no hay que elegir un modelo; exige linealidad y eliminación desde el compartimento central.

### Tiempos medios

- MAT = MRT de la vía extravascular menos MRT intravenoso.
- En una forma sólida, el MAT incluye disgregación, disolución y absorción.
- El tiempo medio de disolución es la diferencia entre la forma sólida y la disolución.
- Trampa FIR: en disolución no hay que liberar nada; por eso MAT y tiempo en el lugar de absorción coinciden.

## Tarjetas de repaso

<details><summary>¿Qué engloba la constante alfa?</summary>Distribución, retorno y eliminación</details>

<details><summary>¿Qué volumen es mayor, Varea o Vss?</summary>Varea</details>

<details><summary>¿Qué porcentaje se ha eliminado al llegar al MRT?</summary>El 63,2 %</details>

<details><summary>¿Qué parámetro exige modelo compartimental?</summary>Las microconstantes, como k12</details>

<details><summary>¿Cuándo coinciden MAT y tiempo en el lugar de absorción?</summary>Con el fármaco en disolución</details>

<details><summary>¿Sirve el análisis no compartimental en cinética no lineal?</summary>No</details>

<details><summary>¿Qué es Km?</summary>La concentración con la que la velocidad es la mitad de la máxima</details>


---
_Elaborado por Claude Opus 5.6. Hechos extraídos de las respuestas oficiales del FIR; cita = año·número de pregunta. Las novedades citan su guía._
