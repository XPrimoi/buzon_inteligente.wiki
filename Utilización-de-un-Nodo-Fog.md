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