Para añadir la colección de *endpoints* a Postman debemos seguir los siguientes pasos:

1) Ir al [Swagger UI](home#swagger) del caso de uso y **hacer click en el enlace de la API**
   
   
2. Ese enlace abre una nueva pestaña con un texto en formato JSON. Se debe copiar el contenido en un bloc de notas y guardarlo con la **extensión .json**
   
   

3. Por último, importamos el fichero en Postman. Para ello, nos dirigimos a ***Import>File>Upload Files*** y seleccionamos el documento previamente guardado.
   
   

#### BaseURL y Certificados

Una vez importada la colección, se debe comprobar que la *baseUrl* que existe en la colección es correcta. Después, añadir los certificados correspondientes.

1) Para comprobar la baseURL, debemos ir a ***Collections>nombre del API importado>Variables>baseUrl*** y comprobar en **INITIAL VALUE** y en **CURRENT VALUE** que la dirección es correcta
   
   

2) Para seleccionar los certificados necesarios, debemos ir a ***File>Settings>Certificates>Add Certificate*** y rellenar los campos con la URL del Host, el puerto, los archivos correspondientes del certificado y una contraseña si aplica
   
   
