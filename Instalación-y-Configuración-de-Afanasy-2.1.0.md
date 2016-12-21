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
### Variables de Entorno
Hay algunas variables de entorno se establecieron en el servidor para hacer posible la comunicación entre la aplicación y Afanasy

### Archivos de Configuración
1. Crear un archivo `config.json` en `opt/cgru` con la siguiente información
`{"cgru_config":{
  "af_servername:" "su ip",
}}`
1. Duplicar el archivo `setup.sh` , cambiar el nombre a `setup_render.sh` y editar la línea `export CGRU_LOCATION=$PWD` por `export CGRU_LOCATION ='/opt/cgru'`
1. Crear el archivo `blenderjob.py` en `opt/cgru/afanasy/python` 

   #!/usr/bin/env python
   # Import afanasy python module ( must be in PYTHONPATH)
   import af, sys, json

# Load the data that PHP sent us
try:
    data = json.loads(sys.argv[1])
except:
    print "ERROR"
    sys.exit(1)

# Generate some data to send to PHP
result = {'status': 'Yes!'}
#folder = "/var/www/owncloud/" + data["folder"]

# Send it to stdout (to PHP)

# Create a job
job = af.Job(data["scene"])

job.setUserName(data["user"])
# Set maximum tasks that can be executed simultaneously
job.setMaxRunningTasks( 5)

# Create a block with provided name and service type
block = af.Block('blenderRender', 'blender')

# Set block tasks working directory
block.setWorkingDirectory('/var/www/owncloud/data/'+data["user"]+ 'files/'+data["directory"] + '/')

# Set block tasks command
block.setCommand('blender -b \"/var/www/owncloud/data/'+ data["user"]+'/files/'+data["file_path"]+'\" -o \"/var/www/owncloud/Nube_Multimedia/'+data["pathSave"]+'/img\" -s @#@ -e @#@ -j 1 -a')

# Set block tasks preview command arguments
block.setFiles(["/var/www/owncloud/Nube_Multimedia/"+data['pathSave']+"img"])

# Set block to numeric type, providing first, last frame and frames per host
block.setNumeric( data["frame_ini"], data["frame_fin"], 1)

# Add block to the job
job.blocks.append( block)

# Send job to Afanasy server
job.send()

#Imprimir un mensaje
print 'Trabajo renderizando'

print json.dumps(data)



## Render
### Ubuntu
### Windows

