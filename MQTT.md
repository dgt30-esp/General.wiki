Para realizar la conexión al bróker MQTT es posible utilizar uno de los mucho lenguajes que disponen de librerias específicas para ello e incluso directamente con librerías como Mosquito MQTT.

En este caso, vamos a ver un ejemplo hecho con Java y SpringBoot.

## Conexión a MQTT con Java y SpringBoot

Para incluir la librería en un proyecto de Maven, tendremos que agregar la siguiente dependencia:

```xml
<dependency>
     <groupId>org.eclipse.paho</groupId>
     <artifactId>org.eclipse.paho.client.mqttv3</artifactId>
     <version>1.2.5</version>
</dependency>
```

# Ejemplo consumidor MQTT
## Configuración del cliente

Al usar la librería, lo primero que debemos hacer para recibir mensajes de un bróker MQTT es obtener una implementación de la interfaz IMqttClient. Esta interfaz contiene todos los métodos requeridos por una aplicación para establecer una conexión con el servidor y recibir mensajes.

La librería viene de fábrica con dos implementaciones de esta interfaz, una asíncrona (MqttAsyncClient) y una síncrona (MqttClient). En nuestro caso, nos centraremos en la versión síncrona.

La configuración en sí es un proceso de dos pasos: primero creamos una instancia de la clase MqttClient y la conectamos al servidor, luego recibimos y manejamos los mensajes a través del canal MQTT. 

#### Creación de una nueva instancia de MQTT y conexión con el servidor

En primer lugar, crearemos un Bean con la configuración del broker MQTT. Para este ejemplo lo creamos en una clase de configuración.

Para conectar nuestra instancia haremos uso del método connect(), pasando opcionalmente una instancia MqttConnectOptions que nos permite personalizar algunos aspectos del protocolo.
En particular, podemos usar esas opciones para pasar información adicional como credenciales de seguridad, modo de recuperación de sesión, modo de reconexión, etc.
La clase MqttConnectionOptions expone esas opciones como propiedades simples que podemos establecer usando métodos de establecimiento normales. Solo necesitamos establecer las propiedades requeridas para nuestro escenario; las restantes asumirán valores predeterminados.

Formato URL: ssl://preproduction.cmobility30.es:8883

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
        //AÑADIR LÓGICA CUANDO PERDEMOS CONEXION
    }

    @Override
    public void messageArrived(String topic, MqttMessage message) throws InterruptedException {
        LOGGER.info(topic + ": " + message.toString());
        //AÑADIR LÓGICA CUANDO RECIBIMOS MENSAJE
    }

    @Override
    public void deliveryComplete(IMqttDeliveryToken token) {
        //AÑADIR LÓGICA
    }
}
```

# Ejemplo publicador MQTT

---
Con este ejemplo hemos visto lo sencillo que es implementar un cliente a un bróker MQTT.

Si se desea ampliar la información, se puede encontrar [aquí](https://mqtt.org/).
