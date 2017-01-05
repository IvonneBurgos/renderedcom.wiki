# Instalación

## Afanasy Server

1. Descargar y desempaquetar el paquete de [instalación](https://sourceforge.net/projects/cgru/files/2.1.0/) para Ubuntu 14.04 LTS.
1. Abrir la consola de Linux e ingresar a la carpeta.
1. Escribir `sudo ./install_afserver.sh`
1. Luego `sudo ./install_cgru.sh`
1. Iniciar CGRU - Afanasy (**Keeper**) desde las aplicaciones de Ubuntu.
1. Una vez iniciado CGRU-Afanasy, se debe registrar la IP del servidor:

`CGRU -> AFANASY -> Set Server -> indicar la IP del servidor o Loopback`

## Render Slave

Requisitos:  Para las máquinas que van a funcionar como esclavos de renderización. Deben tener instalado Blender previamente. `sudo apt-get install blender`

### Ubuntu
1. Descargar y desempaquetar el paquete de [instalación](http://cgru.info/downloads) para Ubuntu 14.04 LTS.
1. Abrir la consola de Linux e ingresar a la carpeta.
1. Escribir `sudo ./install_afrender.sh`
1. Luego `sudo ./install_cgru.sh`
1. Iniciar CGRU - Afanasy (**Keeper**) desde las aplicaciones de Ubuntu.
1. Una vez iniciado CGRU-Afanasy, se debe registrar la IP del servidor

`CGRU -> AFANASY -> Set Server -> indicar la IP del servidor`

### Windows 
1. Descargar y desempaquetar el paquete de [instalación](https://sourceforge.net/projects/cgru/files/2.1.0/cgru.2.1.0.windows.zip/download) para Windows.
1. Descomprimir la carpeta y pegar el contenido (**cgru-Windows**) directamente en la ruta del disco local: **C:\cgru-windows.** 
1. Ejecutar **start.cmd**. Aparecerá **Keeper** en la lista de iconos de notificaciones. Hacer click derecho para obtener las opciones de menú.

`Click derecho -> Afanasy -> Set to Server -> indicar la IP del servidor`

1. Ejecutar **render.cmd** en el **Keeper** 

`Click derecho -> Afanasy -> Local Render`

# Configuración

## Afanasy Server

1. Crear un archivo `config.json` en `opt/cgru` con la siguiente información

```
{"cgru_config":{
  "af_servername:" "su ip",
}}
```

## Render Slave



GitHub [CGRU - Afanasy](https://github.com/CGRU/cgru)
