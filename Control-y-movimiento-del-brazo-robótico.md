El subsistema de control se encarga de ejecutar los movimientos del brazo robótico UFACTORY Lite 6 para el ensamblaje del rompecabezas. A partir de las coordenadas y los ángulos de rotación recibidos mediante ThingSpeak, el brazo realiza una secuencia de movimientos para sujetar, trasladar, rotar y colocar cada pieza.

## Herramientas y librerías utilizadas

| Herramienta | Función |
|---|---|
| MATLAB | Ejecución del algoritmo de control. |
| Python | Comunicación entre MATLAB y el SDK del robot. |
| xArm Python SDK | Configuración y control de los movimientos del brazo robótico. |
| ThingSpeak REST API | Recepción de coordenadas y ángulos de rotación. |

## Algoritmo de control

El código `brazo.m` se divide en cinco etapas principales:

### 1. Configuración inicial

- Configuración del canal de ThingSpeak.
- Inicialización del entorno de Python.
- Conexión con el brazo robótico mediante su dirección IP.
- Habilitación del movimiento del robot.
- Definición de las alturas de operación.

### 2. Recepción de datos

Se recupera el lote de coordenadas y ángulos almacenado en ThingSpeak mediante la función `webread()`. El programa permite utilizar el último lote disponible o esperar la publicación de uno nuevo.

### 3. Decodificación de coordenadas

Los datos recibidos se convierten en vectores numéricos que contienen las coordenadas de origen, destino y el ángulo de rotación correspondiente a cada pieza.

### 4. Secuencia de movimientos

Para cada pieza del rompecabezas, el brazo ejecuta la siguiente secuencia:

1. Aproximación a las coordenadas de origen.
2. Descenso y agarre de la pieza.
3. Elevación hasta la altura de traslado.
4. Traslado hacia las coordenadas de destino.
5. Rotación relativa de la sexta articulación (J6).
6. Descenso y liberación de la pieza.
7. Elevación del brazo.
8. Restauración de la orientación de J6.

Esta secuencia se repite hasta colocar todas las piezas del lote recibido.

### 5. Finalización

El brazo regresa a una posición de reposo preestablecida y se finaliza la conexión con el robot. 

Se adjunta link de video demostrativo de como opera la solución final. 
https://youtu.be/lPwCSijJIGM

## Parámetros de movimiento

| Parámetro | Valor |
|---|---|
| Altura de traslado | 150 mm |
| Altura de agarre y colocación | 83 mm |
| Roll inicial | 180° |
| Pitch inicial | 0° |
| Yaw inicial | 0° |
| Articulación utilizada para la rotación | J6 |

## Código fuente

El algoritmo de control se encuentra implementado en el archivo `brazo.m`, disponible en el repositorio del proyecto.