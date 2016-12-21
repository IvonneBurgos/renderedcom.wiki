# Instalación

## Server

1. Descargar y desempaquetar el paquete de [instalación](https://sourceforge.net/projects/cgru/files/2.1.0/) para Ubuntu 14.04 LTS.
1. Abrir la consola de Linux e ingresar a la carpeta.
1. Escribir `sudo ./install_afserver.sh`
1. Luego `sudo ./install_cgru.sh`

## Render

Para las máquinas que van a funcionar como esclavos de renderización. Deben tener instalado Blender previamente

### Ubuntu
1. Descargar y desempaquetar el paquete de [instalación](http://cgru.info/downloads) para Ubuntu 14.04 LTS.
1. Abrir la consola de Linux e ingresar a la carpeta.
1. Escribir `sudo ./install_afrender.sh`
1. Luego `sudo ./install_cgru.sh`

### Windows

# Configuración
## Server
### Archivos de Configuración
1. Crear un archivo `config.json` en `opt/cgru` con la siguiente información
`{"cgru_config":{

	"af_servername":"127.0.0.1" (su ip, en este caso es la loopback porque es una prueba local),
	"":""
}}`
### Variables de Entorno
Hay algunas variables de entorno se establecieron en el servidor para hacer posible la comunicación entre la aplicación y Afanasy



## Render
### Ubuntu
### Windows

