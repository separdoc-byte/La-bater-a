# Bitácora de decisiones

## Proyecto: La batería
**Dispositivo:** Xiaomi Redmi 12 5G  
**Asignatura:** Cálculo Diferencial  
**Etapa:** Semana 1

---

## 1. Selección del fenómeno

**Fecha:** 19 de noviembre de 2026.

**Decisión:** El equipo seleccionó el proceso de carga de la batería de un Xiaomi Redmi 12 5G como fenómeno de estudio.

**Justificación:** Se considera un fenómeno cotidiano que permite analizar matemáticamente cómo cambia el porcentaje de batería con respecto al tiempo y cómo disminuye la velocidad de carga durante el proceso.

**Resultado:** Se definió el porcentaje de batería como variable dependiente y el tiempo transcurrido como variable independiente.

## 2. Selección de la fuente de datos

**Fecha:** 19 de noviembre de 2026.

**Decisión:** Se propone utilizar datos experimentales propios, obtenidos mediante dos ciclos completos de carga del dispositivo.

**Justificación:** La recolección directa permite observar el comportamiento real del teléfono y documentar las condiciones bajo las cuales se realizan las mediciones.

**Metodología propuesta:**
- Registrar el porcentaje de batería cada cinco minutos.
- Utilizar el mismo teléfono, cargador y cable.
- Mantener la pantalla apagada durante las mediciones.
- Realizar dos ciclos completos de carga.
- Conservar los registros originales.

**Estado:** Pendiente de realizar los experimentos.

## 3. Definición del intervalo de medición

**Fecha:** 19 de noviembre de 2026.

**Decisión:** Se propone establecer un intervalo de cinco minutos entre cada observación.

**Justificación:** Este intervalo permite obtener suficientes observaciones para estudiar los cambios en el porcentaje de batería sin hacer excesivamente complicada la recolección manual.

**Estado:** Propuesta pendiente de aprobación por los tres integrantes.

## 4. Regla de limpieza de los datos

**Fecha:** 19 de noviembre de 2026.

**Decisión:** Se establece como criterio conservar las mediciones originales y revisar posibles errores antes de utilizar los datos en los cálculos.

**Reglas:**
- Revisar que los tiempos estén ordenados.
- Comprobar que los porcentajes estén entre 0 % y 100 %.
- Identificar registros duplicados.
- Verificar los datos dudosos con las anotaciones originales.
- Documentar cualquier corrección o exclusión.
- No inventar ni estimar datos faltantes.

**Justificación:** Una revisión adecuada permite evitar errores que puedan alterar los modelos matemáticos y las conclusiones del proyecto.

## 5. Definición del límite de conveniencia

**Fecha:** 19 de noviembre de 2026.

**Decisión propuesta:** Considerar que la carga deja de ser conveniente cuando su velocidad instantánea sea inferior a 0,2 puntos porcentuales por minuto.

**Justificación:** Este umbral representa un aumento inferior a un punto porcentual cada cinco minutos y permite establecer un criterio cuantitativo para analizar cuándo la carga se vuelve lenta.

**Expresión matemática:**

B'(t) = 0,2

**Importante:** Este valor es un criterio operativo propuesto por el equipo y no una característica técnica universal del dispositivo.

**Estado:** Pendiente de aprobación por los tres integrantes.

## 6. Identificación del cargador

**Decisión:** Registrar la marca, potencia nominal y valores de salida (Output) del adaptador utilizado.

**Justificación:** La potencia del cargador y las condiciones de conexión pueden influir en los resultados experimentales.

**Estado:** Pendiente de verificar la etiqueta del cargador.

## 7. Aspectos pendientes

- Realizar el primer ciclo de carga.
- Realizar el segundo ciclo de carga.
- Guardar las mediciones en archivos CSV.
- Fotografiar el procedimiento experimental.
- Registrar la información técnica del cargador.
- Aprobar las decisiones propuestas con los tres integrantes.
- Revisar y congelar los datos originales.

