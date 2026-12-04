# Fuentes y metodología de los datos

## 1. Fuente de los datos

Los datos utilizados en este proyecto son de elaboración propia y se obtendrán mediante mediciones experimentales realizadas con un teléfono Xiaomi Redmi 12 5G.

No se utilizarán datos generados artificialmente ni estimaciones para completar las observaciones.

## 2. Descripción de los experimentos

Se realizarán dos ciclos completos de carga del dispositivo.

- Experimento 1: [Fecha de realización].
- Experimento 2: [Fecha de realización].
- Intervalo de medición: 5 minutos.
- Instrumento de medición: indicador digital del porcentaje de batería del celular.
- Instrumento para medir el tiempo: cronómetro.

## 3. Condiciones experimentales

Se procurará mantener el mismo celular, cargador y cable durante ambos experimentos. La pantalla permanecerá apagada y se evitará utilizar el dispositivo mientras se carga.

Se procurará mantener condiciones ambientales similares y se registrarán las interrupciones o variaciones que puedan afectar los resultados.

## 4. Identificación del cargador

- Marca: [Marca del cargador].
- Potencia nominal: [Potencia indicada en la etiqueta].
- Salida (Output): [Voltaje y amperaje indicados en la etiqueta].
- Cable utilizado: USB tipo C.

## 5. Archivos originales

- `carga_1.csv`: mediciones del primer ciclo de carga.
- `carga_2.csv`: mediciones del segundo ciclo de carga.

## 6. Regla de limpieza de datos

Se conservarán las observaciones originales y se revisarán los tiempos, porcentajes, registros duplicados y posibles errores antes de construir el conjunto definitivo de datos.

Los valores incorrectos se comprobarán contra el registro original. Toda corrección o exclusión deberá quedar documentada.

Los datos faltantes no se reemplazarán por valores inventados.

## 7. Reproducibilidad

Otra persona podrá reproducir la recolección siguiendo el protocolo descrito, utilizando el mismo dispositivo, un cargador identificado y un intervalo de medición de cinco minutos.


## Enlace Base de datos usada: (Randomized Battery Usage NASA)

https://data.nasa.gov/docs/legacy/ames/2.Battery_Uniform_Distribution_Discharge_Room_Temp_DataSet_2Post.zip
