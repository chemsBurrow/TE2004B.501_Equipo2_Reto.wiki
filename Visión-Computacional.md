# Visión computacional y Comunicación

Este subsistema se encarga de identificar las piezas del rompecabezas mediante técnicas de visión computacional y determinar las coordenadas y ángulos de rotación necesarios para su ensamblaje.

Se utiliza una cámara Logitech C270 conectada a una Raspberry Pi 5 para la adquisición de imágenes, MATLAB para su procesamiento y ThingSpeak para la transferencia de datos al subsistema de control robótico.

## Herramientas y librerías utilizadas

| Herramienta | Función |
|---|---|
| MATLAB | Desarrollo del algoritmo de visión computacional. |
| Image Processing Toolbox | Procesamiento de imágenes y transformaciones geométricas. |
| MATLAB Support Package for Raspberry Pi Hardware | Conexión con la Raspberry Pi 5 y adquisición de imágenes. |
| ThingSpeak REST API | Envío de coordenadas y ángulos de rotación. |

## Algoritmo de visión computacional

### 1. Configuración inicial

- Conexión con la Raspberry Pi 5 y la cámara.
- Configuración del canal de ThingSpeak.
- Definición de la secuencia de colores para la detección de piezas.

### 2. Captura de imágenes

Se adquiere una imagen del tablero con las piezas desordenadas y se carga una imagen de referencia del rompecabezas resuelto (`solved_dino.jpg`).

Ambas imágenes se preparan para su posterior procesamiento y comparación.

### 3. Detección y calibración del tablero

- Detección de las cuatro esquinas del tablero mediante umbrales HSV.
- Corrección de las variaciones de iluminación mediante la calibración de blancos.
- Generación de una nube de puntos sobre el tablero de 10 × 10 cuadros como referencia espacial.
- Cálculo de homografías para transformar las coordenadas de la imagen, expresadas en píxeles, al sistema de coordenadas del robot, expresado en milímetros.

### 4. Detección de piezas

Las piezas se identifican mediante la segmentación de colores en el espacio HSV (Hue, Saturation, Value).

Se utilizan operaciones morfológicas, como erosión y dilatación, para eliminar ruido y mejorar la detección cuando corresponde.

Para cada pieza se obtiene:

- Área.
- Máscara binaria.
- Punto de agarre a partir de la muesca blanca o del centroide.
- Coordenadas de origen y destino.


### 5. Cálculo del ángulo de rotación

Se compara la silueta de cada pieza detectada con su correspondiente silueta en la imagen de referencia.

El algoritmo evalúa rotaciones en incrementos de 2° y utiliza la métrica IoU (Intersection over Union) para determinar el ángulo que genera la mayor coincidencia entre ambas siluetas.

## Comunicación mediante ThingSpeak

Una vez obtenidas las coordenadas y los ángulos de rotación, los datos se agrupan en un lote y se envían a ThingSpeak mediante la función `webwrite()`.

La información se distribuye en seis campos:

| Campo | Variable | Descripción |
|---|---|---|
| Field 1 | `job_id` | Identificador del lote. |
| Field 2 | `xs_orig` | Coordenadas X de origen (mm). |
| Field 3 | `ys_orig` | Coordenadas Y de origen (mm). |
| Field 4 | `xs_dest` | Coordenadas X de destino (mm). |
| Field 5 | `ys_dest` | Coordenadas Y de destino (mm). |
| Field 6 | `giros` | Ángulos de rotación (°). |

ThingSpeak funciona como intermediario entre los dos subsistemas, permitiendo que el código de control del brazo recupere los datos generados por el algoritmo de visión computacional.

## Diagrama de flujo

El siguiente diagrama representa las etapas de adquisición, procesamiento de imágenes, cálculo de coordenadas y transmisión de datos.

Falta el diagrama de flujo

## Código fuente

El algoritmo de visión computacional y comunicación se encuentra implementado en el archivo `rasp.m`, disponible en el repositorio del proyecto.