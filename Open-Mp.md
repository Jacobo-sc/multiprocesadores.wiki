## ¿Qué es?
OpenMP es una API(Application Programming Interface) que permite facilitar la creación de programas en paralelo con memoria compartida. La creación de software cada vez requiere de una mejor optimización de los recursos disponibles en una computadora. 

OpenMP permite crear souluciones en fortran, c y c++, que les permiten beneficiarse de la arquitectura paralela de memoria compartida con el minimo de modificaciones sobre el código.

Un thread(hilo) es una entidad que es capaz de ejecutar de manera independiente un conjunto de instrucciones. OpenMP ejecuta programas con una colección de threads que colaboran entre sí. El sistema operativo crea un proceso para ejecutar un proframa: en este se asignarán algunos recursos para el proceso, incluyendo paginas de memoria y registros para almacenar los valores de los objetos.Si el programa es ejecutado por multiples hilos, estos compartiran los recursos, incluyendo la dirección de el proceso correspondiente. Cada hilo necesita de unos cuantos recursos de manera individual como lo son: un contador de programa y un espacio de memoria para almacenar las variabkes que son declaradas en el. 
> ![Multithreading](https://helloacm.com/wp-content/uploads/2017/01/openmp_multiple_threads_master.jpg)

En la imagen podemos observar la división de hilos en un modelo llamado cómo _**fork-join**_. El programa comineza con un hilo maestro, posteriormente se divide para dar paso a la ejecución en paralelo, finalemnte vuelve a unirse al final de la sección de paralelización.

## Uso de OpenMP en Linux/Ubunut

Lo primero que tenemos que hacer es preparar nuestro programa para aceptar paralelización.

![OpenMP en C](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/threads.png)

Se debe agregar la librería de OpenMP, en este caso se estará trabajando en lenguaje C, por lo que para incluirla es necesario la linea de instrucción _`#include "omp.h"`_.

Posterior a esto, la instrucción _`#pragma omp parallel`_ indica el comienzo de la paralelización de nuestro programa, todo lo que se ponga entre llaves despues de esta instrucción se ejecutará tantas veces como hilos se hayan pedido al sistema. 

### Pidiendo hilos al sistema y ejecutando programa

Una vez terminado nuestro programa llegó el momento de ejecutarlo, pero antes de esto es necesario especificar la cantidad de hilos ocupados por el programa.

Primero debemos movernos a la dirección de nuestro programa mediante el comando `cd` o bien abrir una terminal en la carpeta de nuestro archivo.

![](https://github.com/Jacobo-sc/multiprocesadores/blob/master/Imagenes/console_prueba.png)

Para ejecutar programas con OpenMP es necesario correr el comando _`gcc -fopenmp`_ seguido del nombre de nuestro archivo.c
Una vez compilado mediante _`gcc`_, debemos especificar el número de hilos mediante  _`export OMP_NUM_THREADS=4`_ y finalmente _`/a.out`_ para obtener la salida. 


[Código de la sección](https://github.com/Jacobo-sc/multiprocesadores/tree/master/OpenMP)

[Multiplicación de matríces](https://github.com/Jacobo-sc/multiprocesadores/wiki/Multiplicaci%C3%B3n-de-matrices-usando-m%C3%A9todos-'Unrolled'-y-'Unrolled-jam')
