# Arquitectura Cloud

## Diagrama de arquitectura
![Diagrama de arquitectura cloud](https://github.com/XPrimoi/buzon_inteligente/blob/main/images/diagrama-a![alt](url)rquitectura-cloud.png)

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
...FlowFuse+Node-RED...

### Capa de Nodos IoT
...MyDevices...

### Comunicación entre capas
...Mosquitto MQTT...

## Integración con Open Weather Map

## Dashboard
<img width="1316" height="813" alt="Captura de pantalla 2025-11-29 a las 18 40 33" src="https://github.com/user-attachments/assets/b8b3a371-a225-4e38-ba90-3a421b87c779" />

![alt](https://github.com/user-attachments/assets/b8b3a371-a225-4e38-ba90-3a421b87c779)
