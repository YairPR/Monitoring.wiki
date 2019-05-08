## Configurando entorno Grafana - Telegraf - InfluxDB

Infraestructura usada para la instalación de los componentes:\
PaaS : AWS EC2
* OS: Ubuntu Server 16.04.6 LTS (Xenial Xerus)

### Grafana

### Instalando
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

### Configuración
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
`Custom TCP Rule ` `TCP        3000        0.0.0.0/0`

### Iniciando
```
http://localhost:3000/
http://[IP-Server]:3000/
```
Usuario: admin\
Clave: admin

Mas información: [https://grafana.com/docs/guides/getting_started/](https://grafana.com/docs/guides/getting_started/)