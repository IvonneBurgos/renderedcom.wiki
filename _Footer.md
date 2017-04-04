# En resumen:

## En el servidor deben existir dos archivos de configuraciones con un archivo config.json:

1. En la carpeta /opt/cgru el archivo config.json debe tener sólo la configuración de la IP del servidor:
```
{"cgru_config":{
"":"Created by CGRU Keeper at Wed Apr 27 14:08:14 2016",
	"editor":"xterm -e nano \"%s\"",
	"af_servername":"192.168.19.131",
"":""
}}
```

2. En la carpeta $HOME/.cgru/ el archivo config.json debe tener la configuración de las IP permitidas para conexión al servidor de afanasy.

```
{"cgru_config":{
"":"Created by CGRU Keeper at Wed Apr 27 14:08:14 2016",
	"editor":"xterm -e nano \"%s\"",
	"af_servername":"192.168.19.131",
        "af_ip_trust":["*.*","127.0.0.1","192.168.*","*:*","0:0:0:0:0:0:0:1","FC00:*","FD00:*"],
"":""
}}
```

## En los nodos esclavos deben existir un archivo de configuración en la carpeta $HOME/.cgru/config.json con la configución del pathsmap y la IP del servidor:

```
{"cgru_config":{
":"Created by CGRU Keeper at Wed Apr 27 14:08:14 2016",
	"af_servername":"192.168.19.131",
	"pathsmap":[
		["/home/afanasy/owncloud","/var/www/html/owncloud"]
	],
":"
}}

```


