



# Voximplant
  
Módulo para enviar SMS con Voximplant  

*Read this in other languages: [English](Manual_voximplant_.md), [Português](Manual_voximplant_.pr.md), [Español](Manual_voximplant_.es.md)*
  
![banner](imgs/Banner_voximplant_.png o jpg)
## Como instalar este módulo
  
Para instalar el módulo en Rocketbot Studio, se puede hacer de dos formas:
1. Manual: __Descargar__ el archivo .zip y descomprimirlo en la carpeta modules. El nombre de la carpeta debe ser el mismo al del módulo y dentro debe tener los siguientes archivos y carpetas: \__init__.py, package.json, docs, example y libs. Si tiene abierta la aplicación, refresca el navegador para poder utilizar el nuevo modulo.
2. Automática: Al ingresar a Rocketbot Studio sobre el margen derecho encontrara la sección de **Addons**, seleccionar **Install Mods**, buscar el modulo deseado y presionar install.  


## Descripción de los comandos

### Envía SMS
  
Envía SMS
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|Credenciales|Archivo de credenciales de VoxImplant|C:/Users/User/credentials.json|
|Número Origen|Número de origen|447443332211|
|Número Destino|Número de destino|56955555555|
|Mensaje|Mensaje a enviar|Esto es una prueba|
|Timeout opcional (segundos)|Tiempo máximo de espera de la respuesta de Voximplant, en segundos. Por defecto 60 segundos.|60|
  
![voximplant](example\voximplant.png)