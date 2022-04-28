# Notas Musicales 

Profesor: Emmanuel Torres Rios

## Integrantes:

-Moisés Miles Barajas A01730779

-Dafne Valeria Godínez Madrigal A01732907

-Francisco Martínez López A01731560

## Objetivo:

El estudiante implementará un sistema basado en microcontrolador y desarrollado con el compilador XC8. El sistema permitirá instrumentar
 una bocina o audífonos para reproducir al menos 3 melodías.

## Material:

-Protoboard

-Arduino nano

-Push Botton

-Buzzer

-Potenciómetro para modular la intensidad del sonido 

## Diagrama:

![Lab Micros-7](https://user-images.githubusercontent.com/100607631/165805091-7bebdd7f-88ad-469d-a6a7-437e181fa484.jpg)

## Modelo físico:

![IMG_046397C94C73-1](https://user-images.githubusercontent.com/100607631/165805478-09ae3a20-6f51-4092-ac55-34caa7c6d9a0.jpeg)

## Preguntas y resultados

1. ¿Cómo se define la frecuencia base que genera el timer?

No utilizamos prescaler, su valor quedó en 1. Definimos un timeout de 10us en el timer0

2. ¿Cuántos timer hicieron falta para una buena reproducción de la melodía?

En nuestro caso, solo usamos un timer, que fue el 0, pero para mayor exactitud de las frecuencias en cada nota y que sonara un poco mejor,
se pudo haber optado por usar un timeout de 1us

3. Menciona algún otro problema presentado y la forma de solucionarlo

Al momento de declarar las pausas para cada nota había problemas con el método ISR del timer0, se solucionó al crear un método fuera del ISR para controlar los delays. 

## Video de evidencia:

https://youtu.be/lgP2Da77QRc