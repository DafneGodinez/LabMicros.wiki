#  Práctica 2  

# Contador con velocidad variable 
 
Profesor: Emmanuel Torres Rios

# Integrantes:

-Moisés Miles Barajas A01730779

-Dafne Valeria Godínez Madrigal A01732907

-Francisco Martínez López A01731560

# Objetivo: 

Familiarizarse con el uso y programación de delays para generar retrasos en la programación de algún sistema

# Material:

-Protoboard 

-Arduino nano

-5 leds 

-9 resistencias de 330 ohms

-Display de 7 segmentos 

-2 push buttons 

# Diagrama: 

![Lab Micros-2](https://user-images.githubusercontent.com/100607631/157729596-deb7d8fd-35e1-4120-8008-85827ca8590a.jpg)

# Evidencia en el oscilador:

# 0.1 seg 

![IMG_6198](https://user-images.githubusercontent.com/100607631/157730642-6040c003-fafa-45e9-af8a-341a2cde9f3a.jpg)

# 0.5 seg 

![IMG_6197](https://user-images.githubusercontent.com/100607631/157729953-eb4c5691-79ee-475b-b868-e41fa4956bc6.PNG)

# 1 seg 

![IMG_6201](https://user-images.githubusercontent.com/100607631/157731238-a7fac259-897e-4bb4-9e67-7afef7efc9ed.jpg)


# 5 seg 

![IMG_6199](https://user-images.githubusercontent.com/100607631/157730882-3b23a187-1402-401b-aac7-6d0dde7fecc8.jpg)


# 10 seg 

![IMG_6200](https://user-images.githubusercontent.com/100607631/157731048-db42edac-7a3a-48d1-a01c-5558e16d8458.jpg)


# Preguntas y resultados:

- ¿Generaste los retrasos de manera individual?¿Qué harías si tuvieras que hacer 100 diferentes retrasos?

Los retrasos se generaron de manera individual para cada velocidad.
Si se quisiera generar más retrasos, solo los tendríamos que agregar de manera secuencial, desde el más lento al más rápido o viceversa. Todo esto empezando con un call a uno de los extremos y desde ese punto se llamarían los demás retrasos haciendo una comparación (cp) y un branch (brne) al siguiente hasta terminar y comenzar de nuevo.

- Menciona algún otro problema presentado y la forma de solucionarlo 

Al principio hubo un poco de confusión al conectar los push buttons, pero fuera de eso no se presentaron más problemas significativos.


# Modelo físico:

![IMG_6203](https://user-images.githubusercontent.com/100607631/157731732-445fd686-2ca2-417c-82db-c69b2f8f2c4a.jpg)

![IMG_6202](https://user-images.githubusercontent.com/100607631/157731746-a720119b-fef7-4ace-aaae-83f92ba028d7.jpg)

# Link del video:

https://youtu.be/Eg259VARImA


