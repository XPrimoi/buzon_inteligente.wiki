# Arquitectura Cloud

## Diagrama de arquitectura
![Diagrama de arquitectura cloud](https://github.com/XPrimoi/buzon_inteligente/blob/main/images/diagrama-arquitectura-cloud.png)

La arquitectura del proyecto se compone de cuatro capas.

### Capa de Nodos IoT
Engloba a todos los dispositivos físicos asociados al buzón, tanto sensores como actuadores:
- Los usuarios físicos interactúan con los dispositivos al realizar acciones, como abrir el buzón, desbloquearlo o bloquearlo, etc.
- Los dispositivos se comunican con la pasarela, informando de los sucesos que han ocurrido.

### Capa de comunicación
Engloba a la pasarela y a un broker MQTT Eclipse Mosquitto utilizado para las comunicaciones:
- La pasarela es un dispositivo que gestiona todos los sensores del buzón y se encarga de establecer comunicaciones entre los dispositivos y el exterior.
- Eclipse Mosquitto es un broker MQTT que permite comunicar entre si a la pasarela, a los usuarios remotos y a software de gestión FlowFuse.

### Capa Cloud
Engloba al software de gestión FlowFuse y los servicios IoT remotos basados en Node-RED:
- FlowFuse permite crear dashboards de visualización de datos de los dispositivos y gestionar el ciclo de vida de servicios IoT basados en Node-RED.
- Node-RED ofrece funcionalidades de recolección y procesado de datos que permiten proporcionar servicios IoT a partir de los datos recolectados.

### Capa de Usuario
Engloba a todos los usuarios que pueden interactuar con el buzón, de forma física o remota:
- Los usuarios físicos son los usuarios que pueden interactuar de directamente con los dispositivos IoT del buzón: apertura de la lengueta, bloqueo o desbloqueo, recogida de cartas/paquetes, etc.
- Los usuarios remotos son los usuarios que pueden interactuar de forma indirecta con los dispositivos IoT del buzón![alt](url): bloqueo o desbloqueo remoto, comprobación de presencia de cartas/paquetes, etc.

## Implementación

### Capa Cloud
Se ha desplegado en una instancia de Node-RED alojada en FlowFuse que se encarga de las siguientes tareas:
- Recibir los datos en crudo de los sensores y procesarlos para obtener información útil para el usuario.
- Gestionar la seguridad del buzón validando la contraseña introducida mediante una función de comparación y gestionando el contador de aperturas utilizando variables de contexto (context.get/set).
- Monitorear el estado de la puerta y, en caso de que permanezca abierta demasiado tiempo (5 minutos es el tiempo establecido), generar un aviso automático.

### Capa de Nodos IoT
En esta parte del proyecto, no ha sido posible la creación de una cuenta en la plataforma MyDevices. Como alternativa se ha implementado una simulación de la capa física que emula el comportamiento de los sensores reales del buzón mediante la generación aleatoria de valores en los nodos de función.

![Capa de Nodos IoT](https://github.com/XPrimoi/buzon_inteligente/blob/main/images/alternativa-MyDevices.png)

Los valores generados que se utilizan en el Dashboard y, por tanto, que más destacan son:
- Sensor de presión, generando valores de presión asociados a la presión que ejercen las cartas en el buzón.
- Sensor de colisión de la tapa superior, genera valores informando si la ranura por donde introducir cartas está abierta o cerrada.
- Ángulo del servomotor, genera valores simulando el ángulo del cerrojo de la puerta inferior gestionado por el servomotor y se encargada de informar si el buzón está abierto o cerrado (la puerta de recolección del correo). 
- Sensor de keypad 4x4 de introducción de código de desbloqueo, generando valores asociados a cada pulsador.
- Sensor de RFID de desbloqueo, genera valores conforme el sensor RFID detecta una tarjeta o etiqueta según sea válida o no.
- Sensor receptor de infrarrojos, genera valores conforme ha detectado elementos interrumpiendo el paso del haz infrarrojo.
- Valor de luz LED blanca, generando valores asociados al valor de intensidad del LED.

### Comunicación entre capas
La interconexión entre la capa de nodos y la nube se realiza mediante el protocolo MQTT, utilizando el broker público test.mosquitto.org.

Se ha definido una jerarquía de tópicos específica para organizar el tráfico de datos que siguen el patrón `NAPIoT2025/buzonInteligente/[dato_a_transmitir]`. Teniendo de referencia los valores que se generan en el apartado anterior, se definen los siguientes tópicos:
- `NAPIoT2025/buzonInteligente/presion` para el valor de presión del sensor de presión.
- `NAPIoT2025/buzonInteligente/colisionSuperior` para valor del sensor de colisión de la tapa superior.
- `NAPIoT2025/buzonInteligente/servoAngulo` para el ángulo de acción del servomotor.
- `NAPIoT2025/buzonInteligente/codigo` para las pulsaciones del sensor keypad.
- `NAPIoT2025/buzonInteligente/rfid` para las detecciones del sensor RFID.
- `NAPIoT2025/buzonInteligente/emisorIR` para los valores de emisión de haz infrarroja del sensor IR de emisión.
- `NAPIoT2025/buzonInteligente/receptorIR` para los valores de recepción de haz infrarroja del sensor IR de recepción.
- `NAPIoT2025/buzonInteligente/ledRgb` para los valores RGB de iluminación del LED RGB.
- `NAPIoT2025/buzonInteligente/ledBlanco` para el valor de iluminación del LED blanco.

## Integración con OpenWeatherMap
El sistema realiza peticiones periódicas a la API de OpenWeatherMap para obtener las condiciones meteorológicas de A Coruña, filtrando los datos de temperatura, humedad y descripción del cielo para mostrarlos en el dashboard e informar sobre posibles condiciones adversas (lluvia) que puedan afectar al correo.

## Dashboard

![Dashboard](https://github.com/XPrimoi/buzon_inteligente/blob/main/images/dashboard-flowfuse.png)

Este dashboard centraliza la información obtenida por los sensores del buzón inteligente, ofreciendo una visión clara y en tiempo real del estado y comportamiento del sistema.

### Tapa del buzón
- Gráfico de la apertura de la pestaña del buzón: Se visualiza mediante un gráfico de líneas el historial de eventos de la ranura superior, permitiendo identificar cuándo se ha abierto la tapa para, posiblemente, depositar correo a lo largo del día.
- Número de veces que se se han introducido cartas al buzón: Un widget que utiliza los valores recogidos por el sensor receptor de infrarrojos para llevar el sumatorio de veces que se ha detectado un elemento entrar al buzón.

### Puerta del buzón
- Ángulo de la apertura del servomotor de bloqueo: Un gráfico tipo "Gauge" que muestra en tiempo real la posición del servomotor (0º a 180º), indicando visualmente si la puerta está cerrada (zona verde) o abierta (zona roja).
- Aviso cuando la puerta se queda abierta: El sistema calcula el tiempo transcurrido desde la apertura y, si supera un umbral predeterminado, se muestra una alerta visual para que se tomen medidas. En el ejemplo, al ser una prueba de concepto, se utiliza un límite de 5 segundos.
- Notificación cuando se introduce un código erróneo: Si el código introducido no coincide con el esperado, aparece una notificación emergente de color amarillo indicando este suceso.
- Notificación cuando se introduce un código correcto: Si el código introducido coincide con el esperado, aparece una notificación emergente de color verde indicando este suceso.
- Notificación cuando se escanea una tarjeta o etiqueta RFID inválida: Si la tarjeta o etiqueta no es válida, aparece una notificación emergente de color amarillo indicando este suceso.
- Notificación cuando se escanea una tarjeta o etiqueta RFID válida: Si la tarjeta o etiqueta es válida, aparece una notificación emergente de color verde indicando este suceso.

### Interior del buzón
- Gráfica de presión aplicada por las cartas: Un gráfico de líneas monitoriza continuamente los valores del sensor de presión. Cuando el gráfico tiene pendiente positiva, significa que se ha depositado un elemento en el buzón y cuando baja que se han retirado elementos.
- Estado de la luz interior: Indica si la iluminación LED interna está activa.

### Tiempo meteorológico
- Temperatura: Visualización mediante "Gauge" de la temperatura actual en ºC.
- Humedad: Visualización mediante "Gauge" del porcentaje de humedad relativa.
- Ciudad: Campo de texto indicando la localización monitorizada (A Coruña).
- Estado: Descripción textual del clima actual en inglés.
