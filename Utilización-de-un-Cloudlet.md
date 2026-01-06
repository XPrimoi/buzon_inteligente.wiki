# Implementación y despliegue del Cloudlet

Se ha implementado un Cloudlet en un servidor Linux junto con Docker, utilizando la herramienta Docker Compose para facilitar las tareas de despliegue y configuración de los servicios de Node-RED y Mosquitto necesarios.

El archivo Docker Compose utilizado se ubica en `despliegue/docker/cloudlet.yml` y es el encargado de desplegar los contenedores Docker asociados al servicio de Mosquitto y Node-RED. Para desplegar el broker MQTT se utiliza la imagen proporcionada por Eclipse Mosquitto `eclipse-mosquitto:2` que configura un servicio Mosquitto. A su vez, en otro contenedor se despliega una imagen proporcionada por Node-RED `nodered/node-red:latest` que configura un servicio Node-RED. Los dos contenedores se despliegan conectados a una misma red docker para facilitar la comunicación entre ellos.

La estructura de carpetas del servidor se compone de una carpeta raíz `napiot` que engloba las carpetas asociadas a los servicios de Mosquitto y Node-RED:
```
napiot
├── mosquitto
│   ├── config/
│   ├── data/
│   └── log/
└── nodered
    └── data/
```

Una vez desplegado, ambos servicios quedan encendidos en sus respectivos puertos. Node-RED utiliza el puerto 1880 mientras que Mosquitto utiliza el 1883  y el 9001.

Para el acceso al Cloudlet se ha habilitado una dirección web `nodered.servergal.com.es` que redirige a la dirección IP correspondiente al Cloudlet, permitiendo acceder al este sin tener que modificar la dirección IP en el código.

## Comprobación de funcionamiento

Para comprobar que el servicio de Node-RED tiene comunicación con el servicio de Mosquitto, se ha realizado una pequeña prueba de funcionamiento. Se ha implementado un flujo en Node-RED donde inyectamos una marca temporal y se envía a un tópico del servicio MQTT local, para recuperarlo desde Node-RED y mostrarlo mediante un nodo de debug.

Como se muestran en las siguientes imágenes, la prueba fue satisfactoria, pudiendo concluir que el Cloudlet funciona de forma correcta.

<table>
<tr>
<td align="center">
  <img src="https://github.com/user-attachments/assets/f95e6912-c877-4c6c-a232-eb927b4c2744" />
  <div>Implementación de nodos en Node-RED</div>
</td>
<td align="center">
  <img src="https://github.com/user-attachments/assets/26620a97-604c-4a56-b9bf-05186fe15148" />
  <div>Dirección del broker MQTT y tópico utilizado</div>
</td>
<td align="center">
  <img src="https://github.com/user-attachments/assets/8dd1e94b-e701-41f6-9351-0854cf146c4a" />
  <div>Salida del nodo de debug</div>
</td>
</tr>
</table>

Para comprobar el funcionamiento del servicio de mosquitto se ha añadido un nodo de conexión a un topic y un nodo debug para ver la información enviada por el topic. Al ejecutarlo y publicar por el topic `NAPIoT/P3` se recibe correctamente el payload de prueba del funcionamiento entre ambos. Lo mismo sucede si se utiliza el simulador de la Raspberry, se envía esa información por un topic y se recibe por el mismo a un nodo debug. 

## Reorganización de funcionalidades

Se han implementado las funcionalidades restantes al buzón, añadiendo así los nodos restantes al conjunto de nodos utilizados. Estos nodos se corresponden con los sensores de colisión, el sensor de presión y el LED blanco.

Para optimizar el uso de las placas ESP-32 disponibles y mejorar la interacción entre sensores y actuadores, se han reorganizado los nodos entre las placas por limitaciones físicas y de funcionalidad:
- **Placa #1**: Encargada de la gestión del sensor RFID.
- **Placa #2**: Encargada de la gestión del sensor Keypad 4x4.
- **Placa #3**: Encargada de la gestión de los sensores y actuadores relacionados con la detección de correo: un sensor de colisión, sensores IR y sensor de presión.
- **Placa #4**: Encargada de gestionar los sensores y actuadores de la apertura y cierre del buzón así como de iluminación: un sensor de colisión, un servomotor, un LED blanco y un LED RGB.

## Modificaciones en el código

