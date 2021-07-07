Para añadir la colección de *endpoints* a Postman debemos seguir los siguientes pasos:

1) Ir al [Swagger UI](home#swagger) del caso de uso y **hacer click en el enlace de la API**
   
   <img src="https://i.loli.net/2021/07/07/pJfa7EsCglVQ8Mt.jpg" title="" alt="1.jpeg" width="373">
2. Ese enlace abre una nueva pestaña con un texto en formato JSON. Se debe copiar el contenido en un bloc de notas y guardarlo con la **extensión .json**
   
   <img src="https://i.loli.net/2021/07/07/BI3SQhbTGFiMnyz.jpg" title="" alt="2.jpeg" width="403">

3. Por último, importamos el fichero en Postman. Para ello, nos dirigimos a ***Import>File>Upload Files*** y seleccionamos el documento previamente guardado.
   
   <img src="https://i.loli.net/2021/07/07/dz27xFmOAcZB4Ne.jpg" title="" alt="3.jpeg" width="385">
   
   <img src="https://i.loli.net/2021/07/07/o17DES6N8sMhfme.jpg" title="" alt="4.jpeg" width="384">

#### BaseURL y Certificados

Una vez importada la colección, se debe comprobar que la *baseUrl* que existe en la colección es correcta. Después, añadir los certificados correspondientes.

1) Para comprobar la baseURL, debemos ir a ***Collections>nombre del API importado>Variables>baseUrl*** y comprobar en **INITIAL VALUE** y en **CURRENT VALUE** que la dirección es correcta. En este caso, la baseURL será *cmobility30.es*
   
   <img title="" src="https://i.loli.net/2021/07/07/pxFEUmRWgNSVdvP.jpg" alt="5.jpeg" width="589">

2) Para seleccionar los certificados necesarios, debemos ir a ***File>Settings>Certificates>Add Certificate*** y rellenar los campos con la URL del Host (cmobility30.es), el puerto (443) y el archivo .pfx del certificado.
   
   <img src="https://i.loli.net/2021/07/07/bxUJSckhgTCRrFo.jpg" title="" alt="6.jpeg" width="465">
