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

## La batería: ¿a partir de qué porcentaje deja de valer la pena esperar?

Proyecto de Cálculo Diferencial. Pregunta de partida: ¿a qué ritmo carga un celular a lo largo de una carga completa y a partir de qué porcentaje deja de valer la pena esperar?

Respuesta en una frase

Con un umbral de 0,3 %/min (ganar menos de 18 puntos por hora), deja de valer la pena esperar a partir de ≈ 92 % de batería (≈ 70–85 min de carga). La carga arranca a ≈ 1,6–1,9 %/min y se frena hasta < 0,06 %/min al final.

Datos
datos/nasa_carga.csv: 3 ciclos de carga (≈ 170–186 min, una muestra cada 0,5 min) de una celda Li-ion 18650 del banco de pruebas de la NASA (Randomized Battery Usage, ciclos de carga de referencia). Columnas: ciclo, tiempo_min, porcentaje.
El porcentaje se calculó integrando la corriente (regla del trapecio) y normalizando a 100 % al final de cada ciclo; es relativo a cada ciclo, no el nivel real de una batería.
(Completar:) mediciones propias del Xiaomi Redmi 12 5G, si se usan: cargador, condiciones, cada cuánto se anotó.
Modelos
Familia	Razón física	MAE
Saturación exponencial (elegida) P(t)=P∞(1−e^(−kt))	El ritmo es proporcional a lo que falta cargar: P' = k(P∞ − P)	2,95 %
Logística (descartada) P(t)=L/(1+e^(−r(t−t0)))	Llenado acotado con fase de arranque	1,89 %

Parámetros (exponencial): P∞ = 103,37 %, k = 0,02604 1/min. Elegimos la exponencial porque arranca en 0 %, tiene 2 parámetros con significado claro y expresa la razón física; el menor error de la logística se debe en parte a su tercer parámetro.

Resultado
t* = (1/k)·ln(P∞k/u) y P* = P∞ − u/k → con u = 0,3 %/min: t* ≈ 84 min, P* ≈ 91,8 %.
Con la familia descartada: t* ≈ 72 min, P* ≈ 93,9 % (cambia ~12 min y ~2 puntos).
Datos crudos: ≈ 92 % entre los min 70 y 76.
La respuesta depende más del umbral que de la familia.
Límites
Intervalo de validez: 45–160 min (≈ 71–78 % a ≈ 99,7 %).
P∞ > 100 % no tiene sentido físico: el modelo no se extrapola más allá de ≈ 131 min.
Datos de una celda de laboratorio: la forma de la curva es comparable a la de un celular; los valores de los parámetros no.
Cómo reproducir

Abrir LaBateriaWeek4.ipynb en Colab → Entorno de ejecución → Reiniciar y ejecutar todo. Semana 2: laBateriaWeek2.ipynb (ajuste). Semana 3: LaBateriaWeek3.ipynb (derivada). Decisiones: bitacora_decisiones.md.
