# Sistema robótico para el ensamblaje autónomo

Bienvenido a la documentación oficial del proyecto final del bloque Diseño de Sistemas Embebidos Avanzados. El reto consiste en integrar sistemas embebidos y visión computacional para resolver una problemática de manera autónoma mediante un brazo robótico UFACTORY Lite 6 y una Raspberry Pi 5.

En este caso, el equipo decidió abordar la resolución de un rompecabezas de siete piezas con forma de estegosaurio, diseñado para niños de cuatro años, utilizando MATLAB para el procesamiento de imágenes y ThingSpeak para la comunicación de datos.

---------

## Arquitectura del proyecto 

El desarrollo de la solución consta de dos elementos principales que trabajan en conjunto: 

1. **Movimiento del Brazo ('MATLAB' + 'xArm Python SDK'):**
   * Encargado de controlar las mecánicas del brazo. 
   * Entre estas se encuentran: aproximación, agarre, traslado, rotación y locación. 

2. **Visión computacional y comunicación ('Raspberry Pi 5' + 'MATLAB' + 'ThingSpeak'):**
   * Encargado del procesamiento de imágenes, identificación de las piezas, cálculo de coordenadas y el ángulo de rotación. 
   * Transmisión de datos para el control del brazo robótico. 

---------

## Índice de la Wiki

* **[Home](Home)** — Visión general y arquitectura del proyecto.
* **[Control y movimiento del brazo robótico](Control-y-movimiento-del-brazo-robótico)** — Librerías, algoritmo de control y secuencia de movimientos para el ensamblaje de las piezas. *(Próximamente)*
* **[Visión computacional y comunicación](Visión-computacional-y-comunicación)** — Procesamiento de imágenes, algoritmo de resolución del rompecabezas y comunicación de datos mediante ThingSpeak. *(Próximamente)*
* **[Resultados y conclusiones](Resultados-y-Conclusiones)** — Pruebas de funcionamiento, resultados obtenidos, limitaciones y oportunidades de mejora. *(Próximamente)*

---------

## Equipo de Desarrollo

* **[Juliana López Carbonell - A01739515]**
* **[Santiago Alejandro Muradáz Ramírez - A01739610]** 
* **[Adolfo Rodríguez Rodriguez - A01739189]** 

**Materia:** [Diseño de sistemas embebidos avanzados (Gpo 501)]  
**Repositorio:** 