# Conexión con la plataforma DGT3.0 a través de MQTT

## Requisitos

Será necesario cumplir los siguientes requisitos para establecer una conexión con la plataforma, de lo contrario se rechazará la conexión.
- Dar de alta la IP desde la que se solicita la conexión (Consumidor/Publicador)
- Obtener las credenciales MQTT (Usuario y contraseña)
- Obtener un ID de cliente

Para cumplir con estos requisitos será necesario ponerse en contacto con la plataforma DGT3.0 a través de soporte@cmobility30.es.

## Consideraciones

Para realizar la conexión al bróker MQTT es posible utilizar uno de los muchos lenguajes que disponen de librerías específicas para ello e incluso directamente con librerías como Mosquito MQTT.

En este caso, vamos a ver un ejemplo hecho con Java y SpringBoot.

Usaremos la librería _paho_  de eclipse para la conexión, para ello la incluiremos en un proyecto de Maven, agregando la siguiente dependencia:

```xml
<dependency>
     <groupId>org.eclipse.paho</groupId>
     <artifactId>org.eclipse.paho.client.mqttv3</artifactId>
     <version>1.2.5</version>
</dependency>
```

## Ejemplo consumidor MQTT
### Configuración del cliente

Al usar la librería, lo primero que debemos hacer para recibir mensajes de un bróker MQTT es obtener una implementación de la interfaz IMqttClient. Esta interfaz contiene todos los métodos requeridos por una aplicación para establecer una conexión con el servidor y recibir mensajes.

La librería viene de fábrica con dos implementaciones de esta interfaz, una asíncrona (MqttAsyncClient) y una síncrona (MqttClient). En nuestro caso, nos centraremos en la versión síncrona.

La configuración en sí es un proceso de dos pasos: primero creamos una instancia de la clase MqttClient y la conectamos al servidor, luego recibimos y manejamos los mensajes a través del canal MQTT. 

#### Creación de una nueva instancia de MQTT y conexión con el servidor

En primer lugar, crearemos un Bean con la configuración del broker MQTT. Para este ejemplo lo creamos en una clase de configuración.

Para conectar nuestra instancia haremos uso del método connect(), pasando opcionalmente una instancia MqttConnectOptions que nos permite personalizar algunos aspectos del protocolo.
En particular, podemos usar esas opciones para pasar información adicional como credenciales de seguridad, modo de recuperación de sesión, modo de reconexión, etc.
La clase MqttConnectionOptions expone esas opciones como propiedades simples que podemos establecer usando métodos de establecimiento normales. Solo necesitamos establecer las propiedades requeridas para nuestro escenario; las restantes asumirán valores predeterminados.

Formato URL: protocolo://url:puerto 
>ej: ssl://preproduction.cmobility30.es:8883

```java
@Bean
    public void enableMqtt() throws MqttException {
        try (MqttClient client = new MqttClient(
            URL,  //URL de la plataforma en el formato definido previamente (String)
            "client_read_XX",  
            new MemoryPersistence())) {

            MqttConnectOptions mqttConnectOptions = new MqttConnectOptions();
            mqttConnectOptions.setUserName(userDGT);   //Usuario proporcionado por la plataforma DGT3.0 (String)
            mqttConnectOptions.setPassword(passwordDGT.toCharArray());  //Contraseña proporcionada por la plataforma DGT3.0 (String)
            mqttConnectOptions.setCleanSession(false);   //Mantener el estado de la conexión
            mqttConnectOptions.setAutomaticReconnect(true);   //Reconectar en caso de fallo de la red

            client.connect(mqttConnectOptions);
            client.setCallback(listenerMq);   //Instancia de la clase que implementa "MqttCallback", detallado a continuación
            client.subscribe(topic);   //Tópico del que se recibirán mensajes

        } catch (MqttException e) {
            LOGGER.error("MQTTException: "+ e.getMessage());
        }
    }
```

#### Creación de un listener de MQTT

Será necesario crear una clase que implemente la clase "MqttCallback", nos servirá para recibir los mensajes por el canal MQTT previamente configurados. Este listener tendrá un aspecto parecido al siguiente:

