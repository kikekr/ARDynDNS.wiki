Aquí se describe el funcionamiento del servicio rest /devices/ y se detalla el formato que deben presentar las peticiones HTTP.

Los métodos permitidos en el servicio son POST y PUT, para creación y actualización de la información de los dispositivos respectivamente.

Para mayor seguridad, las peticiones al servicio rest deben incluír un API KEY, que será el resultado de aplicar un hash md5 a las cadenas "hostname" y "mac_address" concatenadas. Si se reciben varias peticiones de un mismo dispositivo con el api_key erróneo se generará una alerta.

Creación de dispositivos en base de datos:

POST /devices/:

```
{
	"hostname": "MiPc",
	"mac_address": "00:01:02:03:04:05",
	"api_key": "78f92f9fdf63ea7c0fcc92879467ccce"
}

```

Para la actualización de la información de los dispositivos, el formato es exactamente el mismo:

PUT /devices/:

```
{
	"hostname": "MiPc",
	"mac_address": "00:01:02:03:04:05",
	"api_key": "78f92f9fdf63ea7c0fcc92879467ccce"
}

```




