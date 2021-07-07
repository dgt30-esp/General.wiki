Para añadir la colección de *endpoints* a Postman debemos seguir los siguientes pasos:

1) Ir al [Swagger UI](home#swagger) del caso de uso y **hacer click en el enlace de la API**
   
   <img src="https://i.loli.net/2021/04/27/bEX2hWIqvjVYCKo.jpg" title="" alt="1.jpg" width="384">
2. Ese enlace abre una nueva pestaña con un texto en formato JSON. Se debe copiar el contenido en un bloc de notas y guardarlo con la **extensión .json**
   
   <img src="https://i.loli.net/2021/04/27/5bjCRp3yzfuPODX.jpg" title="" alt="2.jpg" width="387">

3. Por último, importamos el fichero en Postman. Para ello, nos dirigimos a ***Import>File>Upload Files*** y seleccionamos el documento previamente guardado.
   
   <img src="https://i.loli.net/2021/04/27/KrjhySaEcT3g5Pb.jpg" title="" alt="3.jpg" width="385">
   
   <img src="https://i.loli.net/2021/04/27/WcusobM97JfDKmt.jpg" title="" alt="4.jpg" width="385">

#### BaseURL y Certificados

Una vez importada la colección, se debe comprobar que la *baseUrl* que existe en la colección es correcta. Después, añadir los certificados correspondientes.

1) Para comprobar la baseURL, debemos ir a ***Collections>nombre del API importado>Variables>baseUrl*** y comprobar en **INITIAL VALUE** y en **CURRENT VALUE** que la dirección es correcta. En este caso, la baseURL será *cmobility30.es*
   
   <img src="https://i.loli.net/2021/04/27/REjcUSxlH2MfstF.jpg" title="" alt="5.jpg" width="460">

2) Para seleccionar los certificados necesarios, debemos ir a ***File>Settings>Certificates>Add Certificate*** y rellenar los campos con la URL del Host (cmobility30.es), el puerto (443) y el archivo .pfx del certificado.
   
   <img title="" src="https://i.loli.net/2021/04/27/abEsqr71OdPlTML.jpg" alt="6.jpg" width="378">
