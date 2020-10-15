## ¿Qué es?
OpenMP es una API(Application Programming Interface) que permite facilitar la creación de programas en paralelo con memoria compartida. La creación de software cada vez requiere de una mejor optimización de los recursos disponibles en una computadora. 

OpenMP permite crear souluciones en fortran, c y c++, que les permiten beneficiarse de la arquitectura paralela de memoria compartida con el minimo de modificaciones sobre el código.

Un thread(hilo) es una entidad que es capaz de ejecutar de manera independiente un conjunto de instrucciones. OpenMP ejecuta programas con una colección de threads que colaboran entre sí. El sistema operativo crea un proceso para ejecutar un proframa: en este se asignarán algunos recursos para el proceso, incluyendo paginas de memoria y registros para almacenar los valores de los objetos.Si el programa es ejecutado por multiples hilos, estos compartiran los recursos, incluyendo la dirección de el proceso correspondiente. Cada hilo necesita de unos cuantos recursos de manera individual como lo son: un contador de programa y un espacio de memoria para almacenar las variabkes que son declaradas en el. 
> ![Multithreading](https://helloacm.com/wp-content/uploads/2017/01/openmp_multiple_threads_master.jpg)

En la imagen podemos observar la división de hilos en un modelo llamado cómo _fork-join_. El programa comineza con un hilo maestro, posteriormente se divide para dar paso a la ejecución en paralelo, finalemnte vuelve a unirse al final de la sección de paralelización.

## Uso de OpenMP en Linux/Ubunut

Lo primero que tenemos que hacer es preparar nuestro programa para aceptar paralelización

[Multiplicación](https://github.com/Jacobo-sc/multiprocesadores/wiki/Multiplicaci%C3%B3n-de-matrices-usando-m%C3%A9todos-'Unrolled'-y-'Unrolled-jam')
