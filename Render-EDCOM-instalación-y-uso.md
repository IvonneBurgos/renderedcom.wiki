# Requisitos

1. Agregar al usuario del server de Afanasy al grupo www-data.

1. Crear una carpeta dentro de Owncloud con el nombre de **Nube_Multimedia**
 ```
sudo -u www-data chown -R www-data:www-data /Nube_Multimedia
sudo -u www-data chmod -R 0750 /Nube_Multimedia
```
1. Habilitar la aplicación **External storage support** 
1. Ir a administración y establecer la carpeta **Nube_Multimedia** con Repositorio Local
![](https://drive.google.com/open?id=0B-vSHA5joYhdNUpmbV9LRkpFYTQ)
 

# Instalación
1. Clonar este repositorio en `var/Owncloud/apps`
1. Desde el usuario administrador de Owncloud habilitar la aplicación

# Uso
1. Seleccionar el archivo a renderizar


