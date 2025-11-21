# Proyecto de Buzón Inteligente


| Nombre del grupo | Nombre de la solución IoT |
| ---------------- | ------------------------- |
| USC Grupo 2      | Buzón Inteligente         |

El grupo está formado por:

| Nombre                     | Rol         |
| -------------------------- | ----------- |
| Martín Suárez García       | CEO         |
| Xabier Primoi Martínez     | Por definir |
| André Vázquez Varela       | Por definir |
| Alicia Sambade Mata        | Por definir |

## Descripción del proyecto

Desarrollo de un buzón inteligente que permita guardar cartas o pequeños paquetes, que cuente con puerta para recoger las cartas/paquetes y pestaña movible para la introducción de cartas/paquetes. El buzón permite detectar la presencia de cartas/paquetes en su interior, ilumina su interior automáticamente cuando esté abierto, permite su bloqueo y desbloqueo mediante la introducción de un código o por comunicación RFID, identificando el cambio de estado entre bloqueado y desbloqueado con un LED y el guardado de información de apertura de la pestaña de introducción de cartas/paquetes desde la última apertura.

Adicionalmente, cuenta con una integración con una API externa que permite, de forma remota, consultar la presencia de cartas/paquetes en su interior, revisar los logs de apertura de la pestaña del buzón la última apertura y bloquear y desbloquear el buzón.

## Sensores requeridos

| Sensor                         | Funcionalidad relacionada                 | Presente en la lista |
| ------------------------------ | ----------------------------------------- | -------------------- |
| Thin-film Pressure Sensor      | Detección de presencia de cartas/paquetes | Si                   |
| White LED Module               | Iluminación del interior                  | Si                   |
| RGB LED Module                 | Bloqueo y desbloqueo del buzón            | Si                   |
| 9G Servo Motor                 | Bloqueo y desbloqueo del buzón            | Si                   |
| Collision Sensor               | Bloqueo y desbloqueo del buzón            | Si                   |
| 4x3/4x4 Membrane Keypad Module | Bloqueo y desbloqueo del buzón            | No                   |
| RC522 RFID Module              | Bloqueo y desbloqueo del buzón            | No                   |
| Collision Sensor               | Conteo de cartas/paquetes                 | Si                   |
| Digital IR Receiver Module     | Conteo de cartas/paquetes                 | Si                   |
| Digital IR Transmitter Module  | Conteo de cartas/paquetes                 | Si                   |

