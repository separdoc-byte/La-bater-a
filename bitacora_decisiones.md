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

Decisión: respuesta a la pregunta de partida. Deja de valer la pena esperar a partir de ≈ 92 % de batería (t* ≈ 84 min según el modelo; 70–76 min según los datos crudos), con umbral u = 0,3 %/min.

Argumento de cálculo: cruce de umbral. P'(t) = P∞·k·e^(−kt) es estrictamente decreciente (P'' < 0), así que no hay extremo ni inflexión. t* = (1/k)·ln(P∞k/u); P* = P∞ − u/k.
El umbral es una decisión nuestra, no un dato. Con u = 0,2 → ≈ 95–96 %; con u = 0,5 → ≈ 84–91 %.

Familia elegida: saturación exponencial. Descartada: logística.

Recalculada con la logística: t* ≈ 72 min, P* ≈ 93,9 % (Δ ≈ 12 min, ≈ 2 puntos). La conclusión no cambia.
Razón de elegir: arranca en 0 %, 2 parámetros interpretables, ecuación P' = k(P∞ − P) con razón física. La logística tiene menor MAE (1,89 vs 2,95 %) pero su fase de arranque no aparece en los datos.

Límite t → ∞: P∞ = 103,4 % > 100 %: sin sentido físico. El modelo supera 100 % desde t ≈ 131 min. Se usa solo dentro de 45–160 min.

Dato vs supuesto: dato = pares (t, %) de 3 ciclos. Supuestos = una sola curva para los 3 ciclos, familia exponencial, umbral 0,3 %/min, porcentaje relativo a cada ciclo, que la celda de laboratorio ilustra el celular.

Pendiente: confrontar con las predicciones a mano de la semana 1 (tabla en el cuaderno).
