El manejo de imágenes BMP en C requiere ciertas técnicas para su optimización. Muchos de los procesos manejan cantidades grandes de memoria que pueden llegar a saturar si no se maneja de manera adecuada. 

Para comenzar el manejo de este tipo de archivos es necesario conocer un poco de ellos. En la siguiente tabla se muestra la estructura de la cabecera de un archivo BMP: 

![Estructura BMP](https://docplayer.es/docs-images/59/44044538/images/4-1.png)

La cabecera cuenta con 54 bytes que nos ofrecen la información necesaria sobre nuestra imagen, las cuales nos serán de utilidad en nuestros métodos de optimización. 

La siguiente imagen será la utilizada para estás pruebas: 

![](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/sample.bmp)

## Imágen a grises

Para lograr esta tarea es necesario primero copiar la cabecera de la imagen de entrada a la imagen de salida. El comando `fgetc()` nos ayuda a obtener bytes de nuestra imagen en formado de caracteres, mientras que el comando `fputc()` nos ayuda insertar caracteres en una imagen. 

![](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/imagen_gris.png)

Con las funciones antes mencionadas podemos obtener los bytes de nuestra imagen de entrada en grupos de 3, esto debido a que al tratarse de una imagen a color, esta contiene 3 bytes por cada pixel, **R, G** y **B**. Una vez obtenidos estos 3 bytes, se realiza un calculo que involucra a los 3 para obtener su equivalente en escala de grises, de tal forma que el resultado es el siguiente: 

![](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/sample_gris_normal.bmp)

La imagen puede mostrarse distorsionada, esto es debido a un error en el tamaño del ancho de la imagen, se debe considerar que según las especificaciones de una imagen en formato BMP el tamaño de una fila debe ser un múltiplo de 8, lo cual no ocurre en este caso, lo que provoca un efecto de distorsión 

## Imagen a grises usando memoria dinámica

Al momento de almacenar nuestras variables de programa es posible hacerlo de dos maneras distintas: estática y dinámica. 

La diferencia esta en que la memoria estática, como su nombre lo indica, no es posible re-dimensionar, se ancla a una posición especifica durante su ciclo de vida. La memoria dinámica por otro lado, es fácil de re-dimensionar e incluso liberar cuando ya no se esta usando. 

Las ventajas de usar memoria dinámica son muchas, pero se puede destacar la liberación de la pila principal de ejecución de programa con el fin de no sobrecargar el programa y causar problemas en el computador, ademas de que se puede ajustar de acuerdo a las necesidades. 

Para solicitar memoria dinámica se encuentra la función **`malloc`** la cual nos permite reservar un bloque de memoria con un tamaño especificado por el usuario, esta función regresa un apuntador a la dirección de memoria dónde comienza nuestro bloque. 

`ptr = (cast-type*) malloc(byte-size)`

En nuestro caso, el tipo de dato es **`unsigned char`** y el tamaño se calculó de manera manual mediante un ciclo `while` que tenía como límite el fin de archivo. 

![](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/imagen_gris_31.png)
![](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/imagen_gris_32.png)

De esta manera, con el manejo de la imagen con memoria dinámica es posible controlar la cabecera para conocer el ancho y alto de la imagen y eliminar este error de distorsión. El manejo de apuntadores a los bloques dinámicos de memoria evita que el programa llegue a agotar sus recursos. 
![](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/sample_gris.bmp)

[Código de la sección](https://github.com/Jacobo-sc/multiprocesadores/tree/master/Imagen_a_gris)