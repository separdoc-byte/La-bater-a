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
