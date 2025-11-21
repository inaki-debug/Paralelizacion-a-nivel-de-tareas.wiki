El objetivo de esta práctica fue implementar un sistema que pueda procesar varias imágenes de gran tamaño a la vez de manera paralela y autilizando la biblioteca OpenMP  en lenguaje C. 

### Imagnes de gran formato
Una imagen de gran formato es aquella que posee una resolución muy alta, es decir, una gran cantidad de pixeles. Esto implica archivos con muchos datos de color por lo que es de un tamaño considerable. En este proyecto se usaron imágenes de por lo menos 2000 pixeles de alto y ancho. 

Se crearon 4 funciones las cuales aplican distintas operaciones a la imágen de entrada:

### `gray`
Esta función convierte a la imágen RGB a escala de grises. Esto lo hace leyendo los datos de pixeles en un buffer y para cada pixel, calcula un único valor de intensidad de gris utilizando la fórmula de luminancia ponderada:
**pixel=0.21*R+0.72*G+0.07*B**
Asigna este nuevo valor del pixel al buffer de salida y este se verá en un tono de gris. 

### `inv_gray y inv_gray_hor`
Estas dos funciones hacen que la imágen sea invertida una con respecto a la vertical y otra con la horizontal. 
La inversión vertical se logra utilizando el índice invertido global `inv_i = npix - 1 - i` mientras que la inversión horizontal utiliza el índice de columna invertido `col_inv = ancho - 1 - col`. 

### `blur1`
Esta función aplica un efecto de desenfoque o blurring usando un filtro de media simple el cual su tamaño de máscara se le pasa como argumento (`mm`). 
Esta función itera sobre cada pixel en el cual se define una ventana o kernel de tamaño `mm`x`mm` alrededor de él. Suma los valores RGB de todos los pixeles dentro de esa ventana, cuenta cuantos pixeles hay, y se calcula el promedio de estos valores. Este resultado es el nuevo valor del pixel y cuando se aplican a todos, se logra este efecto. 

## Herramientas
Para este programa se utilizaron las siguientes herramientas:
1. Lenguaje C
2. OpenMP para paralelización
3. Imágenes de gran tamaño en formato BMP
4. Librerias estándar `<time.h>` y función `<omp_get_wtime>` para medir el tiempo de ejecución. 

## Librerias y malloc
Las librerías estándar como `<stdlib.h>` y `<stdio.h>` permiten reservar memoria dinámica usando `malloc`. Esta función solicita espacio en el heap del sistema operativo, devolviendo un apuntador a un bloque de memoria que el programa puede utilizar libremente. Después se debe liberar esa memoria con `free()` para evitar fugas. Fue importante para este proyecto debido a que los buffers para almacenar datos pueden ocupar varios megabytes. 
