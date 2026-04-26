# Práctica Red Team - Francisco Molina

## Ejercicio 1

```

El objetivo de este ejercicio es realizar una planificación y un primer reconocimiento para dar una aproximación de tiempo y definir objetivos sobre una empresa concreta (a vuestra elección). 

El alumno deberá, en primer lugar, seleccionar una empresa y realizar una investigación previa sobre ella. Para completar correctamente el ejercicio se deberá exponer el proceso seguido, así como documentar las acciones y resultados obtenidos para la identificación de al menos los siguientes tipos de activos:

- Nombres / Empresas incluidas para la empresa matriz
- Sistemas autónomos
- Rangos de red
- Dominios
- Subdominios

Remarcar que en el proceso de enumeración de subdominios no será necesario desarrollar las pruebas sobre todos debido al tiempo que puede implicar, pero al menos deberá realizarse sobre los 5-10 dominios principales.

Una vez hecho esto realizar una planificación del ejercicio (objetivos, alcance, diseño, etc.).

Posteriormente el alumno deberá priorizar los activos identificados para desarrollar el proceso de enumeración tanto pasiva como activa, y posteriormente analizar potenciales vectores de acceso (sin desarrollar pruebas activas agresivas o intentos de explotación de vulnerabilidades).

```

La empresa elegida para este ejercicio ha sido Roblox, la popular plataforma de videojuegos.

Se ha explorado el dominio principal **roblox.com** en busca de subdomios solamente con la herramienta **shuffledns** encontrando 1413 subdominios.

Esos subdominios los perfilé usando **dnsx** con:

`dnsx -l ../domains.txt -recon -silent -resolvers ../shuffledns/resolvers-community.txt -ro > dnsx.txt`

Con eso, encontré los siguientes activos:

- 10.2.255.55
- 10.2.255.56
- 10.2.255.57
- 10.2.255.58
- 10.2.255.59
- 10.2.255.60
- 10.2.255.61
- 10.2.255.62
- 208.185.173.33
- 208.185.173.32
- 208.185.173.12
- 208.185.173.145
- 208.185.173.107
- 208.185.173.148
- 50.232.73.155
- 64.125.149.163

Lancé masscan con los 1000 puertos más habituales contra estas IPs y no obtuve ningún resultado, pero ya que no eran muchas, lancé nmap, también con los 1000 puertos más habituales y obtuve que el puerto 113 estaba activo en la ip 50.232.73.155. El resto de IPs no respondían con nada, así que podrían ser antigüas máquinas o direcciones internas.

Al obtener que 50.232.73.155 estaba vivo y con el puerto 113 levantado, dedicí buscar todos los puertos con nmap (nmap --top-ports 1000 -sV -iL ../servers.txt -T4 -oN nmap_top1000.txt) con detección de servicios y versiones contra ese host y encontré activo también el puerto 10443 (nmap -p- -sV 50.232.73.155 -oN nmap.txt):

![Resultado Nmap](img/resultado_nmap.png)

Nmap no supo identificar el servicio, pero al terminar en 443 pensé si podría ser un servicio web, así que probé y si, había un panel de administración detrás:

![Panel de administración](img/panel_administracion_encontrado.png)


## Ejercicio 2

```
Se debe de construir un laboratorio con los siguientes elementos:

- Máquina Windows 10
- Máquina Linux (C&C)

Las dos maquinas deben de estar en la misma red y tener visibilidad entre ellas. Posteriormente, se tendrá que instalar un Command and Control y llegar a infectar la maquina Windows 10.

Se puede desactivar el antivirus pero se tendrá en cuenta para la nota el caso de que se llegue a infectar la maquina con el antivirus activado.

El objetivo sería poder construir un laboratorio de pruebas y saber montar un Command and Control para su uso posterior.

Se deberá entregar un informe técnico explicando que se ha hecho.
```

Bueno, aquí lo he hecho un poco diferente:

![Topologia laboratorio](img/topologia-laboratorio.png)

