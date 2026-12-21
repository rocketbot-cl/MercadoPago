<<<<<<< HEAD




# MercadoPago
  
Modulo para interactuar con Mercado Pago desde Rocketbot.  

*Read this in other languages: [English](Manual_MercadoPago.md), [Português](Manual_MercadoPago.pr.md), [Español](Manual_MercadoPago.es.md)*
  
![banner](imgs/Banner_MercadoPago.jpg)
## Como instalar este módulo
  
Para instalar el módulo en Rocketbot Studio, se puede hacer de dos formas:
1. Manual: __Descargar__ el archivo .zip y descomprimirlo en la carpeta modules. El nombre de la carpeta debe ser el mismo al del módulo y dentro debe tener los siguientes archivos y carpetas: \__init__.py, package.json, docs, example y libs. Si tiene abierta la aplicación, refresca el navegador para poder utilizar el nuevo modulo.
2. Automática: Al ingresar a Rocketbot Studio sobre el margen derecho encontrara la sección de **Addons**, seleccionar **Install Mods**, buscar el modulo deseado y presionar install.  
=======
# MercadoPago
  
Modulo para trabajar con MercadoPago  

*Read this in other languages: [English](Manual_MercadoPago.md), [Español](Manual_MercadoPago.es.md).*
  
![banner](imgs/Banner_MercadoPago.png)
## Como instalar este módulo
  
__Descarga__ e __instala__ el contenido en la carpeta 'modules' en la ruta de Rocketbot.  

>>>>>>> origin/qa


## Descripción de los comandos

### Acceso
  
Ingrese el token de acceso
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
<<<<<<< HEAD
|Token de Acceso|| |
|Timeout opcional (segundos)|Tiempo de espera para las solicitudes a Mercado Pago, en segundos. Por defecto 60 segundos.|60|
=======
|Token de Acceso|Token de acceso de MercadoPago|token|
>>>>>>> origin/qa

### Buscar pagos
  
Obtenga los identificadores de todos los pagos
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
<<<<<<< HEAD
|ID de referencia externa|| |
|Criterios|| |
|Ordenar|| |
|Variable|| |
=======
|ID de referencia externa|ID de referencia externa del pago|id|
|Criterios|Criterios de búsqueda|criterio|
|Ordenar|Ordenar por|sort|
|Variable|Variable donde se guardarán los resultados|resultado|
>>>>>>> origin/qa

### Obtener Pago
  
Obtiene detalles del pago desde un id obtenido en el comando buscar pagos
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
<<<<<<< HEAD
|ID de pago|| |
|Variable|| |
=======
|ID de pago|ID del pago a buscar|id|
|Variable|Variable donde se almacenará el resultado|result|
>>>>>>> origin/qa