---

## Registro de modificaciones

Las decisiones podrán actualizarse a medida que avance el proyecto. Cada modificación deberá incluir la fecha, la razón del cambio y su efecto sobre el procedimiento experimental.

Semana 1 — La pregunta y los datos
13 al 20 de noviembre de 2026 · Hitos H0 y H1

Objetivo: Definir el fenómeno que íbamos a estudiar, establecer la pregunta del proyecto y determinar cómo conseguiríamos los datos.

Durante esta semana seleccionamos como fenómeno de estudio el proceso de carga de la batería de un celular Xiaomi Redmi 12 5G. Elegimos este tema porque es una situación cotidiana que permite aplicar conceptos de cálculo diferencial para analizar cómo cambia el porcentaje de batería con respecto al tiempo y cómo varía la velocidad de carga.

Definimos dos variables principales: el tiempo transcurrido en minutos como variable independiente y el porcentaje de batería como variable dependiente.

Inicialmente planteamos realizar dos ciclos de carga utilizando el mismo celular, cargador y cable, registrando el porcentaje de batería cada cinco minutos y manteniendo la pantalla apagada para evitar variaciones innecesarias.

También establecimos criterios para revisar los datos, como comprobar que los porcentajes estuvieran entre 0 % y 100 %, verificar los tiempos, identificar registros duplicados y conservar las mediciones originales.

Finalmente, planteamos un umbral de 0,2 puntos porcentuales por minuto para determinar cuándo la velocidad de carga sería demasiado baja como para considerar conveniente seguir esperando.

Resultado de la semana: Quedó definido el fenómeno, las variables, el procedimiento experimental inicial y los criterios de limpieza de datos. También comenzamos a organizar las decisiones del proyecto en el archivo bitacora_decisiones.md.

Semana 2 — El modelo
21 al 27 de noviembre de 2026 · Hito H2

Objetivo: Representar matemáticamente el comportamiento de la carga de una batería y comparar diferentes modelos.

Durante esta semana comenzamos trabajando con Python y las bibliotecas Pandas, NumPy, Matplotlib y SciPy para cargar los datos, organizarlos y representarlos gráficamente.

Primero realizamos las gráficas del porcentaje de carga en función del tiempo, observando el comportamiento de los ciclos de carga de la batería utilizados como referencia de la NASA.

Después trabajamos con dos modelos matemáticos: el exponencial y el logístico. Utilizamos curve_fit de SciPy para encontrar los parámetros de cada función y calcular el error absoluto medio (MAE).

Los resultados obtenidos fueron:
- Modelo exponencial: porcentaje límite aproximado de 103,37 %, constante de crecimiento de 0,02604 min⁻¹ y error MAE de 2,95 %.
- Modelo logístico: límite aproximado de 98,23 %, tasa de crecimiento de 0,07277 min⁻¹, punto central de 29,79 minutos y error MAE de 1,89 %.
Al comparar los resultados observamos que el modelo logístico presentaba un menor error y representaba mejor el comportamiento de saturación de la carga.

Por esta razón, consideramos que el modelo logístico era una mejor representación de los datos de referencia, ya que una batería tiene una capacidad máxima y su crecimiento no puede continuar indefinidamente.

Resultado de la semana: Conseguimos representar gráficamente los datos, ajustar dos familias de funciones, calcular sus errores y justificar la elección del modelo logístico para los datos de referencia.

Evidencia: laBateriaWeek2.ipynb, ajustes y resultados de los modelos.

Semana 3 — La derivada
28 de noviembre al 3 de diciembre de 2026 · Hito H3

Objetivo: Analizar la velocidad de carga mediante tasas de cambio promedio y derivadas.

Durante esta semana trabajamos con las tasas de cambio promedio para estudiar cuánto aumentaba el porcentaje de batería en relación con el tiempo.

