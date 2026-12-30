# Calibración, señal/ruido y preparación de la muestra

**Técnicas instrumentales y Química analítica** · 12 preguntas oficiales en 7 de 18 exámenes · previsión 2027: 0.9 preguntas · tendencia: sube

![Preguntas por año, 2009 a 2026](tecnicas_instrumentales-02.svg)

Abarca la curva de calibrado, la adición estándar, el patrón interno, la sensibilidad y la relación señal/ruido. El FIR pregunta cuándo se usa cada método de calibración y qué significa la pendiente de la recta.

## Lo que pregunta el FIR

- Las curvas de calibrado se construyen preparando patrones de concentración conocida de analito y midiendo la respuesta del procedimiento analítico a esos patrones. <sub>(2×: 2014·164, 2026·202)</sub>
- En espectrofotometría, la curva de calibrado relaciona la absorbancia con la concentración de patrones del fármaco y permite calcular la concentración de muestras desconocidas. <sub>(1×: 2026·202)</sub>
- La sensibilidad de calibración es el cambio de la señal por cambio unitario de la concentración de analito: la pendiente de la recta de calibrado. <sub>(3×: 2012·46, 2019·167, 2022·154)</sub>
- En la recta S = 0,037 + 1,25 · [analito], el valor 1,25 es la pendiente, es decir, la sensibilidad de calibrado; 0,037 es la ordenada en el origen. <sub>(1×: 2026·155)</sub>
- El método del patrón interno compensa las fluctuaciones del instrumento y minimiza los errores instrumentales de la medida. <sub>(1×: 2009·54)</sub>
- El método de adición estándar se recomienda en muestras complejas en las que es probable un efecto matriz importante, para minimizarlo. <sub>(1×: 2015·172)</sub>
- En el método de las adiciones estándar, la concentración de la muestra se obtiene de la abscisa en el origen: el punto en que la recta extrapolada corta el eje de concentraciones. <sub>(1×: 2026·157)</sub>
- La calidad de un espectro se define por la relación entre la señal que contiene información (S) y el ruido (R). <sub>(1×: 2015·170)</sub>
- Aumentan la relación señal/ruido el promediado de señales, el filtrado digital con transformada de Fourier y el uso de amplificadores adecuados; los dispositivos de alta impedancia no sirven para ello. <sub>(1×: 2026·156)</sub>
- Los silicatos y otros materiales refractarios se disgregan por fusión con un fundente como el carbonato de sodio (Na2CO3). <sub>(1×: 2019·165)</sub>

## Desarrollo

### Calibrado externo

- La señal de los patrones se ajusta por mínimos cuadrados a una recta: señal = ordenada en el origen + pendiente · concentración.
- El blanco contiene todo menos el analito y corrige la señal de fondo.
- La muestra debe caer dentro del intervalo lineal; no se debe extrapolar.
- Supone que la matriz de la muestra no altera la respuesta respecto a los patrones.

### Adición estándar

- Se añaden cantidades crecientes y conocidas de analito a alícuotas iguales de la propia muestra.
- Todas las medidas comparten la misma matriz, por lo que el efecto matriz es igual en todas.
- La recta corta el eje de concentraciones en un valor negativo, cuyo valor absoluto es la concentración de analito en la disolución medida.
- Trampa FIR: la adición estándar corrige la matriz; el patrón interno, las fluctuaciones instrumentales y las pérdidas de muestra.

### Patrón interno

- Es una sustancia distinta del analito que se añade en cantidad fija a muestras, patrones y blanco.
- Se representa el cociente entre la señal del analito y la del patrón interno frente a la concentración de analito.
- Debe parecerse al analito, no estar en la muestra y dar una señal separada.
- Es muy útil en cromatografía de gases, donde el volumen inyectado es pequeño y variable.

### Sensibilidad

- Sensibilidad de calibración: pendiente de la recta. No tiene en cuenta la precisión.
- Sensibilidad analítica: pendiente dividida por la desviación estándar de la señal a esa concentración.
- Una pendiente mayor permite distinguir concentraciones más próximas.

### Señal y ruido

- La relación señal/ruido equivale a la media de la señal dividida por su desviación estándar.
- Al promediar n barridos, la relación señal/ruido crece con la raíz cuadrada de n: con 16 barridos se multiplica por 4.
- Tipos de ruido: térmico o de Johnson, de disparo, de parpadeo y ambiental.
- Métodos de hardware: apantallamiento y toma de tierra, amplificadores diferenciales, filtros analógicos y modulación.

### Disolución de la muestra

- La digestión ácida usa HNO3, HCl o HClO4; el HF disuelve silicatos, pero es peligroso y ataca el vidrio.
- La fusión con carbonato de sodio convierte los silicatos en formas solubles.
- Los fundentes se usan solo cuando los ácidos fallan, porque añaden sales e impurezas.

## Tarjetas de repaso

<details><summary>¿Qué representa la pendiente de la recta de calibrado?</summary>La sensibilidad del método.</details>

<details><summary>¿Qué calibración corrige el efecto matriz?</summary>La adición estándar.</details>

<details><summary>¿Qué método corrige las fluctuaciones instrumentales?</summary>El patrón interno.</details>

<details><summary>¿De dónde sale la concentración en la adición estándar?</summary>De la abscisa en el origen.</details>

<details><summary>¿Qué fundente disgrega los silicatos?</summary>El carbonato de sodio.</details>

<details><summary>¿Qué define la calidad de un espectro?</summary>La relación señal/ruido.</details>

<details><summary>¿Con qué se construye una curva de calibrado?</summary>Con patrones de concentración conocida.</details>


---
_Elaborado por Claude Opus 5.6. Hechos extraídos de las respuestas oficiales del FIR; cita = año·número de pregunta. Las novedades citan su guía._
