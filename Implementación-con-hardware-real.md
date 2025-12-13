# Implementación con hardware real

## Sensor Keypad 4x4

## Servomotor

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