Utilizamos las diferencias entre los valores consecutivos de las mediciones para calcular:
\[
\frac{\Delta y}{\Delta t}
\]

También comparamos los resultados utilizando intervalos más amplios de diez minutos. Observamos que al aumentar los intervalos la gráfica se suavizaba, pero se perdía precisión para identificar el momento exacto en el que comenzaba a disminuir la velocidad de carga.

Posteriormente trabajamos con un modelo exponencial de la forma:
\[
f(t)=P_{\infty}(1-e^{-kt})
\]

Realizamos la derivación matemática a mano y utilizamos SymPy para comprobar el resultado.

La derivada obtenida fue:
\[
f'(t)=P_{\infty}ke^{-kt}
\]

Esta expresión representa la velocidad instantánea de carga, medida en puntos porcentuales por minuto.

Para comprobar el comportamiento de la derivada escogimos el instante \(a=45\) minutos. Obtuvimos:
\[
f'(45)\approx0,833946
\]

Esto significa que, según el modelo utilizado en este análisis, alrededor de los 45 minutos la batería estaba aumentando aproximadamente 0,834 puntos porcentuales por minuto.

Finalmente, comparamos la derivada con el cociente incremental para comprobar que los valores se aproximaban al mismo resultado.

Resultado de la semana: Aplicamos las tasas de cambio promedio, realizamos la derivación del modelo exponencial y utilizamos herramientas de Python para verificar matemáticamente los resultados.

Evidencia: LaBateriaWeek3.ipynb, tasas promedio, derivación y cociente incremental.


## Semana 4 – Cierre


Datos. Base: reporte experimental del Redmi 12 5G (GaN 20 W, 90 min, ≈ 5 % → 95 %, +5 pp cada 5 min). Contraste: celda Li-ion de la NASA. Los 19 puntos del Redmi están reconstruidos del patrón comunicado (no hay tabla de lecturas originales).

Decisión: familia. Elegida: lineal B(t)=5+t (B'=1 pp/min). Descartada: saturación exponencial.

Ambas tienen error ≈ 0, así que el error no decide.
Razón: la lineal tiene parámetros con significado (m = velocidad, b = % inicial); la exponencial solo imita la recta con B∞ ≈ 10⁵ % y k ≈ 10⁻⁶ 1/min, y el frenado que la justifica físicamente no aparece hasta 95 %.

Decisión: respuesta a la pregunta. Con los datos propios, el ritmo (1 pp/min) nunca baja del umbral de 0,2 pp/min entre 5 % y 95 %: no se alcanzó el punto de "no vale la pena". El contraste NASA ubica el cruce hacia 94,5–95,7 % (hipótesis, no medición propia).

Argumento de cálculo: B'(t)=1 constante → sin extremo, sin inflexión, sin cruce en [0, 90] min.
Con la familia descartada: tampoco hay cruce en el rango medido; la respuesta no cambia.
Umbral 0,2 pp/min: decisión nuestra (el mismo de la predicción de la semana 1).

Límite t → ∞. Lineal → +∞ (supera 100 % desde t = 95 min); exponencial → ~10⁵ %. Sin sentido físico: el modelo solo vale dentro del intervalo medido.

Intervalo de validez. 0–90 min (5–95 %).

Dato vs supuesto. Dato: dispositivo, cargador, duración, 95 % final medido, patrón +5/5 min. Supuesto: 5 % inicial exacto, linealidad entre lecturas, representatividad de una sola prueba, umbral, que la NASA ilustra el tramo > 95 %.

Predicciones de la semana 1. Ritmo inicial: predijimos 1,3, observamos 1,0 (sobreestimado). Cruce del umbral: predijimos ≈ 120 min y 75–80 %; en el Redmi no ocurre antes de 90 min ni de 95 %. Acertamos en que el ritmo baja al acercarse al 100 %, pero no en que lo hiciera desde el inicio.

Pendiente. Repetir la carga hasta 100 % con tabla de lecturas.
