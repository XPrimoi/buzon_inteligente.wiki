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
- Los usuarios remotos son los usuarios que pueden interactuar de forma indirecta con los dispositivos IoT del buzón o con : bloqueo o desbloqueo remoto, comprobación de presencia de cartas/paquetes, etc.

## Implementación

### Capa Cloud
Se ha desplegado en una instancia de Node-RED alojada en FlowFuse que se encarga de las siguientes tareas:
- Recibir los datos en crudo de los sensores y procesarlos para obtener información útil para el usuario.
- Gestionar la seguridad del buzón validando la contraseña introducida mediante una función de comparación y gestionando el contador de aperturas utilizando variables de contexto (context.get/set).
- Monitorear el estado de la puerta y, en caso de que permanezca abierta demasiado tiempo (5 minutos es el tiempo establecido), generar un aviso automático.

### Capa de Nodos IoT
En esta parte del proyecto, no ha sido posible la creación de una cuenta en la plataforma MyDevices. Por ello, y tal como se sugiere en el anexo del enunciado de la práctica, se ha implementado una simulación de la capa física que emula el comportamiento de los sensores reales del buzón mediante la generación aleatoria de valores en los nodos de función. Esto se puede observar en la siguiente imagen.

![Capa de Nodos IoT](https://github.com/XPrimoi/buzon_inteligente/blob/main/images/alternativa-MyDevices.png)

Los valores generados que se utilizan en el Dashboard y, por tanto, que más destacan son: 
- La contraseña para abrir el buzón, que posteriormente se hace una operación de comparación con la contraseña esperada para abrir o no el buzón.
- La presión que ejercen las cartas en el buzón.
- La apertura superior, encargada de informar si la ranura por donde introducir cartas está abierta o cerrada y se usa para contabilizar el número de veces que se han introducido cartas.
- La apertura inferior, simula el comportamiento de un servomotor y se encargada de informar si el buzón está cerrado o abierto (la puerta de recolección del correo) y en caso de que esté abierta (más de 90º) mucho tiempo, se generará un aviso automático.
- El encendido de un LED, que en el proyecto real servirá como información al usuario del estado en el que se encuentra el sistema.

### Comunicación entre capas
La interconexión entre la capa de nodos y la nube se realiza mediante el protocolo MQTT, utilizando el broker público test.mosquitto.org. Se ha definido una jerarquía de tópicos específica para organizar el tráfico de datos que siguen el patrón `NAPIoT2025/buzonInteligente/[dato_a_transmitir]`. Teniendo de referencia los valores que se generan en el apartado anterior, se definen los siguientes tópicos: `NAPIoT2025/buzonInteligente/presion` para la elemetría de peso, `NAPIoT2025/buzonInteligente/apertura_superior` para el estado de la ranura de cartas, `NAPIoT2025/buzonInteligente/apertura_inferior` para el estado del servo de la puerta, `NAPIoT2025/buzonInteligente/contrasenas` para el envío de intentos de acceso y `NAPIoT2025/buzonInteligente/white` para el estado del LED.



## Integración con Open Weather Map
El sistema realiza peticiones periódicas a la API de OpenWeatherMap para obtener las condiciones meteorológicas de A Coruña, filtrando los datos de temperatura, humedad y descripción del cielo para mostrarlos en el Dashboard e informar sobre posibles condiciones adversas (lluvia) que puedan afectar al correo.

## Dashboard
![Dashboard](https://github.com/user-attachments/assets/b8b3a371-a225-4e38-ba90-3a421b87c779)
## TBD
Este dashboard centraliza la información obtenida por los sensores del buzón inteligente, ofreciendo una visión clara y en tiempo real del estado y comportamiento del sistema. A continuación, se enumeran los elementos añadidos.
### Tapa del buzón
- Gráfico de la apertura de la pestaña del buzón por tiempo: Se visualiza mediante un gráfico de líneas el historial de eventos de la ranura superior, permitiendo identificar cuándo se ha depositado correo a lo largo del día.
- Número de veces que se abre la pestaña del buzón: Un widget numérico gestionado por lógica interna cuenta y acumula cada vez que el sensor de la tapa cambia de estado, permitiendo llevar un registro total de interacciones.
### Puerta del buzón
- Ángulo de la apertura de la puerta del buzón: Un gráfico tipo "Gauge" muestra en tiempo real la posición del servomotor (0º a 180º), indicando visualmente si la puerta está "CERRADA" (zona verde) o "ABIERTA" (zona roja).
- Aviso cuando la puerta se queda abierta: El sistema calcula el tiempo transcurrido desde la apertura; si supera los 5 minutos, se lanza una alerta visual en el dashboard indicando "La puerta lleva ABIERTA más de 5 minutos".
- Notificación cuando introducen un código erróneo: Si el código recibido por MQTT no coincide con el esperado, aparece una notificación emergente de color rojo: "Se ha introducido un código incorrecto".
- Notificación cuando introducen un código correcto: Al validar exitosamente el acceso, se muestra una notificación verde confirmando: "Se procede a abrir la puerta".
### Interior del buzón
- Gráfica de presión detectada por tiempo: Un gráfico de líneas monitoriza continuamente los valores del sensor de presión. Los picos en esta gráfica permiten al usuario saber el momento exacto en que llegó una carta o paquete.
- Estado de la luz interior: Indica si la iluminación LED interna está activa, lo cual ocurre automáticamente al detectar la apertura de la puerta o la presencia de cartas.
### Tiempo meteorológico
- Temperatura: Visualización mediante Gauge de la temperatura actual en ºC.
- Humedad: Visualización mediante Gauge del porcentaje de humedad relativa.
- Ciudad: Campo de texto indicando la localización monitorizada (A Coruña).
- Estado: Descripción textual del clima actual (en el ejemplo, "Rain").
