# Práctica 5 - Laser Mapping
El objetivo de esta práctica es desarrollar un algoritmo de navegación que permita a un robot explorar de forma autónoma un entorno de almacén y generar al mismo tiempo un mapa preciso de la zona utilizando datos del sensor LIDAR.

He usado la documentación de Unibotics para la práctica: https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/laser_mapping

## Descripción

### Mapeado mediante grid de ocupación

Se ha implementado un algoritmo de mapeado con pose conocida basado en una rejilla probabilística representada en *log-odds* (evidencias). La rejilla tiene unas dimensiones fijas de 970 filas por 1500 columnas con una resolución de 0,05 metros por píxel, y las coordenadas del mundo se proyectan a píxeles mediante `WebGUI.poseToMap(x, y, yaw)`.

Para combinar la información sensorial siguiendo la regla de Bayes de forma aditiva, he definido un modelo inverso del sensor con una probabilidad de ocupación de `0.75` para la celda donde impacta el haz (`LOG_OCC`) y de `0.35` para las celdas atravesadas por el rayo (`LOG_FREE`). Dado que el sensor láser tiene una apertura angular muy reducida, la geometría axial resulta una aproximación adecuada; por ello cada medida se modela como un rayo unidimensional trazado con el algoritmo de Bresenham.

El proceso de actualización del mapa (`update_map`) sigue estos pasos en cada ciclo:

1. Se obtienen la pose estimada por odometría (`HAL.getOdom`) y las 360 lecturas del sensor láser (`HAL.getLaserData`).
2. Se recorren los haces muestreando cada 4 grados (90 rayos por iteración) y se descartan las distancias fuera del rango válido (menores de 0,1 m o mayores de 15 m).
3. Cada medida válida se transforma a coordenadas globales y después a coordenadas de píxel para trazar la recta entre el robot y el obstáculo mediante Bresenham.
4. Las celdas intermedias del rayo suman evidencia de espacio libre (`LOG_FREE`) y la celda final suma evidencia de obstáculo (`LOG_OCC`).
5. El valor acumulado en cada celda se satura en el intervalo `[-10.0, 10.0]` mediante `np.clip` para evitar tanto desbordamientos numéricos como una inercia probabilística excesiva.

Para la representación visual (`render`), los valores en *log-odds* se convierten de nuevo a probabilidad mediante la función sigmoide y se escalan a una imagen en escala de grises de 8 bits invertida que se envía a `WebGUI.setUserMap`. De este modo, las zonas libres se muestran en blanco, los obstáculos en negro y las áreas no exploradas en gris intermedio.

### Navegación y exploración mediante máquina de estados

La exploración del entorno se gestiona mediante una máquina de estados finitos (`control_logic`) con tres estados:

* `FORWARD`: el robot supervisa un sector frontal estrecho formado por 10 lecturas centradas en el frente del láser, filtrando valores fuera del rango entre 0,1 y 20 metros. Mientras la distancia mínima frontal supere el umbral de seguridad de 1,7 metros, avanza en línea recta a velocidad constante (`0.7 m/s`). Al detectar un obstáculo más cerca, detiene tanto la velocidad lineal como la angular y pasa al estado de decisión.
* `DECIDE`: se evalúa qué dirección ofrece más espacio libre para determinar el giro necesario (90 grados a la izquierda, 90 grados a la derecha o 180 grados) y se calcula el ángulo objetivo exacto antes de pasar al estado de giro.
* `TURN`: el robot gira sobre su propio eje manteniendo la velocidad lineal a cero para no describir arcos. El giro se controla mediante un controlador proporcional (`KP_TURN = 2.5`) sobre el error angular normalizado, saturando la velocidad angular a `±0.4 rad/s`. Cuando el error es inferior a `0.02 rad`, se detiene la rotación y se vuelve al estado `FORWARD`.

### Rayos virtuales y decisiones de giro

Para decidir hacia qué lado girar cuando aparece un obstáculo frontal, he implementado un mecanismo de rayos virtuales (`virtual_ray_cast`) que consulta directamente el mapa de ocupación que se está construyendo. Desde la posición actual del robot se lanzan dos rayos virtuales de hasta 3 metros de alcance a izquierda (`+90°`) y derecha (`-90°`), contabilizando las celdas libres hasta alcanzar el límite del mapa o una celda cuya evidencia supere el umbral de ocupación (`OCCUPIED_THRESHOLD`, equivalente a una probabilidad de `0.8`).