```java

import org.eclipse.paho.client.mqttv3.MqttCallback;

@Component
public class ListenerMq implements MqttCallback {

    @Override
    public void connectionLost(Throwable cause) {
        LOGGER.error("Connection lost with mqtt: " + cause);
        //Añadir lógica en el caso de perder la conexión
    }

    @Override
    public void messageArrived(String topic, MqttMessage message) throws InterruptedException {
        LOGGER.info(topic + ": " + message.toString());
        //Añadir lógica en el caso de recibir un mensaje del tópico
    }

    @Override
    public void deliveryComplete(IMqttDeliveryToken token) {
        //Añadir lógica
    }
}
```

## Ejemplo publicador MQTT

En este caso vamos a mostrar un ejemplo de publicador hacía la plataforma DGT3.0 por el interfaz MQTT. Para ello vamos a usar también Java sobre el framework de springboot.

### Configuración del cliente

En primer lugar, vamos a configurar la conexión con el broker. Para ello utilizaremos una función similar a la siguiente, en una clase de configuración:

```java
    private final String brokerUrl = "ssl://preproduction.cmobility30.es:8883"; 
    @Bean
    public MqttAsyncClient mqttClient() throws MqttException {
        MqttAsyncClient client = new MqttAsyncClient(brokerUrl, MqttClient.generateClientId());
        MqttConnectOptions options = new MqttConnectOptions();
        options.setCleanSession(true);
        options.setUserName(userDGT);  //Usuario proporcionado por la plataforma DGT3.0 (String)
        options.setPassword(passwordDGT.toCharArray());  //Contraseña proporcionada por la plataforma DGT3.0 (String)

        client.connect(options, null, new IMqttActionListener() {
            @Override
            public void onSuccess(IMqttToken asyncActionToken) {
                System.out.println("Connected to broker: " + brokerUrl);
            }
    
            @Override
            public void onFailure(IMqttToken asyncActionToken, Throwable exception) {
                System.err.println("Failed to connect to broker: " + exception.getMessage());
            }
        });
        return client;
    }
```
Una vez iniciado el microservicio, si todo ha ido correctamente debería visualizarse el siguiente log:
> Connected to broker: ssl://preproduction.cmobility30.es:8883

### Envio de mensajes hacia la plataforma

Para este ejemplo hemos expuesto una clase servicio, que inyecta la clase MqttAsyncClient y es capaz de publicar mensajes en un tópico con el método publish.

```java
@Service
public class MqttPublisherService {

    @Autowired
    private MqttAsyncClient mqttClient;

    public void publish(String topic, String payload) {
        try {
            mqttClient.publish(topic, new MqttMessage(payload.getBytes()));
        } catch (MqttException e) {
            e.printStackTrace();
        }
    }
}
```

Lo siguiente es un ejemplo de controlador en el que usamos lo anteriormente expuesto para publicar un mensaje:

```java
@RestController
public class MqttController {

    @Autowired
    private MqttPublisherService mqttPublisherService;

    @PostMapping("/publish")
    public void publish() {
        mqttPublisherService.publish(topic, message);
    }
}
```
## Ejemplo conexión MQTT Explorer

Con el fin de poder probar la conexión con la plataforma DGT3.0 de manera rápida y sencilla, es posible conectarse usando la herramienta [MQTT Explorer](https://mqtt-explorer.com/).

- La configuración para la conexión debe ser similar a la proporcionada en la siguiente imagen, pero usando las credenciales previamente proporcionadas por la plataforma.

  ![image](https://github.com/user-attachments/assets/c62e2c71-8f4a-4e5d-b7e4-7b33b18cc631)

- A continuación, en la pestaña "Advanced" seremos capaces de configurar los tópicos de lectura, así como el ID de cliente correspondiente.

  ![image](https://github.com/user-attachments/assets/6e5b2450-22db-43b1-81ee-8657b9e7ff4e)

- Una vez nos hemos conectado, seremos capaces de visualizar los mensajes que se están publicando en los tópicos, de la misma forma que se muestra en la siguiente imagen.

  ![image](https://github.com/user-attachments/assets/fcc11e8b-c665-438c-add1-f2cb418fe78d)

---
Con estos ejemplos observamos una posible implementación para la conexión tanto de un cliente como de un servidor a un bróker MQTT, así como un ejemplo de conexión con la herramienta MQTT explorer para pruebas.

Si se desea ampliar la información, se puede encontrar [aquí](https://mqtt.org/).
