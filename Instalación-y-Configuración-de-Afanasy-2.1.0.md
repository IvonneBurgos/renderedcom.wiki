# Instalación

## Server

1. Descargar y desempaquetar el paquete de [instalación](https://sourceforge.net/projects/cgru/files/2.1.0/) para Ubuntu 14.04 LTS.
1. Abrir la consola de Linux e ingresar a la carpeta.
1. Escribir `sudo ./install_afserver.sh`
1. Luego `sudo ./install_cgru.sh`

## Render Slave

Requisitos:  Para las máquinas que van a funcionar como esclavos de renderización. Deben tener instalado Blender previamente. `sudo apt-get install blender`

### Ubuntu
1. Descargar y desempaquetar el paquete de [instalación](http://cgru.info/downloads) para Ubuntu 14.04 LTS.
1. Abrir la consola de Linux e ingresar a la carpeta.
1. Escribir `sudo ./install_afrender.sh`
1. Luego `sudo ./install_cgru.sh`
1. Iniciar CGRU - Afanasy (**Keeper**)desde las aplicaciones de Ubuntu.
1. Una vez iniciado CGRU-Afanasy, se debe registrar la ip del servidor

`CGRU -> AFANASY -> Set Server -> indicar la IP del servidor`

### Windows 
1. Descargar y desempaquetar el paquete de [instalación](https://sourceforge.net/projects/cgru/files/2.1.0/cgru.2.1.0.windows.zip/download) para Windows.
1. Descomprimir la carpeta y pegar el contenido (**cgru-Windows**) directamente en la ruta del disco local: **C:\cgru-windows.** 
1. Ejecutar **start.cmd**. Aparecerá **Keeper** en la lista de iconos de notificaciones. Hacer click derecho para obtener las opciones de menú.
1. `Click derecho -> Afanasy -> Set to Server -> indicar la IP del servidor`
1. Ejecutar **render.cmd** en el **Keeper** `Click derecho -> Afanasy -> Local Render`


***

_**Nota**_ 

Para probar el funcionamiento independiente de AFANASY, seguir los pasos hasta aquí y crear una carpeta compartida entre el servidor y los esclavos de renderización para guardar las imágenes procesadas.

# Configuración
Esta configuración es necesaria para el trabajo con Owncloud.
## Server
### Variables de Entorno
Hay algunas variables de entorno se establecieron en el servidor para hacer posible la comunicación entre la aplicación y Afanasy.

Editar `sudo nano envvars` en `etc/apache2`. Al final del archivo agregar:
* `export CGRU_LOCATION="/opt/cgru"`
* `export CGRU_PYTHON="${CGRU_LOCATION}/lib/python"`
* `export PYTHONPATH="${CGRU_PYTHON}"`

### Archivos de Configuración
1. Crear un archivo `config.json` en `opt/cgru` con la siguiente información
`{"cgru_config":{
  "af_servername:" "su ip",
}}`
1. Duplicar el archivo `setup.sh` , cambiar el nombre a `setup_render.sh` y editar la línea `export CGRU_LOCATION=$PWD` por `export CGRU_LOCATION ='/opt/cgru'`
1. Crear el archivo `blenderjob.py` en `opt/cgru/afanasy/python` . Descargar [aquí](https://drive.google.com/open?id=0B-vSHA5joYhdQjN6NFBuaEJ1Wnc)

