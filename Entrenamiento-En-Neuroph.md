## Entrenamiento con Neuroph

## Los datos que se usaran son las siguientes

Datos de entrada: estas se obtienen a partir de la transformada de Fourier; nos proporciona 6 datos como entrada para la red neuronal.

Tabla 1. Datos que se usaran como entradas a la red neuronal.

|Palabra|Entrada|Entrada|Entrada|Entrada|Entrada|Entrada|
| ------------  |  ---------------  |------------  |  ---------------  | ------------  |  ---------------  |------------ |
| Abrir Word	| 5.03765443	| -4.91747495	| 1.16557777	| 2.54495674	| -5.87675429	| 2.55821221|
| Abrir CMD (terminal)	| 0.80438469	| -1.70752047	| -0.11393426	| 1.31285914	| -1.86314206	| 0.02671551|
| Abrir Solitario	| 4.69720506	| -1.77711417	| -1.20990075	| 0.71086019	| -0.64044225	| 4.48441995|
| Abrir Excel	| 2.04424812	| -4.69246883	| 3.29483815	| 3.26663668	| -2.38758877	| 1.87432863|

En la primera columna están las palabras dichas, y la fila completa representa la transformación del audio a datos, en este caso números, que pueda ser procesada por la red neuronal.

## Datos de salida

por la naturaleza del proyecto, se pensó en asignar a cada salida de audio un arreglo de bits como: 1000 como condicionantes, para proceder a abrir cierto programa.

|Palabra|Entrada|Entrada|Entrada|Entrada|
| ------------  |  ---------------  |------------  |  ---------------  |------------  | 
|Abrir Word	|   1 |	0 |	0 |	0 |
| Abrir terminal |  0 |	1 |	0 |	0 |
| Abrir solitario | 0 |	0 |	1 |	0 |
| Abrir Excel	 |  0 |	0 |	0 |	1 |


## Herramienta para entrenamiento

Se utilizó Neuroph Studio para realizar los entrenamientos de las cuatro muestras de audio, quedando estructurado de la siguiente manera:

Backpropagation (Perceptron Multilayer): como algoritmo de aprendizaje supervisado.

Capas y capas ocultas: en total son 3 capas, 1 capa de entrada con 6 neuronas, 1 capa oculta de 10 neuronas, y una capa de salida con 4 neuronas.

Las capas ocultas fueron de 10, para que el resultado de las salidas no sean tan exactos, de esta forma si existiera una segunda voz, se puedan realizar rangos de aceptación de una voz o de otras.

Imagen 1. Estructura de la red neuronal.
![](https://github.com/EstuardoTS/ReconocimientoVozIA/blob/master/Entrenamiento_Neuroph/EstructuraRN.PNG)

Entrenamiento: para el entrenamiento se utilizó un Error máximo de 0.01 y una constante de aprendizaje de 0.2. Dando un buen resultado de entrenamiento:

Imagen 2. Resultado del entrenamiento.

![](https://github.com/EstuardoTS/ReconocimientoVozIA/blob/master/Entrenamiento_Neuroph/ResultadosEntrenamiento.PNG)

En la imagen 2 se puede observar que las salidas están en un rango aceptable, arriba de 0.8, tomando en cuenta que solo se entrenó una sola voz diciendo varias palabras “comandos”, para poder abrir un programa.

La gráfica del entrenamiento se comportó de la siguiente manera:

![](https://github.com/EstuardoTS/ReconocimientoVozIA/blob/master/Entrenamiento_Neuroph/Grafica.PNG)

Pesos de las neuronas en
Capa 2:

![](https://github.com/EstuardoTS/ReconocimientoVozIA/blob/master/Entrenamiento_Neuroph/PesosCapa2.PNG)
![](https://github.com/EstuardoTS/ReconocimientoVozIA/blob/master/Entrenamiento_Neuroph/PesosCapa2(2).PNG)

Pesos de las neuronas en
Capa 3:

![](https://github.com/EstuardoTS/ReconocimientoVozIA/blob/master/Entrenamiento_Neuroph/PesosCapa3.PNG)
