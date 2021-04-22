Para añadir un caso de uso a Postman, hay que seguir los siguientes pasos:

1) Ir al Swagger UI del caso de uso y **hacer click en el enlace de la API**
   
   <img title="" src="file:///C:/Users/mrabazo/AppData/Roaming/marktext/images/2021-04-22-11-59-48-image.png" alt="" width="402">
2. Ese enlace abre una página web, en la que se debe copiar el contenido en un bloc de notas y guardarlo con la **extensión .json**
   
   <img src="file:///C:/Users/mrabazo/AppData/Roaming/marktext/images/2021-04-22-12-00-03-image.png" title="" alt="" width="406">

3. Para importar esos datos en Postman, debemos dirigirnos a ***Import>File>Upload Files*** y seleccionamos el documento con extensión .json. Finalmente importamos el Swagger a Postman haciendo click en Import
   
   <img src="file:///C:/Users/mrabazo/AppData/Roaming/marktext/images/2021-04-22-12-00-42-image.png" title="" alt="" width="406">
   
   <img src="file:///C:/Users/mrabazo/AppData/Roaming/marktext/images/2021-04-22-12-00-59-image.png" title="" alt="" width="406">

#### BaseURL y Certificados

Para que funcione correctamente, debemos hacer dos cosas: comprobar que la baseURL es correcta y seleccionar los certificados necesarios:

1) Para comprobar la baseURL, debemos ir a ***Collections>nombre del API importado>Variables>baseUrl*** y comprobar en **INITIAL VALUE** y en **CURRENT VALUE** que la dirección es correcta
   
   <img src="file:///C:/Users/mrabazo/AppData/Roaming/marktext/images/2021-04-22-12-04-06-image.png" title="" alt="" width="482">

2) Para seleccionar los certificados necesarios, debemos ir a ***File>Settings>Certificates>Add Certificate*** y rellenar los campos con la URL del Host, el puerto, los archivos correspondientes del certificado y una contraseña si aplica
   
   <img src="file:///C:/Users/mrabazo/AppData/Roaming/marktext/images/2021-04-22-12-04-38-image.png" title="" alt="" width="485">
