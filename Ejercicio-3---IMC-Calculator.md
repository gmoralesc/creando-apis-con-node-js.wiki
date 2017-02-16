## Objetivo

Crear una aplicación que calcule el índice de masa corporal (IMC).

* Recibir los siguientes argumentos por la línea de comando: altura (cm) y masa (kg).
* Escriba por pantalla "Calculando ..."
* Después de un segundo escriba:
  * Fecha y hora del sistema.
  * Valor del IMC.
  * La clasificación del resultado según la siguiente tabla:

| IMC           | Clasificación                 | Color    |
|---------------|-------------------------------|----------|
| < 16          | Infrapeso: Delgadez Severa    | Rojo     |
| 16.00 - 16.99 | Infrapeso: Delgadez moderada  | Rojo     |
| 17.00 - 18.49 | Infrapeso: Delgadez aceptable | Naranja  |
| 18.50 - 24.99 | Peso Normal                   | Verde    |
| 25.00 - 29.99 | Sobrepeso                     | Amarillo |
| 30.00 - 34.99 | Obeso: Tipo I                 | Rojo     |
| 30.00 - 34.99 | Obeso: Tipo II                | Rojo     |
| >40.00        | Obeso: Tipo III               | Rojo     |

## Recomendaciones
* Utilizar la librería [Commander JS](https://github.com/tj/commander.js/) para facilitar la lectura de los parámetros por línea de comando. 
* Utilizar la librería [Chalk](https://www.npmjs.com/package/chalk) para escribir el color de la clasificación

## Extra point
* Guardar en un archivo de texto la salida de la aplicación donde cada línea corresponde a:
`[Fecha y hora] - IMC - Clasificación`

El archivo debe ser guardado en la carpeta `HOME` del usuario autenticado del sistema. Esta información puede ser obtenida de `process.ENV`.