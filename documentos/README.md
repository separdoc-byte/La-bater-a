# Documentos del proyecto

En esta carpeta se almacenarán los informes y documentos PDF del proyecto La batería.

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
