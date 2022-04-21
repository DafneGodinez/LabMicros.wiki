# Practica 3

## Sensor de proximidad

Profesor: Emmanuel Torres Rios

## Integrantes:

-Moisés Miles Barajas A01730779

-Dafne Valeria Godínez Madrigal A01732907

-Francisco Martínez López A01731560

## Objetivo:

Hacer uso de puertos, interrupciones y timers para el desarrollo de aplicaciones de mayor complejidad donde los tiempos de respuesta son 
cruciales.

## Material:

-Protoboard

-Arduino nano

-Sensor ultrasónico HC-SR04

-LCD

## Diagrama:

![Lab Micros-5](https://user-images.githubusercontent.com/100607631/164517099-59cc0754-414f-4dd2-af41-ebc9daa512e8.jpg)


## Modelo físico:

![IMG_6741](https://user-images.githubusercontent.com/100607631/164511953-810d64f3-68ab-4f11-91db-d1d706258013.jpg)

## Preguntas y resultados 

1. ¿Cómo implementaste la detección del pulso generado por el sensor y cómo lo mediste?

Para generar el pulso, encendimos el pin que correspondía al trigger y le pasamos un delay de 10us, para leerlo utilizamos el 
timer1 y su interrupción para que medir el tiempo en qué tardaba y luego usar ese tiempo con la fórmula y obtener la distancia 

2. Menciona algún otro problema presentado y la forma de solucionarlo

Al principio tuvimos un poco de dificultad en cómo utilizar las interrupciones con el timer, pero al final lo pudimos resolver cambiando el prescaler que teníamos y dejando la frecuencia en 16 MHz 

## Video de evidencia: 

https://youtube.com/shorts/7d7P93oLFss?feature=share