Todos los códigos han sido actualizados para utilizar el broker MQTT disponible en el Cloudlet. Adicionalmente, se han redefinido todos los tópicos MQTT utilizados.

### Sensor RFID
- Los resultados del escaneo de tarjetas y etiquetas pasan a comunicarse por el tópico `buzon/rfid`.

### Sensor Keypad 4x4
- Los códigos introducidos pasan a comunicarse por el tópico `buzon/keypad`.
- Se ha modificado la funcionalidad de la tecla de borrado para iluminar el LED RGB de color azul cuando se pulsa. De esta forma, siempre que el código es borrado, bien manualmente o por exceder el límite de tiempo sin pulsaciones, se le comunica al usuario mediante la iluminación del LED RGB con un color azul.
- La gestión de la iluminación del LED RGB se mueve a la placa #4, moviendo a Node-RED la lógica de iluminación según la validez del código.

### Sensor de colisión de la pestaña
*Añadido en esta versión del buzón.*

- Cuando la pestaña de introducción de cartas se abre o se cierra (cambia su estado), se envía un valor booleano representativo de su estado al tópico `buzon/colision/superior`. 

### Sensores Infrarrojos
- El los sensores de infrarrojos actualizan su funcionamiento para estar desactivado cuando el sensor de colisión detecta que la pestaña está cerrada. Cuando la pestaña se abre, se activan.
- La lógica de conteo de cartas se mueve a Node-RED.
- Cuando los sensores detectan que se ha introducido una carta, publican un mensaje con el timestamp de detección en el tópico `buzon/ir`.

### Sensor de presión
*Añadido en esta versión del buzón.*

- El sensor mide cada cierto tiempo el nivel de presión al que está sometido. Cuando este nivel cambia, envía la correspondencia aproximada del peso en gramos del correo que está encima al tópico `buzon/presion`.

### Sensor de colisión de la puerta
*Añadido en esta versión del buzón.*

- Cuando la puerta del buzón se abre o se cierra (cambia su estado), se envía un valor booleano representativo de su estado al tópico `buzon/colision/inferior`. 

### Servomotor
- Se modifica el envío de datos del servomotor. Se deja de enviar el ángulo actual para enviar un valor booleano representativo de si la puerta está bloqueada o desbloqueada al tópico `buzon/servo/estado`.
- El servomotor escucha activamente el tópico `buzon/servo/desbloquear`. Cuando se recibe un valor booleano verdadero, el servomotor pasa al estado desbloqueado, permitiendo la apertura de la puerta.
- Cuando el servomotor está desbloqueado y el sensor de colisión detecta que la puerta se ha cerrado, el servomotor se bloquea automáticamente.

### LED blanco
*Añadido en esta versión del buzón.*

- Cuando el sensor de colisión de la puerta detecta que se ha abierto, el LED se activa para iluminar el interior del buzón.
- Cuando el sensor de colisión de la puerta detecta que se ha cerrado, el LED se apaga.

### LED RGB
- El LED RGB escucha el tópico `buzon/rgb`, al cual se envían valores que representan colores RGB. Cuando se recibe un color del tópico, el LED RGB se ilumina durante 5 segundos del color enviado, apagándose al finalizar el tiempo. Los valores de este tópico pueden ser enviados por Node-RED o por otras placas.

## Implementación en el Node-RED del Cloudlet

### Flujos de Node-RED
<table>
<tr>
<td align="center">
<img src="https://github.com/user-attachments/assets/f2c7a50c-e78b-4982-9013-e42e31f8dff1" />
<div>Flujos asociados a la placa #1</div>
</td>
<td align="center">
<img src="https://github.com/user-attachments/assets/60aa2f51-a06f-464f-b712-7c74078f099d" />
<div>Flujos asociados a la placa #2</div>
</td>
</tr>
<tr>
<td align="center">
<img src="https://github.com/user-attachments/assets/53700d7b-8285-4eca-9682-c9a01def9fca" />
<div>Flujos asociados a la placa #3</div>
</td>
<td align="center">
<img src="https://github.com/user-attachments/assets/156526e9-7897-4bf3-b77e-0206a4589603" />
<div>Flujos asociados a la placa #4</div>
</td>
</tr>
</table>

### Dashboard
<div align="center">
<img src="https://github.com/user-attachments/assets/ffcd1a70-cad2-4e1f-ad7d-59c9542256e1" />
<div>Dashboard actualizado para mostrar los nuevos datos</div>
</div>