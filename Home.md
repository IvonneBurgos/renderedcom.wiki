``# Introducción

Render EDCOM, es una aplicación desarrollada para OwnCloud 9.0.4. Mediante esta aplicación, se envían trabajos a [Afanasy](http://cgru.info/afanasy/afanasy), una herramienta de control de procesamiento remoto, que se encarga de procesar diferentes frames en varios ordenadores simultáneamente. Además se conecta Mis Trabajos, que funciona como un visor de los trabajos en procesos y los finalizados.

Se probó de manera local con
* Ubuntu 14.04

## Características
* Lista los archivos .blend que el usuario ha guardado en su repositorio.
* Elección del rango de frames a renderizar de una archivo.
* Nombre de escena con identificador único de fecha y hora.

## Lenguajes de Desarollo
La aplicación está desarrollada con:
* PHP 5.5.9
* Javascript

Requerimientos
* [Instalar Owncloud 9.0.4 en Ubuntu 14.04](https://doc.owncloud.org/server/9.0/admin_manual/installation/source_installation.html#ubuntu-installation-label)
* [Instalar y  configurar Afanasy 2.1.0](https://github.com/IvonneBurgos/renderedcom/wiki/Instalaci%C3%B3n-y-Configuraci%C3%B3n-de-Afanasy-2.1.0)
