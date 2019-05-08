### Primer Dashboard
Continuando con la configuracion de TIG vamos a crear el dashboard donde visualizaremos la data obtenida por telegraf y almacenada en influxdb.

Paso 1\
Ahora, vamos a algún navegador y ejecutamos en una nueva pestaña la siguiente sintaxis:\
`http://Direcion_IP:3000/`\
Este será el entorno de Grafana y en primer lugar accedemos con el usuario y contraseña admin. Pulsamos en el botón "Login".\
![https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-44985900-1542794395.png](https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-44985900-1542794395.png)

Paso 2\
Al acceder veremos lo siguiente. Allí damos clic en el botón Add data source con el fin de añadir los recursos de la base de datos.\
![https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-18151100-1542794397_thumb.png](https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-18151100-1542794397_thumb.png)

Paso 3\
En la ventana desplegada ingresaremos lo siguiente en la sección Settings:
```
Name
influxdb
URL
http://localhost:8086/
```
![https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-74413100-1542794397.png](https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-74413100-1542794397.png)

Paso 4\
En la parte inferior en la sección InfluxDB Details ingresamos:\
 ```
Database
telegraf

User
telegraf

Password
'contraseña'
 ```

Pulsamos en el botón Save & Test para validar la configuración\
![https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-91667200-1542794397.png](https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-91667200-1542794397.png)

Paso 5\
El resultado será el siguiente:\
![https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-09240100-1542794398.png](https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-09240100-1542794398.png)


### Cómo configurar el tablero de Grafana en Ubuntu Linux

Una vez se haya agregado influxdb como fuente de datos al servidor Grafana, vamos a importar el tablero de Grafana basado en la configuración de los complementos de entrada de Telegraf.
 
Paso 1\
Grafana proporciona el repositorio de complementos y paneles de Grafana por medio de:
* Plugins de Grafana
* Grafana Dashboards

Para importar el panel de Grafana, daremos clic en el menú '+' en el panel izquierdo y allí pulsamos en la opción Import:\
![https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-28477800-1542794398.png](https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-28477800-1542794398.png)

Paso 2\
Ahora, iremos a la siguiente dirección web:\
[PANELES GRAFANA](https://grafana.com/dashboards/5955)

Allí pulsamos en el botón Copy the ID to Clipboard.\
 ![https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-42555900-1542794398.png](https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-42555900-1542794398.png)

Paso 3\
Automáticamente este será añadido en Grafana.\
Ahora, en la parte inferior, en el campo InfluxDB seleccionamos nuestra base de datos InfluxDB. Pulsamos en el botón "Import".\
![https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-62785000-1542794398.png](https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-62785000-1542794398.png)

Paso 4\
Luego de un momento podremos ver el registro que Grafana tomara del servidor:\
Podemos ver en detalle numerosos aspectos del servidor lo cual es de mucha utilidad para administradores y personal de soporte.\
![https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-75745600-1542794398_thumb.png](https://www.solvetic.com/uploads/monthly_11_2018/tutorials-19562-0-75745600-1542794398_thumb.png)

Asi culmina la configuración de este entorno donde aun se puede explorar muchas mas opciones con python, timescalebd, oracle, mysql, etc...
 
