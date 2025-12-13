# Implementación con hardware real

## Sensor Keypad 4x4

![Keypad y led RGB en hardware real](https://github.com/XPrimoi/buzon_inteligente/blob/main/martin/keypad_rgb_hardware.jpg)

En la implementación del funcionamiento del keypad se hace uso de [una librería externa proporcionada por Mark Stanley y Alexander Brevig](https://github.com/Nullkraft/Keypad) que nos permite simplificar el proceso de obtención de pulsaciones, abstrayendo el proceso de pooling de las teclas.

El keypad 4x4 cuenta con teclas numéricas del `0` al `9`, teclas alfabéticas de la `A` hasta la `D` y las teclas `*` y `#`.

La implementación gestiona la entrada de pulsaciones realizadas por el usuario, guardando el código que se introduce hasta un máximo de longitud. Al ser necesario saber cuando un usuario ha terminado de introducir un código, la tecla `#` funciona como una tecla de _enviar código_, haciendo una solicitud de apertura cuando se pulsa. El usuario también puede necesitar borrar, al equivocarse en una pulsación, por lo cual la tecla `*` funciona como una tecla de _borrar todo_, permitiendo al usuario empezar de cero. En el caso de que el código introducido alcance la longitud máxima, el led se ilumina de color ámbar para informar al usuario de este suceso y que pueda actuar acorde.

El código introducido es enviado al tópico MQTT `NAPIoT2025/buzonInteligente/keypad/codigo`, cuyo mensaje será leído por la instancia de Node-RED, donde comprobará si el código es correcto, y devolverá la resolución con un booleano mediante un mensaje al tópico MQTT `NAPIoT2025/buzonInteligente/keypad/codigo/check`. Adicionalmente, se enviará una notificación al dashboard de FlowFuse con la resolución.

Para proporcionar una realimentación al usuario, el programa escucha constantemente el tópico MQTT de resoluciones de códigos `NAPIoT2025/buzonInteligente/keypad/codigo/check` para que cuando se reciba una resolución, se ilumine un led RGB acorde a la resolución recibida. Si el código es correcto y el buzón se ha abierto, el led se ilumina de color verde. Si el **código es incorrecto**, se ilumina de color rojo.

Para finalizar, puede darse el caso que el usuario o otra persona empiece a introducir un código pero no llegue a enviarlo, por lo que es necesario eliminarlo para que cuando se intente introducir un código en el futuro, no quede el código incompleto esperando a ser enviado. Para solucionar esta problemática, el código tiene un tiempo límite entre pulsaciones. Si el tiempo límite se supera, el código actual se borra por completo y se ilumina el led de color azul para informar al usuario de que tiene que introducir el código otra vez.

## Servomotor
En la siguiente imagen se puede observar que el servo dispone de tres cables conectados directamente a la placa. El cable de tierra, está conectado al pin GND de la placa, mientras que el de señal se conecta al GPIO10 y el de alimentación, se conecta al pin VCC, se conecta a este pin y no al de 3V3 debido a que el servo necesita al menos 5V para su correcto funcionamiento.

En el archivo `xabier/codigo_servo.ino`, se especifica el código que se ejecuta la placa para mover el servomotor. En este fichero se puede observar cómo se recicla el código facilitado en el apartado de "Envío de comandos dende o Cloud ao nodo IoT" en el enunciado de la práctica para el manejo de este actuador.

La idea principal es que al pulsar un botón en el Dashboard de FlowFuse (simular que se ha activado un mecanismo de apertura de puerta), el servo gire 180º para abrir la puerta, y si se vuelve a pulsar, el servo vuelva a los 0º. Para ello, se ha añadido la librería `Servo.h` con ella, se declara una variable de tipo `Servo` y se indica el pin de señal con la función `servo.attach()`. Dentro de la función `callback()` se añaden las funciones `servo.write(180)` cuando el botón se encuentra activo (valor 1) y `servo.write(0)` cuando el botón no está activo (valor 0). Estas funciones se encargan de girar el sensor a los grados indicados. 

![alt](https://github.com/XPrimoi/buzon_inteligente/blob/main/xabier/hardware_servo.png)

## Sensor RFID
![alt](https://github.com/XPrimoi/buzon_inteligente/blob/main/andre/rfid_conexion_real.jpg)
Se presenta un código arduino (en `andre/rfid_napiot`) que primero se configura la conexión wifi para poder conectarse al broker Mosquitto, para poder publicar o subscribirse a un tópic.
Junto con ello se trabaja en un sistema de guardado de información para poder añadir o eliminar dispositivos rfid, para ello, se guarda el código de una tarjeta rfid como tarjeta maestra, esta permite guardar o eliminar otros tipos de tarjetas rfid, para tener un sistema multiusuario en el buzón. 
Al pasar al modo de uso normal, si se acerca una tarjeta correcta se envía por el tópic que la tarjeta es una de las admitidas en el sistema, y si es errónea se envia un aviso de error al tópic `NAPIoT2025/buzonInteligente/rfid`.

## Sensores Infrarrojos
En las imágenes se presenta un montaje para conectar sensores infrarrojos a una placa de desarrollo Firebeetle 2 ESP32-S3. 
La primera imagen muestra la placa alimentada mediante un cable USB, que proporciona la energía necesaria a través de los pines VCC y GND. Desde la placa, se conectan estos pines a las líneas positiva y negativa de la protoboard para distribuir la alimentación a los sensores. Además, se emplean dos pines GPIO para la señal digital de cada sensor, en este caso, se utilizan GPIO 4 y GPIO 5.
La segunda imagen muestra la conexión de los sensores en la protoboard: dos módulos, un Digital IR Transmitter y un Digital IR Receiver. El pin GPIO 4 se conecta al sensor receptor infrarrojo y el pin GPIO 5 al sensor emisor. La conexión se realiza de la siguiente manera:
* La línea positiva (+) de la protoboard se conecta al +.
* La línea negativa (-) de la protoboard se conecta al -.
* El pin S del emisor se conecta al GPIO 5 y el pin S del receptor al GPIO 4.

<table style="width:100%; table-layout:fixed;">
  <tr>
    <td style="width:50%; vertical-align:top; padding-left:12px;">
      <figure style="margin:0; text-align:center;">
        <img
          src="https://github.com/user-attachments/assets/ac6432e5-b622-48b5-bb5c-2d087fe14b98"
          alt="Placa Firebeetle 2 ESP32-S3"
           <em>Figura 1. Placa Firebeetle 2 ESP32-S3</em>
        </figcaption>
      </figure>
    </td>
    <td style="width:50%; vertical-align:top; padding-right:12px;">
      <figure style="margin:0; text-align:center;">
        <img
          src="https://github.com/user-attachments/assets/6cf69cab-9c8a-47fa-bcf8-bb2d23c68803"
          alt="Sensores Infrarrojos"
         <em>Figura 2: Sensores Infrarrojos</em>
        </figcaption>
      </figure>
    </td>
  </tr>
</



