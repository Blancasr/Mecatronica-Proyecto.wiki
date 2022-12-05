## Procesado de código

Cuando empezamos a debatir el diseño, se plantearon las opciones de usar la placa Raspberry Pi 4 o la opción de usar una placa arduino para comandar las órdenes de la serpiente. Dentro de la opción de arduino también diferenciamos la posibilidad de usar una placa arduino uno o comprar una más pequeña para que el diseño fusese más ligero como podría ser la placa Arduino Nano

La razón por la que hemos decicido usar un Arduino en lugar de una Raspberry Pi es que la primera ejecuta inmediatamente la tarea para la que la hemos programado y con una simple batería podremos cargar nuestro programa y ejecutarlo en cualquier sitio, mientras que la segunda requiere de un sistema operativo completo para poder utilizarla de una u otra manera, por lo que su inicio es un poco más lento. 

Esto tiene una repercusión directa en los proyectos de electrónica. Tareas que pueden realizarse simplemente añadiendo unas líneas de código
como hacer que un LED se encienda es muy sencillo en Arduino, en cambio, para hacer lo mismo en una Raspberry Pi hay que descargar e instalar las librerías para controlar los puertos donde lo vayas a conectar, compilar el programa y ejecutarlo.

También al disponer de micro servos hay que tener en cuenta el tamaño ya que con mucho peso no podrán ser capaces de desplazarse de 
manera óptima, por lo que usar un Arduino Nano es la mejor opción en este aspecto debido a su pequeño tamaño en comparación con una
Raspberry Pi o una Arduino Uno. 

![](https://github.com/Blancasr/Mecatronica-Proyecto/blob/main/images/raspberry_vs_arduino.png)
