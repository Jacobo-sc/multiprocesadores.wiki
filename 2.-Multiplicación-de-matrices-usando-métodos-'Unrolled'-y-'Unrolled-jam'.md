Es importamte considerar un eficiente manejo de memoria al momento de realizar programas. Cuando ejecutamos un programa, los datos de computo son almacenados en la memoria caché. A continuación se presentan dos métodos para eficientizar este manejo de memoria.
## Unrolling loop
Para ciclos simples esta solución puede hacer más eficiente la ejecución de las iteraciones al ahorrar saltos de memoria al recorrer la memoria caché. 
![Unrolling loop](https://www.researchgate.net/profile/Mariem_Makni/publication/326943978/figure/fig3/AS:676882215358464@1538392704087/Loop-unrolling-pragma.jpg)

Tal cómo podemos observar en la imagen, la solución es simple, con el fin de ahorrar saltos en las iteraciones del ciclo for, se añade un ejecución y se suma al incremento. 

## Unrolled y Unrolled jam

Para ciclos con arreglos bidimensionales se deben considerar dos métodos.
Para esta demostración, ejecutaremos la multiplicación de dos matrices de igual tamaño y contenido de tal forma que: 

[C]=[A]*[A]


Primero observaremos la ejecución del código sin la aplicación de algún método de optimización, con el objetivo de medir los tiempos de ejecución y comprobar el funcionamiento de los mismos.

### Multiplicación de matrices
La multiplicación de matrices requiere la anidación de ciclos for para lograr su objetivo, una regla de esta operación es que el número de columnas de la matriz A debe ser igual al número de filas de la matriz B. Se multiplican todos los elementos de la fila de la matriz A por la fila de la matriz B y el resultado se suma y se asigna a la posición de la (fila,columna). 

![Lógica de multiplicación](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcSUBsrI9F33wM-XHBBqvD_2H7iIySVOEP5NBg&usqp=CAU)

Las pruebas que se verán a continuación son para una matríz de **nxn dónde n es igual a 99**.

![Multiplicación de matrices](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/multiplicacion_normal.png)
![Tiempo multiplicación](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/tiempo_multi.png)

Podemos observar que el **tiempo de ejecución** y almacenado en archivo es de **0.031163**. 

### Multiplicación de matrices con método Unrolled
El método unrolled es una variante del unrolling loop para arreglos de más de una dimensión, dónde lo que se hace es repetir el ciclo pero en esta ocasión una localidad de memoria del arreglo adelantada, de esta manera el ciclo principal ahorra pasos en memoria. 

![Multiplicación de matrices unrolled](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/multiplicacion_unrolled_simple.png)
![Tiempo multiplicación](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/tiempo_unrolled.png)

El tiempo de ejecución disminuye considerablemente. 

### Multiplicación de matrices con método Unrolled & jam

El método unrolled & jam es muy parecido al método original de unrolled loop, la lógica es la misma, dentro de todos los ciclos anidados al principal, se ahorraran saltos de memoria al añadir las operaciones del nivel posterior, y se agregarán al incremento por cada repetición que se haga de las operaciones.

![Multiplicación de matrices unrolled and jam](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/multiplicacion_unrolled_jam.png)
![Tiempo multiplicación](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/tiempo_unrolled_jam.png)

El tiempo de ejecución disminuye de igual forma, y se nota un parecido respecto al método de unrolled.

## Observaciones

Ambos métodos muestran aumentar la eficiencia de la ejecución del programa, aúnque para esta demostración el tiempo de ejecución del método de unrolled fue menor, en la práctica existen variaciones entre ambos que los pocisiona a la par. 

Los cambios no son perceptibles cuando la tarea a ejecutar requiere pocos recursos de memoria, inclusive se muestran más lentos cómo es el siguiente caso con una matriz con n = 9:

![Tiempo multiplicación](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/multiplicacion_9.png)

Pero al aumentar el numero de iteraciones la tarea se vuelve más complicada y es cuando los métodos muestran su verdadero potencial. 

[Código de la sección](https://github.com/Jacobo-sc/multiprocesadores/tree/master/Multiplicacion_matrices)

[Transformación de una imagen a color en escala de grises, usando y sin usar MALLOC](https://github.com/Jacobo-sc/multiprocesadores/wiki/Transformaci%C3%B3n-de-una-imagen-a-color-en-escala-de-grises,-usando-y-sin-usar-MALLOC)