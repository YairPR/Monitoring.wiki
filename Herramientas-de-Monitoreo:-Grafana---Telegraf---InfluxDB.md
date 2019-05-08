## Dashboard con Telegraf + InfluxDB + Grafana

### Recolectando Datos
### Telegraf
Es parte del stack TICK de influxdata. Telegraf es un agente ligero de recolección de datos, escrito en Go, cuyo principal propósito es enviar telemetría del sistema o de la aplicación a InfluxDB.
Se encarga de recolectar todos los datos que le pasamos mediante el fichero de configuración, Telegraf colecciona el resultado de los outputs que tenemos configurados, como son CPU/RAM/LOAD o servicios como Nginx, MariaDB, etc.

### Almacenando Datos
### InfluxDB
Es una Time Series Database, por lo que hace lo que su nombre indica, guardar series de datos indexadas por tiempo. Además provee una API que nos permite realizar consultas por un interfaz REST.
Es donde Telegraf manda toda esta información, InfluxDB esta especialmente diseñado para almacenar de manera eficiente una cantidad importante de información, además se pueden definir periodos de retención de la información en caso de que tengamos un problema de performance

### Visualizando Datos
### Grafana
Es una herramienta multiplataforma hecha en software libre sirve para consultar y visualizar series de datos de forma «bonita». Es una herramienta muy potente, con un editor de consultas muy elaborado que te permite elegir entre las métricas que tengas registradas y realizar con ellas todo el tratamiento que necesites. Como origen de datos también tiene gran variedad, pudiendo elegir entre CloudWatch, ElasticSearch, Graphite, InfluxDB, OpenTSDB o Prometheus.

Del dicho al hecho: Wikidata, la enorme base de datos de conocimientos, editada en colaboración y que progresivamente va estructurando los artículos en la enciclopedia en línea Wikipedia, utiliza a [grafana.wikimedia.org](grafana.wikimedia.org) de manera pública para mostrar las ediciones realizadas hechas por los colaboradores con las “páginas” creadas y editadas en determinado periodo de tiempo.

Tambien cuenta con sus versiones cloud y enterprise, podemos tener una demo de los distintos dashboards [aquí](http://play.grafana.org/)

Para este escenario usaremos estas 3 herramientas aunque existen muchas mas como collectd, timescaledb, prometheus,etc.

### Esquema Lógico de la Infraestructura.

![](https://github.com/YairPR/Monitoring/blob/master/tig-monitor-logic.png)

