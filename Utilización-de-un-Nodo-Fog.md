# Implementación y despliegue del Nodo Fog

Se ha implementado un Nodo Fog en una Raspberry Pi 4 junto con Docker, utilizando la herramienta Docker Compose para facilitar las tareas de despliegue y configuración de los servicios de Node-RED y Mosquitto necesarios.

El archivo Docker Compose utilizado se ubica en `despliegue/docker/fog.yml` y es el encargado de desplegar los contenedores Docker asociados al servicio de Mosquitto y Node-RED. Para desplegar el broker MQTT se utiliza la imagen proporcionada por Eclipse Mosquitto `eclipse-mosquitto:2` que configura un servicio Mosquitto. A su vez, en otro contenedor se despliega una imagen proporcionada por Node-RED `nodered/node-red:latest` que configura un servicio Node-RED. Los dos contenedores se despliegan conectados a una misma red docker para facilitar la comunicación entre ellos.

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

Una vez desplegado, ambos servicios quedan encendidos en sus respectivos puertos. Node-RED utiliza el puerto 1881 mientras que Mosquitto utiliza el 1884  y el 9002.

Para el acceso al Nodo Fog se han habilitado un par de direcciones web `fog.servergal.com.es` y `panel.servergal.com.es` que redirigen a la dirección IP correspondiente al nodo Fog, permitiendo acceder al este sin tener que modificar la dirección IP en el código.

En la siguiente imagen se muestra el flujo de Node-RED ejecutándose en local en la Raspberry Pi junto con los contenedores Docker en ejecución:
<div align="center">
<img src="https://github.com/user-attachments/assets/fd73761c-46f0-47ff-abc4-d5bf4c0ffa58" />
<div>Node-RED ejecutandose en Raspbian</div>
</div>

## Comprobación de funcionamiento

Para comprobar que el servicio de Node-RED tiene comunicación con el servicio de Mosquitto, se ha realizado una pequeña prueba de funcionamiento. Se ha implementado un flujo en Node-RED donde inyectamos una marca temporal y se envía a un tópico del servicio MQTT local, para recuperarlo desde Node-RED y mostrarlo mediante un nodo de debug.


Como se muestran en las siguientes imágenes, la prueba fue satisfactoria, pudiendo concluir que el Nodo Fog funciona de forma correcta.

<table>
<tr>
<td align="center">
  <img src="https://github.com/user-attachments/assets/85a3f2c3-62e6-4756-a2c4-c1f675a3ee3a" />
  <div>Implementación de nodos en Node-RED</div>
</td>
<td align="center">
  <img src="https://github.com/user-attachments/assets/a70af670-ee47-4e99-9705-95fbb1718b6d" />
  <div>Dirección del broker MQTT y tópico utilizado</div>
</td>
<td align="center">
  <img src="https://github.com/user-attachments/assets/40413894-992a-4e61-9e4b-b2caa9dd9524" />
  <div>Salida del nodo de debug</div>
</td>
</tr>
</table>

## Modificaciones en el código

Todos los códigos relativos a cada una de las placas han sido actualizados para intentar una conexión inicial con el Nodo Fog. En el caso de que la conexión con el broker MQTT del Nodo Fog no pueda ser establecida, pasamos a intentar conectar con el broker MQTT del Cloudlet.


## Implementación en el Node-RED del Nodo Fog

### Flujos de Node-RED
<table>
<tr>
<td align="center">
<img src="https://github.com/user-attachments/assets/ddf3d818-ccfe-4cc6-9363-f9a6eca9c386" />
<div>Flujos asociados a la placa #1</div>
</td>
<td align="center">
<img src="https://github.com/user-attachments/assets/e96332bf-9345-4658-b0dc-253d07ed5bda" />
<div>Flujos asociados a la placa #2</div>
</td>
</tr>
<tr>
<td align="center">
<img src="https://github.com/user-attachments/assets/97c1c840-afc3-4069-8644-5fd48e6d0b8c" />
<div>Flujos asociados a la placa #3</div>
</td>
<td align="center">
<img src="https://github.com/user-attachments/assets/76d60216-e2e9-4618-83ec-fae4d0aefafc" />
<div>Flujos asociados a la placa #4</div>
</td>
</tr>
</table>

### Datos recogidos en Node-RED
<table>
<tr>
<td align="center">
<img width="317" height="159" alt="screenshot_data_sended_by_rfid" src="https://github.com/user-attachments/assets/7bf97c50-0dc9-44d4-8933-182411b3bd78" />
<div>Datos recogidos de la placa #1</div>
</td>
<td align="center">
<img src="https://github.com/user-attachments/assets/f9a837e6-f3d4-46b1-8191-e960c897f7b7" />
<div>Datos recogidos de la placa #2</div>
</td>
</tr>
<td align="center">
<img src="https://github.com/user-attachments/assets/1d1f5245-38dd-44f2-a1da-6fd386e55f04" />
<div>Datos recogidos de la placa #3</div>
</td>
<td align="center">
<img width="45%" src="https://github.com/user-attachments/assets/a219f53c-c7ca-4c17-9ac1-a9ba0631c71c" />
<div>Datos recogidos de la placa #4</div>
</td>
</tr>
</table>

### Dashboard 2.0

Para permitir el control de los actuadores desde el Nodo Fog, se han añadido tres botones al dashboard de Node-RED. Junto con la funcionalidad ya presente, los botones permiten:
- **Desbloquear puerta**: Desbloquea el buzón mediante la actuación del servomotor. Debido a las limitaciones físicas, se considera que solo es posible desbloquearlo remotamente, pues el bloqueo solo puede realizarse cuando el buzón se encuentre en un estado adecuado para ello (puerta cerrada).
 
_Añadido en esta versión del buzón:_
- **Iluminar RGB**: Ilumina, del color seleccionado por el usuario, el LED RGB durante 5 segundos.
- **Encender/Apagar luz**: Enciende/Apaga la iluminación interior mediante la activación/desactivación del LED blanco del interior del buzón.

En la siguiente imagen se muestra el Dashboard 2.0 implementado en el Nodo Fog junto con los nuevos botones de control:
<div align="center">
<img src="https://github.com/user-attachments/assets/4f5f4a7c-3ac7-4780-875c-697321b3d38f" />
<div>Dashboard del Nodo Fog</div>
</div>

