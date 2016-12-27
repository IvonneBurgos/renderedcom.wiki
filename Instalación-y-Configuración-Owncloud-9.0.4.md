## Requisitos
En una máquina corriendo Ubuntu 14.04 previamente instalar los módulos requeridos y recomendados, que incluye Apache y MariaDB, usando los siguientes comandos en una terminal:

     apt-get install apache2 mariadb-server libapache2-mod-php5
     apt-get install php5-gd php5-json php5-mysql php5-curl
     apt-get install php5-intl php5-mcrypt php5-imagick

# Instalación

**1. Descargar [Owncloud](https://download.owncloud.org/community/owncloud-9.0.4.tar.bz2)**

**2. Verificar el MD5 o SHA256**

```
md5sum -c owncloud-x.y.z.tar.bz2.md5 < owncloud-x.y.z.tar.bz2
sha256sum -c owncloud-x.y.z.tar.bz2.sha256 < owncloud-x.y.z.tar.bz2
md5sum  -c owncloud-x.y.z.zip.md5 < owncloud-x.y.z.zip
sha256sum  -c owncloud-x.y.z.zip.sha256 < owncloud-x.y.z.zip

```

**3. Verificar PGP signature**
```
wget https://download.owncloud.org/community/owncloud-x.y.z.tar.bz2.asc
wget https://owncloud.org/owncloud.asc
gpg --import owncloud.asc
gpg --verify owncloud-x.y.z.tar.bz2.asc owncloud-x.y.z.tar.bz2

```
**4. Extraer el contenido del archivo**

`tar -xjf owncloud-x.y.z.tar.bz2`

**5. Copiar la carpeta en el directorio final.**

`cp -r owncloud /path/to/webserver/document-root`

# Configuración

## Apache Web Server

En Debian, Ubuntu y relativos, Apache se instala con configuración útil, por lo que sólo hay que crear  un archivo `/etc/apache2/sites-available/owncloud.conf` con las siguiente lineas, remplazando el _Directory_ y otras rutas con las suyas:

```
Alias /owncloud "/var/www/owncloud/"

<Directory /var/www/owncloud/>
  Options +FollowSymlinks
  AllowOverride All

 <IfModule mod_dav.c>
  Dav off
 </IfModule>

 SetEnv HOME /var/www/owncloud
 SetEnv HTTP_HOME /var/www/owncloud

</Directory>
```
Crear un symlink a `/etc/apache2/sites-enabled`:

`ln -s /etc/apache2/sites-available/owncloud.conf /etc/apache2/sites-enabled/owncloud.conf`

### Configuración adicional de Apache

* Para que Owncloud funcione correctamente, se debe habiliar el módulo `mod_rewrite`:

`a2enmod rewrite`

* Adicionalmente:

```
a2enmod headers
a2enmod env
a2enmod dir
a2enmod mime
```

## Habilitar SSL
Apache instlado bajo Ubuntu, ya viene configurado con un certificado simple. Todo lo que hay que hacer es habilitar el módulo ssl.

```
a2enmod ssl
a2ensite default-ssl
service apache2 reload
```
* Cambie los permisos del directorio de Owncloud al HTTP user

`chown -R www-data:www-data /var/www/owncloud/`

_**Más información:**_ [Manual](https://doc.owncloud.org/server/9.0/admin_manual/installation/source_installation.html#ubuntu-installation-label)
