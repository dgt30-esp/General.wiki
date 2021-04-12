# API REST

La documentación de esta API ofrece una descripción detallada de los
*endpoints* disponibles con ejemplos de las respuestas obtenidas, así como
información acerca del uso.

Algunas consideraciones previas a tener en cuenta son:

- La API utiliza **JSON Web Tokens** para la autentificación.

- Las peticiones de la API deben ser realizadas con **peticiones GET o
  POST** según el caso.

- Se pueden considerar todas las respuestas que no sean devueltas con
  un código HTTP 200 como un **error**.

- Todas las respuestas son devueltas en **formato JSON** excepto la
  autentificación por token que devuelve una cadena de texto plano.

Todas las peticiones que se realicen a la API deben ser enviadas a la
siguiente URL:

> Base URL: https://use-case-5-dev.cmobility30.es:8443/usecase5

## Versión

El versionado de la API se determina en la propia URL. Por ejemplo, para la
versión 1 obtendremos la siguiente URL:

> {baseUrl}/<mark>v1</mark>/XXXX

## Autentificación

- Como paso previo a la obtención del token, se debe poseer el certificado de seguridad y que la IP esté en la lista de permitidas.

- Para utilizar los *endpoints* de la API se debe obtener un **token** de acceso válido. Una vez se obtiene, se debe adjuntar en las cabeceras HTTP con cada petición que se realice.

- El **cn** del usuario registrado en el sistema debe ser enviado como parámetro.
  <u>{baseUrl}/v1/token?<mark>cn=prueba</mark></u>
  
  <img src="https://i.loli.net/2021/03/24/jAPwrbJnsd6e7zH.png" title="" alt="2021-03-24-13-25-45-image.png" data-align="center">

- Si la autentificación es válida, obtendrás un token válido que expira en un determinado tiempo. Cuando el token expira, se recibe un error **HTTP 400 – Bad Request** con la respuesta como en el siguiente ejemplo. Se debe solicitar un nuevo token para continuar realizando peticiones a la API.
  
  ```
  {
      "status": 400,
      "code": 6,
      "message": "Expired token received"
  }
  ```

- Para realizar peticiones a los *endpoints* de la API se debe adjuntar en las cabeceras de la petición un atributo en la cabecera (**Authorization**) y su valor será Bearer (el tipo de token obtenido) más el valor del token que has obtenido separado por un espacio. Por ejemplo:
  
  ```
  Bearer eyJhbGciOiJIUzUxMiJ9.eyJqdGkiOiJDTW9iaWxpdHkzLjAiLCJzdWIiOiJwcnVlYmEiLCJhdXRob3JpdGllcyI6WyJST0xFX1VTRVIiXSwiaWF0IoxNjE2NDIxMDYyLCJleHAiOjE2MTY0MjQ2NjJ9.N8KimN9_IgtjXX2Wv-rXLKK929mavlkaakxY_NzHVFgN9DWT8bqRVeTaBgL5GbzDfZSPZXDutoVwjdbTEx3FbA
  ```
  
  <img title="" src="https://i.loli.net/2021/03/24/N759fRtgE2PWn8h.png" alt="2021-03-24-13-21-32-image.png" data-align="center">

## Errores

Como se ha indicado anteriormente, todas las respuestas HTTP que no sean **200 – OK**, se pueden considerar **inválidas**. El formato de la respuesta de error es como el siguiente ejemplo:

```
{
    "status": 401,
    "code": 1,
    "message": "User not found or valid"
}
```

Estos errores tendrán tres categorías principales:

#### Error de Autentificación

- HTTP Status: **401 - Unauthorized**
  
  | Code | Message                 |
  | ---- | ----------------------- |
  | 1    | User not found or valid |

#### Error de Cliente

- HTTP Status: **400 - Bad Request**
  
  | Code | Message                                                             |
  | ---- | ------------------------------------------------------------------- |
  | 0    | Authenticate                                                        |
  | 2    | Entity ID not found                                                 |
  | 3    | Missing required property                                           |
  | 4    | The entity received cannot be proccessed                            |
  | 5    | Incorrect token received                                            |
  | 6    | Expired token received                                              |
  | 7    | There is an error with the token provided. Please request a new one |
  | 8    | No token received                                                   |
  | 9    | Required request body is missing                                    |
  | 10   | Event is marked as expired by timestamp                             |

#### Error de Servidor

- HTTP Status: **500 - Internal Server Error**
  
  | Code | Message        |
  | ---- | -------------- |
  | 11   | Internal error |