Dado que ya dispongo de un servidor para mis cosas en mi red local, he instalado ahí **Havoc teamserver** y, como dispongo de un DNS local como es **PiHole**, le he dado apariencia real.

### Búsqueda de dominio

Lo primero que he hecho es usar **expiexpireddomains.net** y he filtrado por dominos .es disponibles que en algún momento hayan tenido contenido.

Encontré **creavita.es** y busqué si había tenido contenido mediante **Wayback Machine**:

![Wayback Machine](img/web_creavita_wayback_machine.png)

Y comprobé si estaba disponible para comprar:

![Dominio disponible](img/dominio_disponible.png)

En lugar de comprarlo realmente, he dado de alta en mi DNS local el dominio **creavita.franciscomoma.link** y he replicado el contenido extraído de **Wayback Machine**:

![Web Replicada](img/web_replicada.png)

### Instalación en el servidor

Vamos con la instalación del servidor. 

He optado por la instalación de **Havoc teamserver** usando **Docker**. El el repositorio de **Havoc** hay un **Dockerfile** disponible dentro de **teamserver**, pero de base no funciona. Adjunto en este repositorio el **Dockerfile** corregido. Básicamente he cambiado la imagen base de **Golang** y, en lugar de clonar de nuevo el repositorio al hacer la construcción de la imagen, hago un *COPY*.

![Docker Compose Havoc](img/docker-compose-havoc.png).

Al definir el servicio en **Docker Compose**, solo estoy mapeando el puerto del propio **Teamserver**, pero no mapeo el puerto 80 ni el 443 para el *command and control*. El ese tráfico irá a través de la red de **Docker**:

![Configuración NGINX](img/configuracion_nginx.png)

Así, el tráfico web que entre por **creavita.franciscomoma.local/enredaderas** será retransimitido hacia el contenedor **havoc** de manera interna.


### Configuración de Havoc

![HAVOC Funcionando en Docker](img/Havoc-docker.png)

Una vez con el contenedor de **Havoc** en funcionamiento, ya puedo conectar desde el cliente que tengo corriendo en mi portátil a través de 192.168.1.2:40056

![Conexión Cliente](img/conexion_cliente.png)

El listener hay que crearlo indicando el nombre de dominio en lugar de usar 192.168.1.2 porque ahí está escuchando **NGINX** y necesita el nombre para distribuir el tŕafico:

![Creación listener HAVOC](img/creacion_listener_havoc.png)

Ahí se ve que el host es 0.0.0.0 para que acepte el tráfico que proviene de cualquier parte, el host es **creavita.franciscomoma.link** y la URI es **/enredaderas**, información que dimos de alta anteriormente en **NGINX**.


### Probando payloads

He probado con dos payloads, el más sencillo que es un .exe y posteriormente he usado un **Windows Shellcode** inyectado en **Discord** aprovechando una vulnerabilidad en las aplicaciones **Electron** (aplicaciones web empotradas como aplicaciones de escritorio).

![Creación payload Windows Shellcode](img/creacion_payload_havoc.png)

Con esto se obtiene un .bin, del cual extraeremos todo su contenido hexadecimal con HxD en Windows y lo almacenamos en **index.js** de **Discord**. Para acceder a ese contenido, primero hay que descomprimir también el archivo **app.asar** que contiene toda la aplicación web:

![Inyección Payload](img/inyeccion_payload.png)

He reducido al máximo las capturas, en esta se ve que he descomprimido **app.asar** y el contenido inyectado. Posteriormente se recomprime en un nuevo **app.asar**.

Aquí muestro **Discord** corriendo con el antivirus funcional:

![Windows 11 infectado](img/windows_11_infectado.png)

Y aquí la demostración de que el payload funcionó correctamente:

![Payload Discord Funcionando](img/payload_discord_funcionando.png)

Véase que he resaltado el PID del proceso de **Discord** para demostrar que la infección fue exitosa.


