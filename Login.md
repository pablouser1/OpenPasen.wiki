Vamos a empezar con el login:
* Subdirectorio: /login
* Tipo de request: POST
* Content Type: application/x-www-form-urlencoded
* Body/query: p={"version":"11.9.1"}&USUARIO=**TUNOMBREDEUSUARIO**&CLAVE=**TUCONTRASEÑA**

Nota: Creo que el p=... sirve para mandar la versión de iPasen que utilizas, supongo que sirve para que el servidor de o no de información dependiendo de tu versión.

Con esto conseguiremos una respuesta del servidor en JSON, como con todas las requests. Además, recibimos dos cookies, SenecaP y JSESSIONID. Estas cookies se usarán como autorización para poder realizar las solucitudes que necesiten de permisos de usuario.

Además, estas cookies caducan, por lo que tienes que volver a iniciar sesión para poder tener unas funcionales, no sé exactamente el tiempo que duran, pero no duran más de un día seguro.