# Introducción

Render EDCOM es una aplicación que provee un software como servicio y permite la renderización en la nube (también conocido como "Render como servicio" o en inglés: "Render as a Service" - RaaS), a través de herramientas de código libre como son: OwnCloud 9.0.4 [[1](https://owncloud.org/)], Afanasy [[2](http://cgru.info/afanasy/afanasy)], Blender [[3](https://www.blender.org/)] y OpenStack [[4](https://www.openstack.org/)].   

Adicionalmente cuenta con un visor que permite ver los avances del proceso de renderización a través de la nube, denominado [Mis Trabajos] (https://github.com/IvonneBurgos/mistrabajos/wiki).

* OwnCloud, es una herramienta que permite la sincronización entre el cliente y el servidor (ubicado en la nube).
* Afanasy, es una herramienta de control de procesamiento remoto, que se encarga de procesar diferentes frames (o partes de un frame) en varios ordenadores simultáneamente.
* Blender es un herramienta de 3D, dedicado especialmente al modelado, iluminación, renderizado, animación y creación de gráficos.
* OpenStack, proyecto de computación en la nube para proporcionar una infraestructura como servicio (IaaS). 


## Características
* Lista los archivos .blend que el usuario ha guardado en su repositorio.
* Elección del rango de frames a renderizar de un archivo.
* Nombre de escena con identificador único de fecha y hora.

## Sistema Operativo 
Se ha realizado pruebas utilizando:
* Ubuntu 14.04, 64 bits

## Lenguajes de Desarrollo
La aplicación está desarrollada con:
* PHP 5.5.9
* Javascript

