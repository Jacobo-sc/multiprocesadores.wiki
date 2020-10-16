Es importamte considerar un eficiente manejo de memoria al momento de realizar programas. Cuando ejecutamos un programa, los datos de computo son almacenados en la memoria caché. A continuación se presentan dos métodos para eficientizar este manejo de memoria.
## Unrolling loop
Para ciclos simples esta solución puede hacer más eficiente la ejecución de las iteraciones al ahorrar saltos de memoria al recorrer la memoria caché. 
![Unrolling loop](https://www.researchgate.net/profile/Mariem_Makni/publication/326943978/figure/fig3/AS:676882215358464@1538392704087/Loop-unrolling-pragma.jpg)

Tal cómo podemos observar en la imagen, la solución es simple, con el fin de ahorrar saltos en las iteraciones del ciclo for, se añade un ejecución y se suma al incremento. 

## Unrolled y Unrolled jam

Para ciclos con arreglos bidimensionales se deben considerar dos métodos.
Para esta demostración, ejecutaremos la multiplicación de dos matrices de igual tamaño y contenido de tal forma que: 

[C]=[A]*[A]


Primero observaremos la ejecución del código sin la aplicación de algún método de optimización, con el objetivo de medir los tiempos y comprobar el funcionamiento de los mismos.

### Multiplicación de matrices

![Multiplicación de matrices](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/multiplicacion_normal.png)
![Tiempo multiplicación](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/tiempo_multi.png)

### Multiplicación de matrices con método Unrolled

![Multiplicación de matrices unrolled](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/multiplicacion_unrolled_simple.png)
![Tiempo multiplicación](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/tiempo_unrolled.png)

### Multiplicación de matrices con método Unrolled & jam

![Multiplicación de matrices unrolled and jam](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/multiplicacion_unrolled_jam.png)
![Tiempo multiplicación](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/tiempo_unrolled_jam.png)

[Transformación de una imagen a color en escala de grises, usando y sin usar MALLOC](https://github.com/Jacobo-sc/multiprocesadores/wiki/Transformaci%C3%B3n-de-una-imagen-a-color-en-escala-de-grises,-usando-y-sin-usar-MALLOC)