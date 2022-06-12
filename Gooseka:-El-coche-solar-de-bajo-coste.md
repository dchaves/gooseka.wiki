# Introducción

Gooseka es un coche solar que hemos diseñado para participar en la V Regata Solar de Marine Instruments (año 2022). [https://www.regatasolar.org/](https://www.regatasolar.org/)

![Gooseka Imagen Presentación](https://user-images.githubusercontent.com/7602074/173233767-9f0b0140-617f-4e13-8f8d-3c29b0548ef7.jpg)

El nombre de Gooseka viene del videojuego _Alex Kidd in the Miracle World (Master System)_. Gooseka era el primer enemigo al que se derrotaba jugando a piedra, papel, tijera. Un humanoide con cabeza de puño cerrado (piedra).

![Gooseka Master System](https://user-images.githubusercontent.com/7602074/173196341-040a8ddf-42e3-45ef-8dfc-5bc5eb474d65.png)



## Motivación

El objetivo de Gooseka es hacer un coche divertido de bajo coste (de ahí lo de usar un puño cerrado como mascota). Se puede construir Gooseka por aproximadamente unos 80 euros + panel (en este caso el panel está proporcionado por la empresa Marine Instruments y es el mismo para todos los participantes).

Comprar un coche no era una opción para nosotros. Ni tampoco usar una controladora de RC estándar por los costes que tienen. Así que optamos por usar un micro con radio (ESP32 con WiFi/LORA) para controlar el coche. Eso nos daba también mayor flexibilidad a la hora de hacer lo que queríamos puesto que tenemos control tanto en el dispositivo que íbamos a usar en el coche así como en la parte de comunicaciones y en el sistema que usaríamos para controlar el coche. Las partes de armazón del coche y mecánicas las hemos ido encontrando por ahí (hasta el cable usado para conectar el panel con el resto de componentes es un sobrante de una bobina de cable telefónico).

### Aspectos relevantes de la normativa de competición

El objetivo es diseñar un coche que se impulse únicamente con energía solar (se admite almacenar energía una vez que la carrera ha empezado pero nunca en baterías - si se admite el uso de supercondensadores ya que estos pueden estar completamente descargados al principio de la carrera).

Se puede usar batería para alimentar la electrónica (para evitar que la radio se caiga durante la carrera) pero nunca se puede alimentar los motores con dicha batería.

Teniendo en cuenta estas limitaciones y nuestro objetivo de pasarlo bien hemos diseñado Gooseka con ciertas características bastante peculiares.

### Características

* Gooseka es un coche que tiene dos motores (uno por rueda) con giro diferencial. Estos motores se colocan en la parte delantera. En la parte trasera lleva una bola (debidamente engrasada) para reducir el punto de contacto con el suelo al mínimo. ¿Por qué dos motores? Primero lo pensamos como broma, luego vimos que arrancaba el coche así que tiramos para delante con la idea. Esta configuración hace que el coche sea muy nervioso y un tanto difícil de conducir pero muy divertido a la vez.

* Para la radio usamos un ESP32 con WiFi y LORA pudiendo conducir con cualquiera de ellas indistintamente. No usamos una radio RC estándar pero este coche no se conduce de una manera muy tradicional. 

* Obtenemos telemetría de los motores leyendo del ESC por puerto serie. Esto nos da mediciones de tensión y corriente (también las revoluciones de los motores). Aunque estas medidas son algo ruidosas, las empleamos para un MPPT sencillo. Cada cierto tiempo se envían las medidas de telemetría obtenidas de los motores junto con otros valores internos (p.e. PWM de los motores o valores de control interno) al controlador que está en un portátil. Estas medidas se envían por MQTT a un InfluxDB que después se puede consultar con Grafana.

* Para programar usamos FreeRToS a través de PlatformIO para simplificar su configuración. 

## Arquitectura de los proyectos

El siguiente esquema muestra la arquitectura de Gooseka y los distintos proyectos de los que se compone. A todos ellos se puede llegar desde el proyecto principal [https://github.com/dchaves/gooseka](https://github.com/dchaves/gooseka): 

![Arquitectura](https://user-images.githubusercontent.com/7602074/173187621-7e6b35a5-50da-4ba7-8178-a2b3718b0b63.png)

Los proyectos principales son gooseka-obu (lo que va en el coche), gooseka-rsu (el receptor de la controladora que se ejecuta en otro ESP32) y gooseka-controller (que se ejecuta en el portátil). En el proyecto raíz (gooseka), se puede encontrar la configuración de la base de datos para almacenar las muestras, el broker MQTT y el dashboard en Grafana para la visualización de la telemetría, todos ellos usando Docker.



Además Gooseka se compone de otros proyectos:

* gooseka-3d: piezas de impresión 3D para las reductoras de los motores
* gooseka-platformio: proyecto con un docker con lo necesario para compilar y flashear el código de gooseka-obu y rsu sin necesidad de instalarlo en el S.O. base.


# Hardware

La electrónica de Gooseka se compone básicamente de los siguientes componentes:

## Lista de materiales
### Coche
* 2x Motores brushless - [Racerstar BR2830 850KV 2-4S](https://www.banggood.com/es/Racerstar-BR2830-850KV-2-4S-Brushless-Motor-For-RC-Airplane-p-1128160.html?rmmds=detail-left-hotproducts__5&cur_warehouse=CN)
* 2x ESC BLHeli32 - [Razor32 V2 35A BLheli_32 3-6S](https://www.banggood.com/es/Razor32-V2-35A-BLheli_32-3-6S-DShot1200-ESC-w-RGB-LED-Current-Sensor-Bidirectional-for-RC-Drone-p-1398234.html?rmmds=search&cur_warehouse=CN)
* 2x Ruedas - [Neumáticos de goma para HSP HPI Tamiya 1/10](https://www.banggood.com/es/4PCS-12mm-Hub-Wheel-Rims-Rubber-Tires-for-HSP-HPI-Tamiya-1-10-On-road-Drift-Rc-Car-Parts-p-1378475.html?rmmds=search&cur_warehouse=CN)
* 1x Rodamiento - [Rodamiento de bola](https://banggood.com/es/58-Inch-Transfer-Bearing-Unit-Conveyor-Roller-Wheel-Mounted-Ball-Bearing-p-1011925.html?akmClientCountry=ES&rmmds=detail-bottom-alsolike)
* 1x IMU 9DoF - [Giróscopo](https://tienda.bricogeek.com/descatalogado/1037-sparkfun-imu-mpu-9250.html)



### OBU Pines DEL ESP32

El ESP32 en la obu se conecta a los dos motores (tanto para el PWM como para la telemetría - que es un puerto sería a 9600 baudios). Además se conecta la IMU a través de I2C.

Se pueden ver los pines usados en el fichero _gooseka_defs.h_ [(Definiciones de puertos usados)](https://github.com/dchaves/gooseka-obu/blob/master/src/gooseka_defs.h)

### OBU (On Board Unit)
* 1x CPU con radio LoRa - [LILYGO® TTGO ESP32 SX1276 LoRa 868MHz](https://www.banggood.com/es/LILYGO-TTGO-2Pcs-ESP32-SX1276-LoRa-868MHz-bluetooth-WI-FI-Lora-Internet-Antenna-Development-Board-For-Arduino-p-1295045.html?rmmds=search&cur_warehouse=CN)

### RSU (Road Side Unit)
* 1x CPU con radio LoRa - [LILYGO® TTGO ESP32 SX1276 LoRa 868MHz](https://www.banggood.com/es/LILYGO-TTGO-2Pcs-ESP32-SX1276-LoRa-868MHz-bluetooth-WI-FI-Lora-Internet-Antenna-Development-Board-For-Arduino-p-1295045.html?rmmds=search&cur_warehouse=CN)


La RSU se conecta por un cable USB al portátil usado para el control.

![RSU en su caja](https://user-images.githubusercontent.com/7602074/173234337-197b98cc-7f06-45f4-9bf7-28174cdd3ee5.jpg)

![RSU fuera de caja](https://user-images.githubusercontent.com/7602074/173234350-89a251cd-dbfd-4bfc-8577-9bbca1731f8f.jpg)

### Otros componentes
* 1x PC con SO Linux (Debian o similar) y Docker v19.03.6
* 1x Mando USB con controles analógicos (p.ej. PS3 SixAxis)

### Mecánica

Para la parte mecánica hemos usado materiales de última generación que aportan una estabilidad y ventaja de peso sin igual.

Son perfiles de aluminio unidos por madera de pino para aguantar el panel y la electrónica en el sitio. Además lleva una canica en la parte trasera para proporcionar un punto de apoyo.  

En esta imagen se puede ver el resultado:

![Gooseka Imagen de la parte de abajo](https://user-images.githubusercontent.com/7602074/173233775-73376644-650c-432a-b11b-16650a580b6e.jpg)

# Software

Los distintos componentes emplean distintos lenguajes de programación:

* Obu (el coche): usamos FreeRTOS configurado con PlatformIO (https://platformio.org/). 
* RSU (radio controladora): usamos también FreeRTOS con PlaformIO.
* Controladora: usamos python3 y lo ejecutamos en cualquier portátil/equipo que lo admita.
* Dashboard/telemetría: es un InfluxDB con Grafana. Los datos se envían desde la controladora a través de MQTT.

La forma más sencilla de configurar y usar los distintos componentes es usar Docker y los scripts que acompañan al proyecto ( [Ver scripts](https://github.com/dchaves/gooseka/tree/master/scripts)). De ahora en adelante supondremos que existe un equipo con docker. Al usar docker no necesitamos tener instalado PlatformIO en el S.O. base o python3 que es lo que usamos para controlar el coche.

Se ha desarrollado el proyecto en entornos debian/ubuntu. Puede que algunas adaptaciones sean necesarias para completar el proceso en otros S.O.

## Compilación de OBU/RSU

Para compilar la OBU y el RSU tenemos los scripts, *scripts/build_obu.sh* y *scripts/build_rsu.sh*. Si vemos lo que hay dentro de uno de ellos:

```
#!/bin/bash
docker build --tag platformio platformio
docker run -it -v $(pwd)/gooseka-obu:/project -v platformio:/root/.platformio platformio run
```

Se genera si no existe el contenedor de PlatformIO y se compila el proyecto en gooseka-obu usando dicho contenedor.

## Flasheado de OBU/RSU

Los scripts *scripts/flash_obu.sh* y *scripts/flash_rsu.sh* permiten flashear el programa compilado en el coche y la radio-controladora respectivamente.

Por ejemplo si vemos uno de los scripts en más detalle (*flash_obu.sh*):

```
#!/bin/bash
DEV="${1:-/dev/ttyUSB0}"

docker build --tag platformio platformio
docker run -it -v $(pwd)/gooseka-obu:/project -v platformio:/root/.platformio --device $DEV platformio run --target upload --upload-port $DEV
```

El dispositivo por defecto está fijado a /dev/ttyUSB0 . Este se puede modificar simplemente al ejecutar el script indicándolo como primer argumento. Por ejemplo:

```
scripts/flash_obu.sh /dev/ttyUSB1
```

Esto será normalmente necesario si tenemos más de un dispositivo conectado al equipo usado para el desarrollo.

## Control del coche.

El control del coche lo hacemos con un mando de Playstation 3 estándar. Los comandos se captura con la librería *inputs* de python. Realmente cualquier mando se puede usar modificando ligeramente el código (o mismo el teclado de un PC) o cualquier otro periférico.

Para iniciar la controladora se debe ejecutar el script *scripts/start_controller.sh*

```

#!/bin/bash
docker network create --driver bridge gooseka || true
CONTROLLER="${1:-BENCHY}"
docker build --tag gooseka_controller gooseka-controller && docker run -it --privileged --network gooseka -v /dev/input:/dev/input --device=/dev/ttyUSB0 --env GOOSEKA=$CONTROLLER gooseka_controll
```
la variable CONTROLLER indica el tipo de controlador que se va a usar. BENCHY solo envía comandos de duty de forma automática en una progresión ascendente/descendente. Para la carrera usamos el modo AUTO.

## Dashboard

El script *scripts/gooseka_dashboard.sh* lanza la BBDD InfluxDB (plugin de postgresql útil para guardar datos temporales) y Grafana para su visualización. Este script se lanza cuando se quiere almacenar datos del coche aunque no es necesario para el funcionamiento del resto del sistema. 

En esta BBDD se recogen datos de telemetría del coche como información de los motores (eRPM, voltaje y corriente) así como información de control del coche (p.e. duty de cada motor, velocidad angular obtenida de la IMU, etc.)

## Otros

Además de los ya mencionados tenemos algún script adicional que hemos usado durante el desarrollo (p.e. el script *scripts/dump_samples.sh* exporta los datos de telemetría presentes en InfluxDB en un formato csv para su análisis.

# (Des)Control

El control del coche es un poco complejo. El objetivo era que la conducción fuese todavía más asistida de lo que lo es en la actualidad aprovechándonos de los datos de la IMU pero este nos dio algunos problemas y tuvimos que optar por una solución de urgencia.

Desde el control se envía al coche la velocidad lineal objetivo (duty lineal) y la diferencia entre los motores (duty angular).  Este es el formato del paquete (en structs de C). Básicamente se envían dos duties (lineal y angular) donde cada duty se compone del valor del duty propiamente dicho y de unos flags (5 bytes por duty que en la actualidad no se usan). Además de los duties se envía un _magic number_ que actúa como CRC simple de los paquetes recibidos.

```
typedef struct __attribute__((packed)) {
    uint8_t duty;
    ESC_control_flags_t flags;
} ESC_oneside_control_t;

typedef struct __attribute__((packed)) {
    ESC_oneside_control_t linear;
    ESC_oneside_control_t angular;
    uint8_t magic_number;
} ESC_control_t;

typedef struct __attribute__((packed)) {
    uint8_t turbo: 1;
    uint8_t red_led: 1;
    uint8_t green_led: 1;
    uint8_t blue_led: 1;
    uint8_t reserved: 4;
} ESC_control_flags_t;

```

En la configuración actual tenemos varios botones para indicar distintas velocidades objetivo y que actúan como un umbral máximo para el MPPT. Además tenemos varias combinaciones de botones para indicar distintas velocidades de giro a lo Mario Kart de la Super Nintendo (giro, giro fuerte y trompear, giro de 180).

# Reductora

Para la reducción usamos engranajes planetarios impresos en 3D a los que se añadieron rodamientos en los planetas para que vayan con mayor suavidad. Estos engranajes son una modificación de un proyecto de thingiverse. Los modelos actualizados se pueden obtener de gooseka-3d.

Estos engranajes proporcionan una reducción 1:5. No es mucho pero suficiente para que el coche pueda arrancar con los dos motores en malas condiciones solares.

Una vez impresos se obtendrían los distintos componentes:

![Piezas del engranaje impresas](https://user-images.githubusercontent.com/7602074/172948601-8681a0e7-3e20-4ffe-88da-299028a6e595.jpg)

Para la impresión se ha usado la siguiente configuración:

La impresión se ha realizado con una Ender 5, parámetros por defecto, altura de capa 0.2 y sin soporte.

Los rodamientos empleados siguen este modelo (por reductora): 
* 6x 683zz
* 1x606 


Además se usan tornillos para juntar las piezas y el soporte. Todos los tornillos son M3 con cabeza hexagonal y su correspondiente tuerca.

Las reductoras son las que dan el sonido característico al coche como se puede ver en el siguiente vídeo:


[Video](https://user-images.githubusercontent.com/7602074/172948160-9d5675e3-7cf5-4309-91d8-d48e0553ae2a.mp4)

Las ruedas van unidas al sol del engranaje mientras que el motor va unido a la galaxia. El montaje final quedaría tal y como se muestra en la imagen:

![](https://user-images.githubusercontent.com/7602074/172948615-e8208c21-169a-4092-ba1b-635c4f6b85de.jpg)


# Telemetría

El paquete de telemetría se compone de valores para el motor izquierdo y valores para el motor derecho. Muchos de estos valores se obtienen mediante lecturas por puerto serie de los ESCs (erpm, current, voltage, power). El valor de duty es el valor del PWM para cada motor. En temperature envíamos las medidas de la velocidad angular obtenidas con la IMU.

```
typedef struct __attribute__((packed)) {
    uint32_t timestamp;
    uint16_t temperature;
    uint16_t voltage;
    uint16_t current;
    uint16_t power;
    uint16_t erpm;
    uint8_t duty;
} ESC_oneside_telemetry_t;

typedef struct __attribute__((packed)) {
    ESC_oneside_telemetry_t left;
    ESC_oneside_telemetry_t right;
} ESC_telemetry_t;

```

Internamente se realizan muchas más medidas de las que se envían por radio (limitamos la cantidad de mensajes para no saturar el canal con mensajes de telemetría). Las medidas que se realizan internamente se usan para actualizar los valores del MPPT y en un futuro se usarán para ajustar la velocidad angular del coche mediante un PID angular.

Estos datos se envían al controlador y si se ha lanzado el dashboard se envían a un InfluxDB que se puede consultar con Grafana.

El dashboard de telemetría se puede consultar en tiempo real en el Grafana: http://localhost:3000 (Nota: se puede mapear otros puertos directamente desde el [docker-compose.yml](https://github.com/dchaves/gooseka/blob/master/gooseka-dashboard/docker-compose.yml)


![Dashboard de telemetría](https://user-images.githubusercontent.com/7602074/173234526-aab13c30-324a-4e2d-b5e6-f4ed972d9b89.png)

# MPPT

La velocidad lineal del coche se obtiene mediante un MPPT básico (_perturbation and observe_) sobre los valores de voltaje y corriente que obtenemos de la lectura de telemetría de los motores. Estos valores se almacenan en una ventana móvil ya que son medidas bastante ruidosas. El MPPT se ejecuta a intervalos variables en el coche y modifica el duty de los motores (nunca superando el máximo que le ha marcado el usuario desde el control). Este _duty objetivo_ se ajusta para dar la velocidad angular marcada desde el control.

Esta parte es un poco WIP ya que vamos probando distintas configuraciones (p.e. step variable en el MPPT). Se puede ver la versión final en:
[MPPT Obu](https://github.com/dchaves/gooseka-obu/blob/master/src/gooseka_control.cpp)

# Potenciales Problemas

Hemos tenido muchos problemas sobretodo por la parte mecánica (era visto!):

* Los engranajes planetarios llevan tornillos para agarrar la rueda al sol. Estos tornillos (independientemente de lo pegados que estuvieran) acababan por desenroscarse del sol y atascaban una de las ruedas (esto ocurría en la rueda que gira en la misma dirección en la que se desenrosca el tornillo puesto que la otra gira en sentido contrario). La solución fue incluir una doble tuerca para que al desenroscar las tuercas hagan de tope y no desenrosque el tornillo.

![Engranaje con doble tuerca](https://user-images.githubusercontent.com/7602074/173234323-7f4080b5-75e0-4192-b894-579e0088d18a.jpg)

* El coche no tiene amortiguación alguna. Por este motivo los tornillos que apretan las ruedas al tornillo que actúa de eje acaban desenroscándose al poco tiempo. Hemos optado por poner un poco de cinta aislante para evitar perder los tornillos.

![Cinta aislante en rueda](https://user-images.githubusercontent.com/7602074/173234332-bb51753f-4f6c-4175-8262-16ebb343f34d.jpg)
