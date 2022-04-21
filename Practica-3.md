Practica 3

Sensor de proximidad

Profesor: Emmanuel Torres Rios

Integrantes:

-Moisés Miles Barajas A01730779

-Dafne Valeria Godínez Madrigal A01732907

-Francisco Martínez López A01731560

Objetivo:

Hacer uso de puertos, interrupciones y timers para el desarrollo de aplicaciones de mayor complejidad donde los tiempos de respuesta son 
cruciales.

Material:

-Protoboard

-Arduino nano

-Sensor ultrasónico HC-SR04

-LCD

Diagrama:

Modelo físico:

Preguntas y resultados 

1. ¿Cómo implementaste la detección del pulso generado por el sensor y cómo lo mediste?

Para detectar el pulso, encendimos el pin que correspondía al trigger y le pasamos un delay de 10us, para leer ese pulso utilizamos el 
timer1 y su interrupción para que medir el tiempo en qué tardaba.

2. Menciona algún otro problema presentado y la forma de solucionarlo

Al principio tuvimos un poco de dificultad para utilizar las interrupciones con el timer, pero al final lo pudimos resolver cambiando el prescaler que teníamos y dejando la frecuencia en 16 MHz 
