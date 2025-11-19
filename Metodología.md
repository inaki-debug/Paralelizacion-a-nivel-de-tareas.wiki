1. Se escribieron las funciones `gray`, `blur1`, `inv_gray` y `inv_gray_hor` en un mismo archivo llamado `comb.h`
2. En otro archivo llamado `todos.h` se creó la función `all` la cual engloba las 4 funciones del anterior archivo. Esto hace que cuando se llame a la función `all` la cual como parámetros tiene el archivo de entrada y el nombre del archivo de salida, se le puedan aplicar las 4 funciones a la misma imágen y generar 4 de salida. 
3. En otro archivo llamado `para.c` el cual es el main, se llamó a la función de `all` para las 30 imágenes. 
4. Después de comprobar que hayan funcionado correctamente las funciones, se agregó la directva `#pragma omp parallel for` a los bucles for de cada función que hicieran el proceso de modificación de la imágen. 
5. Se definió el número de hilos en el archivo `comb.h` el cual fue de 50. 
6. En el archivo `para.c`se definió el mismo número de hilos con `omp_set_num_threads(NUM_THREADS)` para ser utilizados en la paralelización de las llamadas a la función `all`. 
7. Para paralelizar las llamadas a la función `all`, se utilizó `#pragma omp parallel` y `#pragma omp sections` para que cada llamada a la función sea una sección la cual pueda ser paralelizada. Es decir que tenemos 30 secciones ya que son 30 imágenes las que se van a procesar.
8. Se ejecuta el programa con `gcc para.c -fopenmp` y se mide el tiempo con `omp_get_wtime()`. 