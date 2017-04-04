En resumen:

En el servidor deben existir dos archivos de configuraciones con un archivo config.json:

1. En la carpeta /opt/cgru el archivo config.json debe tener sólo la configuración de la IP del servidor:
```
{"cgru_config":{
"":"Created by CGRU Keeper at Wed Apr 27 14:08:14 2016",
	"editor":"xterm -e nano \"%s\"",
	"af_servername":"192.168.19.131",
"":""
}}
```

2. En la carpeta /home