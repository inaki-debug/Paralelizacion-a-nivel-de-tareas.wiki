Se lograron procesar las 30 imágenes correctamente con 50 hilos y 57 del valor del kernel para la función `blur1`. El procesamiento en paralelo hizo que se redujera el tiempo total de ejecución, haciendo que las funciones que requerían menos poder computacional se ejecutaran al instante además que las que toman más recursos, sea mucho más rápido su proceso. 

Las imágenes mantuvieron su integridad del formato BMP ya que no hay pérdidas de pixeles ni hay imágenes que se observaran fuera de lo común. 

Para lograr este objetivo, se utilizó un equipo con las siguientes características:
* CPU AMD Ryzen 5 5000 series
* 8 Gb de RAM
* Sistema Operativo Linux 
* GPU Nvidia Geforce GTX 1050
* Arquitectura de 64 bits

Se logró un tiempo de ejecución de `411.6398` segundos. 

Se utilizaron 50 hilos debido a que no habia mucha diferencia si se agregaban más. Si eran menores a 50, el tiempo de ejecución si era más lento, por lo que se encontró que lo óptimo fue esa cantidad. 
<img width="351" height="32" alt="imagen" src="https://github.com/user-attachments/assets/2579fc3f-3bb2-4b43-81e9-530f0fff466d" />

## Imágenes de ejemplo
### Original
<img width="1406" height="853" alt="imagen" src="https://github.com/user-attachments/assets/4176c13d-3ec3-4514-b50f-4069783ae75f" />

### `gray`
<img width="1406" height="853" alt="imagen" src="https://github.com/user-attachments/assets/3839a1d3-4e88-429b-b08d-aad14459caee" />

### `inv_gray`
<img width="1406" height="853" alt="imagen" src="https://github.com/user-attachments/assets/88f2c72e-5625-40da-aea6-d080908b4158" />

### `inv_gray_hor`
<img width="1406" height="853" alt="imagen" src="https://github.com/user-attachments/assets/c451afb2-d456-414d-895d-3ec5ee0b96fe" />

### `blur1`
<img width="1406" height="853" alt="imagen" src="https://github.com/user-attachments/assets/0ebbebc0-703c-4c34-a417-bce78c668418" />




