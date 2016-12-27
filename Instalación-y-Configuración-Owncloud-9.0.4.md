### Requisitos
En una máquina corriendo Ubuntu 14.04 previamente instalar los módulos requeridos y recomendados, que incluye Apache y MariaDB, usando los siguientes comandos en una terminal:

     apt-get install apache2 mariadb-server libapache2-mod-php5
     apt-get install php5-gd php5-json php5-mysql php5-curl
     apt-get install php5-intl php5-mcrypt php5-imagick

### Instalación
1. Descargar [Owncloud](https://download.owncloud.org/community/owncloud-9.0.4.tar.bz2) 
1. Verificar el MD5 o SHA256

```
md5sum -c owncloud-x.y.z.tar.bz2.md5 < owncloud-x.y.z.tar.bz2
sha256sum -c owncloud-x.y.z.tar.bz2.sha256 < owncloud-x.y.z.tar.bz2
md5sum  -c owncloud-x.y.z.zip.md5 < owncloud-x.y.z.zip
sha256sum  -c owncloud-x.y.z.zip.sha256 < owncloud-x.y.z.zip
```

1. Verificar PGP signature

```
wget https://download.owncloud.org/community/owncloud-x.y.z.tar.bz2.asc
wget https://owncloud.org/owncloud.asc
gpg --import owncloud.asc
gpg --verify owncloud-x.y.z.tar.bz2.asc owncloud-x.y.z.tar.bz2
```
### Configuración