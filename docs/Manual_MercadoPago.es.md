



# MercadoPago
  
Modulo para interactuar con Mercado Pago desde Rocketbot.  

*Read this in other languages: [English](Manual_MercadoPago.md), [Português](Manual_MercadoPago.pr.md), [Español](Manual_MercadoPago.es.md)*
  
![banner](imgs/Banner_MercadoPago.jpg)
## Como instalar este módulo
  
Para instalar el módulo en Rocketbot Studio, se puede hacer de dos formas:
1. Manual: __Descargar__ el archivo .zip y descomprimirlo en la carpeta modules. El nombre de la carpeta debe ser el mismo al del módulo y dentro debe tener los siguientes archivos y carpetas: \__init__.py, package.json, docs, example y libs. Si tiene abierta la aplicación, refresca el navegador para poder utilizar el nuevo modulo.
2. Automática: Al ingresar a Rocketbot Studio sobre el margen derecho encontrara la sección de **Addons**, seleccionar **Install Mods**, buscar el modulo deseado y presionar install.  


## Descripción de los comandos

### Acceso
  
Ingrese el token de acceso
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|Token de Acceso|| |
|Timeout opcional (segundos)|Tiempo máximo para establecer la conexión con Mercado Pago, en segundos. Por defecto 30 segundos.|30|

### Buscar pagos
  
Obtenga los identificadores de todos los pagos
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID de referencia externa|| |
|Criterios|| |
|Ordenar|| |
|Variable|| |

### Obtener Pago
  
Obtiene detalles del pago desde un id obtenido en el comando buscar pagos
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID de pago|| |
|Variable|| |