En `pick_turn_side` se comparan ambas distancias libres y se selecciona el lado más despejado. Si ninguno de los dos lados supera un mínimo viable de 0,5 metros, el sistema interpreta que se encuentra en un callejón sin salida y ordena un giro de 180 grados. A continuación, `get_cardinal_target` redondea el ángulo resultante al múltiplo de 90 grados más cercano para mantener trayectorias ortogonales y alineadas con la estructura de la nave.

### Integración del mapa con la navegación

El mapa de ocupación y el módulo de exploración trabajan de forma acoplada en tiempo real. El mapa no actúa únicamente como salida visual, sino que retroalimenta la navegación al servir de soporte para los rayos virtuales en la toma de decisiones de giro. Con esta arquitectura se logra explorar el entorno de manera autónoma sin planificación global previa, construyendo progresivamente una representación consistente a partir de las medidas del láser y la odometría.

### Bucle principal del sistema

El bucle de control principal está regulado por `Frequency.tick()` y ejecuta secuencialmente cuatro tareas en cada iteración:

1. Lectura de la odometría y de los datos del sensor láser (`update_pose`).
2. Actualización probabilística de la rejilla de ocupación (`update_map`).
3. Ejecución de la máquina de estados y envío de consignas de velocidad lineal y angular (`control_logic`).
4. Conversión del mapa a escala de grises y envío a la interfaz gráfica (`render`).

## Problemas encontrados y soluciones

Durante el desarrollo de la práctica aparecieron varios problemas que condicionaron el diseño final:

* **Inercia probabilística excesiva:** Al actualizar el mapa en cada iteración del bucle principal, las celdas observadas repetidamente acumulaban valores muy altos o muy bajos de *log-odds*. Esto provocaba que un falso positivo puntual o una pequeña imprecisión de la odometría resultaran muy difíciles de corregir posteriormente. Se solucionó acotando los valores de evidencia entre `-10.0` y `10.0` y escogiendo probabilidades moderadas en el modelo sensorial (`0.75` y `0.35`), lo que permite rectificar la estimación de una celda en pocas observaciones.
* **Carga computacional del trazado de rayos:** Calcular el algoritmo de Bresenham sobre los 360 haces del láser en cada ciclo penalizaba el rendimiento del bucle de control. Para aliviar el cómputo sin perder definición en los muros, se redujo el muestreo a un rayo cada 4 grados (90 haces por iteración) y se filtraron previamente las medidas fuera de rango.
* **Desviación progresiva en los pasillos y discontinuidades angulares:** Los giros relativos simples acumulaban pequeños errores de orientación que acababan desviando al robot en diagonal hacia las paredes. Además, al cruzar el límite entre `π` y `-π`, el error angular provocaba giros en sentido contrario. Para resolverlo, se forzó el giro sobre el eje (`V = 0`), se incorporó la normalización de ángulos en `[-π, π]` (`normalize_angle`) y se añadió el ajuste a orientaciones cardinales exactas en múltiplos de 90 grados (`get_cardinal_target`).
* **Bloqueos en zonas cerradas:** Evaluar únicamente giros de 90 grados hacía que el robot quedara atrapado en esquinas estrechas o pasillos sin salida. Establecer un umbral mínimo de espacio libre (`0.5 m`) en los rayos virtuales permitió detectar estas situaciones y ejecutar un giro automático de 180 grados para salir del bloqueo.

## Vídeos

Se han realizado pruebas en tres casos distintos con diferentes niveles de ruido en la odometría para observar cómo se deteriora el mapa generado a medida que disminuye la fiabilidad de la pose estimada.

### Con ruido bajo


https://github.com/user-attachments/assets/e132fc21-6775-4a5a-aa8c-729b2aa608a6


### Con ruido medio


https://github.com/user-attachments/assets/31d172a7-3620-44b4-950d-a503dbf351b7


### Con ruido alto


https://github.com/user-attachments/assets/74f492c8-e0ea-425b-a333-8109049764bd


