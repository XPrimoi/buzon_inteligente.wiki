# Implementación con hardware real

## Sensor Keypad 4x4

El keypad 4x4 cuenta con teclas numéricas del `0` al `9`, teclas alfabéticas de la `A` hasta la `D` y las teclas `*` y `#`.

<p align="center">
  <img src="https://raw.githubusercontent.com/XPrimoi/buzon_inteligente/main/martin/keypad_rgb_hardware.jpg" width="500" alt="Keypad y led RGB en hardware real"
</p>

En la implementación del funcionamiento del keypad se hace uso de [una librería externa proporcionada por Mark Stanley y Alexander Brevig](https://github.com/Nullkraft/Keypad) que nos permite simplificar el proceso de obtención de pulsaciones, abstrayendo el proceso de pooling de las teclas.

La implementación gestiona la entrada de pulsaciones realizadas por el usuario, guardando el código que se introduce hasta un máximo de longitud. Al ser necesario saber cuando un usuario ha terminado de introducir un código, la tecla `#` funciona como una tecla de _enviar código_, haciendo una solicitud de apertura cuando se pulsa. El usuario también puede necesitar borrar, al equivocarse en una pulsación, por lo cual la tecla `*` funciona como una tecla de _borrar todo_, permitiendo al usuario empezar de cero. En el caso de que el código introducido alcance la longitud máxima, el led se ilumina de color ámbar para informar al usuario de este suceso y que pueda actuar acorde.

El código introducido es enviado al tópico MQTT `NAPIoT2025/buzonInteligente/keypad/codigo`, cuyo mensaje será leído por la instancia de Node-RED, donde comprobará si el código es correcto, y devolverá la resolución con un booleano mediante un mensaje al tópico MQTT `NAPIoT2025/buzonInteligente/keypad/codigo/check`. Adicionalmente, se enviará una notificación al dashboard de FlowFuse con la resolución.

Para proporcionar una realimentación al usuario, el programa escucha constantemente el tópico MQTT de resoluciones de códigos `NAPIoT2025/buzonInteligente/keypad/codigo/check` para que cuando se reciba una resolución, se ilumine un led RGB acorde a la resolución recibida. Si el código es correcto y el buzón se ha abierto, el led se ilumina de color verde. Si el código es incorrecto, se ilumina de color rojo.

Para finalizar, puede darse el caso que el usuario o otra persona empiece a introducir un código pero no llegue a enviarlo, por lo que es necesario eliminarlo para que cuando se intente introducir un código en el futuro, no quede el código incompleto esperando a ser enviado. Para solucionar esta problemática, el código tiene un tiempo límite entre pulsaciones. Si el tiempo límite se supera, el código actual se borra por completo y se ilumina el led de color azul para informar al usuario de que tiene que introducir el código otra vez.

### Implementación de funcionalidad en Node-RED

<p align="center">
  <img src="https://github.com/user-attachments/assets/a1253e01-9e2a-4c1f-ae1e-23c42b65e2fa" alt="Nodos en Node-RED">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/6543ecdd-f27c-4293-b419-58e1158bd909" alt="Salidas de debug">
</p>

## Servomotor

En la siguiente imagen se puede observar que el servo dispone de tres cables conectados directamente a la placa. El cable de tierra, está conectado al pin GND de la placa, mientras que el de señal se conecta al GPIO10 y el de alimentación, se conecta al pin VCC, se conecta a este pin y no al de 3V3 debido a que el servo necesita al menos 5V para su correcto funcionamiento.

<p align="center">
  <img src="https://github.com/XPrimoi/buzon_inteligente/blob/main/xabier/hardware_servo.png" width="500" alt="Sensor Keypad 4x4"
</p>

En el archivo `xabier/codigo_servo.ino`, se especifica el código que se ejecuta la placa para mover el servomotor. En este fichero se puede observar cómo se recicla el código facilitado en el apartado de _Envío de comandos dende o Cloud ao nodo IoT_ en el enunciado de la práctica para el manejo de este actuador.

La idea principal es que al pulsar un botón en el Dashboard de FlowFuse (simular que se ha activado un mecanismo de apertura de puerta), se publique el valor de dicho botón en el topic `NAPIoT2025/buzonInteligente/puerta/servo` de MQTT, el cual la placa lo lee y hace que el servo gire 180º para abrir la puerta. Si se vuelve a pulsar el botón, el servo vuelva a los 0º. Para ello, se ha añadido la librería `Servo.h` con ella, se declara una variable de tipo `Servo` y se indica el pin de señal con la función `servo.attach()`. Dentro de la función `callback()` se añaden las funciones `servo.write(180)` cuando el botón se encuentra activo (valor 1) y `servo.write(0)` cuando el botón no está activo (valor 0). Estas funciones se encargan de girar el sensor a los grados indicados. Además de cambiar el ángulo del servo, al pulsar el botón y ejecutarse la función `callback()`, se levanta el valor de una variable flag que indica que se ha cambiado el ángulo de dicho servo.

Por último, en la función `loop()`, la placa publica en el topic `NAPIoT2025/buzonInteligente/servoAngulo` de MQTT el ángulo del servo siempre que este cambia de ángulo (esto se sabe comprobando el estado de la variable flag descrita previamente). Este valor se muestra en el Dashboard de FlowFuse en forma de gráfica Gauge, apoyado con mensajes del estado de la puerta (cerrada o abierta) y una alarma en caso de que quede abierta demasiado tiempo. La comprobación del cambio de ángulo que causa la publicación del mensaje se ejecuta cada 500 milisegundo para evitar que cambios de ángulo poco significaticos ocupen un valioso tiempo de procesado. Además esta espera se hace con la función `millis()` para evitar una espera activa que afecte a la tarea de apertura/cierre de la puerta.

### Implementación de funcionalidad en Node-RED

<p align="center">
  <img src="https://github.com/user-attachments/assets/131534c8-3acd-42f9-9e46-b3fdbe7ca443" alt="Nodos en Node-RED">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/dd7f93a3-e053-4275-a12c-19d895a0b4bf" alt="Salidas de debug">
</p>

## Sensor RFID

La implementación en un entorno real se realiza mediante la programación de un código arduino (disponible en `andre/rfid_napiot/rfid_napiot.ino`).
Se trabaja con la librería `MFRC522` para la simplificación de la implementación, ya que contiene diversas funciones para el control del receptor rfid.

Este código se basa en un sistema de desbloqueo de la puerta del buzón mediante el uso de un receptor rfid, este receptor permite obtener el código de una tarjeta rfid, este código es "único" por cada tarjeta, por lo que se puede añadir un sistema que permita la gestión de usuarios (de tarjetas).

De forma simple, el código permite la gestión de usuarios mediante una tarjeta maestra (la cual conocemos su identificación), para que en caso de acercar la tarjeta maestra, se pueda registrar un usuario o eliminarlo. En caso de estar en este modo, se puede encender un led de un color en específico para poder conocer que el dispositivo está en modo de registro.

Una vez con una tarjeta registrada, y en el modo de uso normal, al acercar una tarjeta rfid correcta se envía mediante el topic que la tarjeta es una de las que están registradas en el sistema, de forma que se puede proceder a una posterior apertura de la puerta, en caso contrario, si se acerca una tarjeta incorrecta, se envía un aviso informando de que la tarjeta no es válida al topic `NAPIoT2025/buzonInteligente/rfid`.

<p align="center">
  <img src="https://github.com/XPrimoi/buzon_inteligente/blob/main/andre/rfid_conexion_real.jpg" width="500" alt="Sensor RFID"
</p>

### Implementación de funcionalidad en Node-RED

<p align="center">
  <img src="https://github.com/XPrimoi/buzon_inteligente/blob/main/andre/rfid_nodered.png" alt="Nodos en Node-RED">
</p>
<p align="center">
  <img src="https://github.com/XPrimoi/buzon_inteligente/blob/main/andre/rfid_debug.png" alt="Salidas de debug">
</p>



## Sensores Infrarrojos
En las imágenes se presenta un montaje para conectar sensores infrarrojos a una placa de desarrollo Firebeetle 2 ESP32-S3. 
La primera imagen muestra la placa alimentada mediante un cable USB, que proporciona la energía necesaria a través de los pines VCC y GND. Desde la placa, se conectan estos pines a las líneas positiva y negativa de la protoboard para distribuir la alimentación a los sensores. Además, se emplean dos pines GPIO para la señal digital de cada sensor, en este caso, se utilizan GPIO 4 y GPIO 5.
La segunda imagen muestra la conexión de los sensores en la protoboard: dos módulos, un Digital IR Transmitter y un Digital IR Receiver. El pin GPIO 4 se conecta al sensor receptor infrarrojo y el pin GPIO 5 al sensor emisor. La conexión se realiza de la siguiente manera:
* La línea positiva (+) de la protoboard se conecta al +.
* La línea negativa (-) de la protoboard se conecta al -.
* El pin S del emisor se conecta al GPIO 5 y el pin S del receptor al GPIO 4.

<p align="center">
  <img 
    src="https://github.com/user-attachments/assets/ac6432e5-b622-48b5-bb5c-2d087fe14b98" 
    alt="Placa Firebeetle 2 ESP32-S3" 
    width="500">
</p>
<p align="center"><em>Figura 1. Placa Firebeetle 2 ESP32-S3</em></p>

<p align="center">
  <img 
    src="https://github.com/user-attachments/assets/6cf69cab-9c8a-47fa-bcf8-bb2d23c68803" 
    alt="Sensores Infrarrojos" 
    height="300">
</p>
<p align="center"><em>Figura 2. Sensores Infrarrojos</em></p>

Respecto a la implementación, la cual se encuentra en el archivo [ir_mqtt.ino](https://github.com/XPrimoi/buzon_inteligente/blob/main/alicia/p2/ir_mqtt.ino), cuando el usuario pulsa el botón en FlowFuse para introducir una carta, se envía un mensaje al topic MQTT NAPIoT2025/buzonInteligente/ir/event. El nodo ESP32 recibe ese mensaje, incrementa la variable cartaCount (contador de cartas) y publica un mensaje de estado en el topic NAPIoT2025/buzonInteligente/ir/status. Ese mensaje es el que se muestra en el dashboard, indicando la hora de la última carta y el número total de cartas introducidas.


<p align="center">
  <img 
    src="https://github.com/user-attachments/assets/5fb6bced-a882-4bf1-86e4-ef1a5585bae6" 
    alt="Dashboard FlowFuse">
</p>
<p align="center"><em>Figura 3. Dashboard FlowFuses</em></p>

Además, el propio ESP32 publica cada 2 segundos la lectura del sensor receptor infrarrojo en el mismo topic NAPIoT2025/buzonInteligente/ir/event. Esto significa que tanto los mensajes enviados por el botón en FlowFuse como las lecturas periódicas del sensor pueden activar el procesamiento local y actualizar el contador.

### Implementación de funcionalidad en Node-RED

<p align="center">
  <img src="https://github.com/user-attachments/assets/cac606a4-c198-4ba7-96cb-9a91c91a95a4" alt="Nodos en Node-RED">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/5717a075-fe31-4c2b-ac5c-34d7d33a3cae" alt="Salidas de debug">
</p>