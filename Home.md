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

### Diagrama de la arquitectura del sistema

El siguiente diagrama representa la integración de los componentes de hardware y software, así como el flujo de información entre los subsistemas que conforman la solución. 

![Arquitectura del sistema](https://github.com/chemsBurrow/TE2004B.501_Equipo2_Reto/blob/9891841add8ed769b41eb393f4f5bafda43fddeb/Captura%20de%20pantalla%202026-12-01%20003752.png?raw=true)

*Figura 1. Arquitectura general del sistema. Elaboración propia.*

---------

## Hardware y software utilizados

Para el desarrollo e implementación del proyecto se utilizaron los siguientes recursos tecnológicos:

### Hardware

| Componente | Función |
|---|---|
| UFACTORY Lite 6 | Brazo robótico de seis grados de libertad encargado de la manipulación y ensamblaje de las piezas. |
| Raspberry Pi 5 | Sistema embebido utilizado para la adquisición de imágenes mediante la cámara. |
| Cámara Logitech C270 | Captura de imágenes del tablero y las piezas del rompecabezas. |
| Computadora | Procesamiento de imágenes, ejecución de algoritmos y control del brazo robótico. |

### Software

| Herramienta | Función |
|---|---|
| MATLAB | Códigos de visión computacional y control robótico. |
| Python | Lenguaje de programación donde se realiza el entorno de ejecución para la comunicación con el brazo robótico. |
| ThingSpeak | Plataforma IoT utilizada para el almacenamiento y transferencia de coordenadas y ángulos de rotación. |

--------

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