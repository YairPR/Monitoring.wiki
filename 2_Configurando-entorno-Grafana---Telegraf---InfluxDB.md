## Configurando entorno Grafana - Telegraf - InfluxDB

Infraestructura usada para la instalación de los componentes:\
PaaS : AWS EC2
* OS: Ubuntu Server 16.04.6 LTS (Xenial Xerus)

### Grafana

#### Instalación
Hay varios métodos para instalar y puedes elegir el que mejor te acomode en la documentación oficial:

[https://grafana.com/docs/installation/debian/](https://grafana.com/docs/installation/debian/)

Particularmente lo instale de la siguiente manera:
1. Actualizar lista de paquetes\
`apt-get update && apt-get upgrade`
2. Descargar Grafana (/tmp en mi caso)\
`wget https://dl.grafana.com/oss/release/grafana_6.1.6_amd64.deb`
3. Instalar el paquete\
`sudo dpkg -i grafana_6.1.6_amd64.deb`
Error durante la instalación:
```
root@ip-172-31-30-115:/tmp# dpkg -i grafana_6.1.6_amd64.deb
Selecting previously unselected package grafana.
(Reading database ... 51356 files and directories currently installed.)
Preparing to unpack grafana_6.1.6_amd64.deb ...
Unpacking grafana (6.1.6) ...
dpkg: dependency problems prevent configuration of grafana:
grafana depends on libfontconfig; however:
Package libfontconfig is not installed.
```
**Solución:**
Forzar la instalación
`sudo apt-get -f install`

4. Continuar con la instalación\
```
root@ip-172-31-30-115:/tmp# sudo dpkg -i grafana_6.1.6_amd64.deb\
(Reading database ... 53441 files and directories currently installed.)\
Preparing to unpack grafana_6.1.6_amd64.deb ...\
Unpacking grafana (6.1.6) over (6.1.6) ...\
Setting up grafana (6.1.6) ...\
Restarting grafana-server service... OK\
Processing triggers for ureadahead (0.100.0-19.1) ...\
Processing triggers for systemd (229-4ubuntu21.21) ...\
```

#### Configuración
Conexion por localhost en el puerto 3000 por defecto si la conxion es de manera remota tiene que configurar el archivo `/etc/hosts` y poner la IP que corresponda a su servidor.

```
vi /etc/hosts
127.0.0.0 localhost
```
Cambiar por:\
`xx.xx.xx.xx localhost`

Archivo de configuración en: /etc/grafana/grafana.ini editar en la sección "server" la linea http_addr y colocar la IP de su servidor de grafana.

```
#################################### Server ####################################
[server]
# Protocol (http, https, socket)
;protocol = http

# The ip address to bind to, empty will bind to all interfaces
;http_addr = 52.xx.35.xxx

# The http port  to use
;http_port = 3000

# The public facing domain name used to access grafana from a browser
;domain = localhost
```

En mi caso en AWS tuve que editar el security group en la consola EC2>NETWORK & SECURITY>Security Groups\
Agregar la regla en Inbound y Outbound para el puerto 3000\
`Type               Protocol   Port Range  Source      Description`\
`Custom TCP Rule ` `TCP        3000        0.0.0.0/0`\
`sudo service grafana-server restart`

#### Iniciando
```
http://localhost:3000/
http://[IP-Server]:3000/
```
Usuario: admin\
Clave: admin

Mas información: [https://grafana.com/docs/guides/getting_started/](https://grafana.com/docs/guides/getting_started/)

***

### InfluxDB

#### Instalación

El primer paso a dar consiste en instalar la serie de tiempo influxdb en el sistema.\
Paso 1\
`sudo curl -sL https://repos.influxdata.com/influxdb.key | sudo apt-key add –`\

![https://github.com/YairPR/Monitoring/blob/master/step_01.jpg](https://github.com/YairPR/Monitoring/blob/master/step_01.jpg)

Tambien puede seguir los pases en la documentación oficial:\

[https://docs.influxdata.com/influxdb/v1.7/introduction/installation/](https://docs.influxdata.com/influxdb/v1.7/introduction/installation/)

Paso 2\
Ahora, vamos a añadir el repositorio de influxdata:\
`source /etc/lsb-release`
`echo "deb https://repos.influxdata.com/${DISTRIB_ID,,} ${DISTRIB_CODENAME} stable" | sudo tee /etc/apt/sources.list.d/influxdb.list`

Paso 3:\
Actualizar el repositorio con: `sudo apt update` si ya esta actualizado pasar al punto 4.

Paso 4\
Instalamos el paquete de influxdb con el siguiente comando:\
`sudo apt install influxdb -y`

ó Tambien
`Or if your operating system is using systemd (Ubuntu 15.04+, Debian 8+):

sudo apt-get update && sudo apt-get install influxdb
sudo systemctl unmask influxdb.service
sudo systemctl start influxdb`

Paso 5\
Después de que la instalación finalice, vamos a iniciar el servicio influxdb y habilitarlo para que se inicie cada vez durante el arranque del sistema con los siguientes comandos:\
```
sudo systemctl start influxdb
sudo systemctl enable influxdb
```
##Ante algún error si desea desinstalar\
`
Uninstall just influxdb-client
sudo apt-get remove influxdb-client
Which will remove just the influxdb-client package itself.

Uninstall influxdb-client and its dependencies
sudo apt-get remove --auto-remove influxdb-client
This will remove the influxdb-client package and any other dependant packages which are no longer needed.

Purging your config/data too
If you also want to delete your local/config files for influxdb-client then this will work.
sudo apt-get purge influxdb-client  
Or similarly, like this influxdb-client

sudo apt-get purge --auto-remove influxdb-client  
`

##Desinstalar INFLUXD

`$ sudo apt-get remove influxdb 
Uninstall influxdb including dependent package
If you would like to remove influxdb and it's dependent packages which are no longer needed from Ubuntu,

$ sudo apt-get remove --auto-remove influxdb 
Use Purging influxdb
If you use with purge options to influxdb package all the configuration and dependent packages will be removed.

$ sudo apt-get purge influxdb 
If you use purge options along with auto remove, will be removed everything regarding the package, It's really useful when you want to reinstall again.

$ sudo apt-get purge --auto-remove influxdb `

Paso 6\
Vamos a comprobar los puertos abiertos en Ubuntu:\
`netstat -plntu`\
Allí debemos asegurarnos que los puertos influxdb '8088' y '8086' estén en el estado ESCUCHAR.\
Para ver los parametros de configuración de influxdb\
`influxdb config`

#### Configuración

#### Cómo crear base de datos y usuario de InfluxDB en Ubuntu Linux\
Con el fin de almacenar todos los datos de los agentes de telegraf, será necesario configurar la base de datos y el usuario de influxdb en el sistema. InfluxDB cuenta con la herramienta CLI denominada influx la cual permite interactuar con el servidor InfluxDB.

Paso 1\
El comando Influx nos da acceso a la base de datos:
`Influx`
Esto nos concede el acceso a la base de datos:
![https://github.com/YairPR/Monitoring/blob/master/tempsnip.png](https://github.com/YairPR/Monitoring/blob/master/tempsnip.png)

Paso 2\
Allí vamos a añadir lo siguiente para crear la base de datos y el usuario para telegraf.

`create database telegraf`\
`create user telegraf with password 'contraseña'`

Esto creara un usuario telegraf con la contraseña que asignemos. Si deseamos comprobar la base de datos creada junto a su usuario ejecutamos:\
```
show databases
show users
```

***

### Telegraf

Puesto que Telegraf ha sido creado por influxdata, la cual creo también influxdb; por ello, cuando se agregó la clave y el repositorio de influxdata al sistema, es posible instalar ambas aplicaciones.\

#### Instalación

Paso 1\
Para esto ejecutamos la siguiente línea:
`sudo apt install telegraf -y`

Paso 2\
Ahora vamos a iniciar el servicio de telegrafía y habilitarlo para que se inicie cada vez que se inicia Ubuntu:\
```
sudo systemctl start telegraf
sudo systemctl enable telegraf
```

Paso 3\
Para comprobar su estado ejecutamos la siguiente línea y podemos ver que su estado es activo y ejecutándose.\
`sudo systemctl status telegraf`
![https://github.com/YairPR/Monitoring/blob/master/telgf.JPG](https://github.com/YairPR/Monitoring/blob/master/telgf.JPG)

#### Configuración

Telegraf es un agente basado en complementos y cuenta con 4 tipos de complementos de concepto que son:
A través de los 'Plugins de entrada' para recopilar métricas.
Con los 'Plugins de procesador' para transformar, gestionar y filtrar métricas.
Tomando los ‘Complementos de adición' para crear y agregar métricas.
Con los 'Complementos de salida' con el fin de escribir métricas en múltiples destinos, incluido influxdb.

Paso 1\
Para configurarlo iremos al directorio respectivo así:\
`cd /etc/telegraf/`

Luego, renombraremos el archivo original:\
`mv telegraf.conf telegraf.conf.default`

Paso 2\
Ahora crearemos un archivo de configuración llamado telegraf.conf con algún editor de texto, en este caso con nano:\
`sudo vi telegraf.conf`\

```
ctrl+o = crea una nueva linea hacia abajo
tecla i= para insertar texto
tecla a= inserta texto una letra a la derecha
esc para blocquear pantalla
:x = para salir y guardar
```

En este nuevo archivo pegaremos la siguiente configuración:\

```
# Global Agent Configuration
[agent]
  hostname = "localhost"
  flush_interval = "15s"
  interval = "15s"
 
 
# Input Plugins
[[inputs.cpu]]
    percpu = true
    totalcpu = true
    collect_cpu_time = false
    report_active = false
[[inputs.disk]]
    ignore_fs = ["tmpfs", "devtmpfs", "devfs"]
[[inputs.io]]
[[inputs.mem]]
[[inputs.net]]
[[inputs.system]]
[[inputs.swap]]
[[inputs.netstat]]
[[inputs.processes]]
[[inputs.kernel]]
 
# Output Plugin InfluxDB
[[outputs.influxdb]]
  database = "telegraf"
  urls = [ "http://127.0.0.1:8086" ]
  username = "telegraf"
  password = "*********"
```
Paso 3\
Telegraf integra el comando telegraf con el fin de administrar la configuración, incluyendo la generación de la configuración.\
Para ello ejecutamos lo siguiente:
`telegraf config -input-filter cpu:mem:disk:swap:system -output-filter influxdb > telegraf.conf`\
`cat telegraf.conf`\
Luego de esto podemos reiniciar el servicio ejecutando:\
`sudo systemctl restart telegraf`\
Será posible validar la configuración de Telegraf ejecutando las siguientes líneas:\
```
sudo telegraf -test -config /etc/telegraf/telegraf.conf --input-filter cpu
sudo telegraf -test -config /etc/telegraf/telegraf.conf --input-filter net
sudo telegraf -test -config /etc/telegraf/telegraf.conf --input-filter mem
```
Hasta este punto se tiene configurado el entorno, ahora viene la integración de las herramientas para dar paso al TIG Stack.

