##  Envío de trabajos
 
Los trabajos se envían a través de un cuadro de diálogo, en donde se establecen algunos parámetros necesarios para la renderización. Una vez iniciado Afanasy, hacer click en `CGRU-AFANASY -> Submit Job`

### Configuración de Escena

* **File**: Ruta del archivo.
* **Working Directory/Project**: Carpeta de trabajo, por defecto es la carpeta de la escena.
* **Output Images**: Ruta donde se van a guardar las imágenes.
* **Frames**: Rango de frames que se va a renderizar de la escena.
* **Node/Camera**: Houdini ROP, Nuke write node, Max, Maya camera to render, After FX composition.
* **Take/Layer/Pass/Batch**: Houdini take, SoftImage pass, Maya layer, Max batch to render, After FX render settings template.
* **Recent**: Guarda la configuración de trabajos enviados recientemente.
* **Start**: Enviar el trabajo al Afanasy Server.

### Configuración de trabajos de Afanasy

* **Name**: El nombre del trabajo. Por defecto Afanasy coloca el nombre de la escena.
* **Capacity**: El valor del atributo de capacidad de task. '-1' significa significa por defecto.
* **Priority**: El orden del trabajo en prioridad en la cola.
* **Maximum Running Tasks**: Número máximo de tasks a la vez.

**_Por defecto vacíos_**

* **Depend Mask**: Patrón de nombre de trabajo a esperar. 
* **Global**: espera trabajos de cualquier usuario.
* **Hosts Mask**: Patrón de nombre de render esclavos para utilizar. 
* **Exclude**: No trabajar con ciertos esclavos.
