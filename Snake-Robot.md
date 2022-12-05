# Introducción

Nuestro proyecto consiste en un robot articulado con forma de serpiente. Este robot se mueve de forma análoga a este tipo de animales, usando un conjunto de servo-motores sincronizados.

Este robot versátil que será capaz de deslizarse por el suelo, está hecho con piezas estándar diseñadas primero en Inkscape en 2D, exportadas en FreeCAD para ser hechas en 3D y así poder imprimirlas en cualquier impresora 3D con filamentos de material termoplástico el cual sale derretido del extrusor durante la impresión y después se va endureciendo a medida que se va enfriando.

Esta serpiente contiene 6 segmentos accionados por servomotores y unidos por una única pieza diseñada en FreeCAD que será resultado de la 
unión de diferentes piezas independientes que se acoplarán a distintas partes del servo.

Estos servos están controlados por un Arduino Nano  que estará colocado en la cabeza de la serpiente que será el último servo, alimentados por una pequeña batería.

![](https://github.com/Blancasr/Mecatronica-Proyecto/blob/main/images/diagrama_gusano.png)


# Procesado de código

Cuando empezamos a debatir el diseño, se plantearon las opciones de usar la placa Raspberry Pi 4 o la opción de usar una placa arduino para comandar las órdenes de la serpiente. Dentro de la opción de arduino también diferenciamos la posibilidad de usar una placa arduino uno o comprar una más pequeña para que el diseño fusese más ligero como podría ser la placa Arduino Nano

La razón por la que hemos decicido usar un Arduino en lugar de una Raspberry Pi es que la primera ejecuta inmediatamente la tarea para la que la hemos programado y con una simple batería podremos cargar nuestro programa y ejecutarlo en cualquier sitio, mientras que la segunda requiere de un sistema operativo completo para poder utilizarla de una u otra manera, por lo que su inicio es un poco más lento. 

Esto tiene una repercusión directa en los proyectos de electrónica. Tareas que pueden realizarse simplemente añadiendo unas líneas de código
como hacer que un LED se encienda es muy sencillo en Arduino, en cambio, para hacer lo mismo en una Raspberry Pi hay que descargar e instalar las librerías para controlar los puertos donde lo vayas a conectar, compilar el programa y ejecutarlo.

También al disponer de micro servos hay que tener en cuenta el tamaño ya que con mucho peso no podrán ser capaces de desplazarse de 
manera óptima, por lo que usar un Arduino Nano es la mejor opción en este aspecto debido a su pequeño tamaño en comparación con una
Raspberry Pi o una Arduino Uno. 

![](https://github.com/Blancasr/Mecatronica-Proyecto/blob/main/images/raspberry_vs_arduino.png)

# Estructura 

## Prototipo inicial

Para empezar a construir el modelo del robot, primero hacemos un pequeño prototipo de lo que será finalmente, uniendo
las aspas de los servos consecutivamente al principio con diferentes materiales como clips y celo en el que posteriormente irán 
situadas las piezas en 3D diseñadas en FreeCAD.

![](https://github.com/Blancasr/Mecatronica-Proyecto/blob/main/images/prototipo_inicial.jpeg)

## Pieza base

El robot estará formado por piezas unidas a los diferentes servos pero siendo a la vez una única pieza para todos.
Para que pueda desplazarse sin ningún problema, una opción sería hacer una base con forma de esfera, de tal manera que
se vaya deslizando por el suelo y quede mejor estéticamente. 

![](https://github.com/Blancasr/Mecatronica-Proyecto/blob/main/images/base.png)

## Pieza agarre

Cada pieza irá enganchada a cada uno de los servos con un agarre que se adapte al servo que estemos usando con sus respectivas [medidas](https://github.com/Blancasr/Mecatronica-Proyecto/blob/main/images/medidas_base_agarre.png) y con un saliente
para no interferir en la salida de cada cable que salen de los servos.

![](https://github.com/Blancasr/Mecatronica-Proyecto/blob/main/images/base_con_agarre.png)

En las siguientes [medidas](https://github.com/Blancasr/Mecatronica-Proyecto/blob/main/images/diagrama_base.png) utilizadas se puede observar como el servo encajaría perfectamente en el agarre que irá unido a la base, y tienen que ser consistentes 
con lo que pueden soportar los servos, ya que en este caso se están dando uso a los micros y no se puede exceder mucho en el tamaño.

## Cavidad pieza

Para que la pieza no interfiera en el movimiento de cada uno de los servos, es necesario hacer un hueco en la misma para que 
no roce con con nada a la hora de desplazarse nuestro robot:

![](https://github.com/Blancasr/Mecatronica-Proyecto/blob/main/images/base_hueco.png)

## Pieza aspa

Una vez ya tenemos la pieza que va conectada al servo, es necesario diseñar otra pieza que vaya conectada al aspa del siguiente servo
para que posteriormente se puedan unir ambas y conseguir un movimiento lineal y simultáneo entre todos los servos. En este caso las 
medidas dependerán del servo que estemos usando, ya que las aspas de cada modelo son distintas.

![](https://github.com/Blancasr/Mecatronica-Proyecto/blob/main/images/pieza_aspa.png)

## Pieza intermedia final

Por último, necesitamos la pieza conectora de la que hablábamos antes entre la pieza base con el agarre al servo y la pieza conectada al aspa del siguiente servo. La manera más sencilla de hacer esto sería diseñar una pequeña rampa que una ambas piezas y no interfiera en
el movimiento final del robot. 
![](https://github.com/Blancasr/Mecatronica-Proyecto/blob/main/images/pieza_final_back.png)
![](https://github.com/Blancasr/Mecatronica-Proyecto/blob/main/images/pieza_final_front.png)

Las medidas usadas para esta pieza son las siguientes 
![](https://github.com/Blancasr/Mecatronica-Proyecto/blob/main/piezas/2D/boceto_agarre.svg).

## Pieza frontal

Por otro lado se necesitará una estructura que sujete la placa. Para que este eslavón tenga también movilidad lo dotaremos tambien de una base cilíndrica para que pueda rotar y así ser un elemento más de movimiento, ya que esta estará conectada al primer servo-motor.Por tanto, y para cumplir todos estos requisitos la pieza diseñada tendrá la forma:

<imagen pieza_frontal>

## Diseño completo de la estructura

Finalmente llega el momento de conectar todas nuestras piezas. En nuestra implementación utilizamos 5 servomotores , por lo que necesitaremos  4 piezas intermedias, 1 pieza final de cola con la estructura de Pieza agarre y una pieza frontal que sujete la placa. La solución de piezas final sera:

<imagen gusanillo>






