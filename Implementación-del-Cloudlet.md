## Implementación y despliegue del Cloudlet
Para la implementación del Cloudlet se ha utilizado un servidor linux, de forma que para simplificar el proceso se ha creado un docker-compose que contiene el broker mosquitto y el sistema de NodeRed.

Se ha dockerizado la implementación por facilidad de uso y de gestión de recursos del servidor y se ejecuta dentro de la carpeta `napiot`.
Esta carpeta es el nodo principal del árbol de carpetas compartidas del docker.
> **napiot**
> > **mosquitto**
> > > **config**
> > > **data**
> > > **log**
> > **nodered**
> > > **data**
> `docker-compose.yml`

El contenido del docker compose está disponible en `docker/docker-compose.yml`.

Con todo esto, ambos servicios quedan encendidos en sus respectivos puertos, 1880 para NodeRed; 1883 y 9001 para mosquitto. Para el acceso al servicio web se ha habilitado una web `nodered.servergal.com.es` de forma que se puede trabajar en el desde cualquier lugar con conexión a internet. 
Para comprobar el funcionamiento del servicio de mosquitto se ha añadido un nodo de conexión a un topic y un nodo debug para ver la información enviada por el topic. Al ejecutarlo y publicar por el topic `NAPIoT/P3` se recibe correctamente el payload de prueba del funcionamiento entre ambos. Lo mismo sucede si se utiliza el simulador de la Raspberry, se envía esa información por un topic y se recibe por el mismo a un nodo debug. 

## Cambios en el código