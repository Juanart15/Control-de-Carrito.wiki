# Control del Carro mediante Peticiones HTTP

- **Juan Felipe Cepeda U.**
- **Lucas Reales C.**
- **Juan Camilo Portocarrero M.**

## Introducción
El presente proyecto tiene como objetivo controlar un carro utilizando peticiones HTTP en lugar de Bluetooth, aprovechando la capacidad del ESP32 para manejar comunicación Wi-Fi y recibir comandos desde un servidor HTTP. Este enfoque permite un control más flexible, multiplataforma y escalable, facilitando la integración con otros sistemas IoT o servicios en la nube. 

Mientras que las soluciones tradicionales dependen del alcance limitado del Bluetooth, el uso de HTTP ofrece la posibilidad de controlar el vehículo desde cualquier dispositivo conectado a la misma red Wi-Fi, sin necesidad de emparejamiento o configuraciones adicionales. El sistema expone un único endpoint HTTP que recibe instrucciones de movimiento (adelante, atrás, izquierda, derecha), junto con parámetros de velocidad y duración (máximo 5 segundos), para evitar desplazamientos indefinidos en caso de pérdida de conexión. Además, se implementa un endpoint de estado (healthcheck) que permite verificar si el servidor está activo y funcionando correctamente. 

Como extensión, se incluye la conexión del ESP32 a un servidor MQTT, donde las instrucciones recibidas por HTTP se publican en un tema (topic) junto con la dirección IP del cliente que realizó la petición, lo que habilita el monitoreo remoto de las acciones ejecutadas. Este diseño busca demostrar la integración entre protocolos HTTP y MQTT dentro de un mismo entorno IoT, combinando la facilidad de comunicación web con la eficiencia del modelo publicador/suscriptor.


## Materiales

Para el desarrollo del proyecto “Control del Carro mediante Peticiones HTTP”, se emplearon los siguientes componentes y herramientas:

### Hardware

- ESP32: microcontrolador con conectividad Wi-Fi integrada, encargado de ejecutar el servidor HTTP y publicar los datos en el broker MQTT.

- Driver L298N: módulo utilizado para controlar los motores de corriente continua (DC) del carro.

- Motores DC: permiten el movimiento del vehículo en las direcciones solicitadas.

- Chasis de carro robótico: estructura base donde se montan los motores, ruedas y componentes electrónicos.

- Fuente de alimentación (batería o power bank): suministra energía al sistema.

- Cables: para la interconexión entre módulos y el ESP32.

### Software

- Arduino IDE: entorno de programación utilizado para cargar el código al ESP32.

- Bibliotecas WiFi y WebServer (ESP32): permiten la creación del servidor HTTP.

- Biblioteca PubSubClient: utilizada para la comunicación con el broker MQTT.

- Broker MQTT (ej. HiveMQ, Mosquitto o Eclipse): servidor encargado de recibir y distribuir los mensajes publicados.

- Postman: herramienta para probar los endpoints HTTP y documentar las peticiones.

- GitHub / Visual Studio Code: para la gestión del código fuente y documentación.

## Planteamiento del problema

Tradicionalmente, los proyectos de control de carros a distancia utilizan Bluetooth como medio de comunicación entre el controlador (por ejemplo, un teléfono móvil) y el vehículo.
Sin embargo, este método presenta varias limitaciones:

- Alcance corto de la señal Bluetooth

- Conexión dependiente del emparejamiento entre dispositivos

- Dificultad para escalar a múltiples usuarios o redes más amplias

Por ello, se propone desarrollar un sistema basado en peticiones HTTP, donde las instrucciones de movimiento se envíen a través de la red Wi-Fi.
El ESP32 actuará como servidor, recibiendo solicitudes que indiquen dirección, velocidad y duración del movimiento.

## Objetivos

### Objetivo general
Implementar un sistema de control remoto para un carro mediante peticiones HTTP, sustituyendo la comunicación Bluetooth.

### Objetivos específicos
- Crear un endpoint HTTP para recibir instrucciones de movimiento.

- Implementar un endpoint de estado (healthcheck) para verificar el funcionamiento del servidor.

- Incluir parámetros de velocidad y duración limitada (máx. 5 segundos) para evitar movimientos indefinidos.

- Conectar el ESP32 a un servidor MQTT para publicar las instrucciones recibidas junto con la IP del cliente.

- Documentar el sistema mediante archivos README, diagramas, colección Postman y otros archivos dentro de la carpeta docs/.

## Marco teórico

### Protocolo HTTP
El protocolo HTTP (HyperText Transfer Protocol) permite la comunicación entre un cliente (navegador, Postman, aplicación móvil) y un servidor.
El ESP32, gracias a su conectividad Wi-Fi, puede alojar un servidor HTTP que reciba solicitudes y ejecute acciones físicas en función del contenido de la petición.

### Protocolo MQTT
El protocolo MQTT (Message Queuing Telemetry Transport) es un estándar ligero de mensajería basado en el modelo publicador/suscriptor.
En este proyecto se utiliza para publicar las instrucciones recibidas por HTTP hacia un broker MQTT, permitiendo que otros dispositivos o sistemas puedan monitorear los comandos ejecutados por el carro.

## Diagramas 

### Flujo de Peticiones HTTP → MQTT
```mermaid
graph TD
    U[Usuario] --> R[ESP32 recibe /move]
    R --> V[Valida parametros max 5s]
    V --> P[Publica en topic car/control]
    P --> M[Broker MQTT]
    M --> S[Suscriptor Monitor]
    V --> E[Ejecuta movimiento en motores]
    E --> D[Detiene motores tras duracion]
    R --> Resp[Responde al usuario JSON]

```
Aquí se describe cómo el ESP32 maneja una petición HTTP para mover el carro: valida los parámetros, ejecuta el movimiento, publica la instrucción en el tema MQTT y finalmente responde al usuario con un mensaje de confirmación.

### Diagrama de Secuencia del Movimiento del Carro
```mermaid
graph LR
    C[Cliente envia /move] --> E[ESP32 procesa instruccion]
    E --> G[Activa pines del motor driver]
    G -->|duracion| H[Detiene motores]
    E --> M[Publica en MQTT]
    E --> R[Responde OK al cliente]

```
Este diagrama representa el flujo de ejecución dentro del ESP32 cuando se recibe una instrucción: procesa la orden, activa los motores, pública en MQTT y detiene el carro una vez finalizado el tiempo indicado.

## Colección Postman

### Metodo GET
<img width="1153" height="745" alt="image" src="https://github.com/user-attachments/assets/efe0fe2b-ef78-4d4c-a546-128aa16859c6" />

Este endpoint permite verificar el estado actual del vehículo controlado por el ESP32 y confirmar su conectividad dentro de la red WiFi local.
Es útil para comprobar que el dispositivo está en línea antes de enviar comandos de movimiento.

### Metodo POST

<img width="1158" height="774" alt="image" src="https://github.com/user-attachments/assets/5915b006-4749-4409-b74a-bc93799d7878" />

El comando fue enviado para que el carrito se desplazara hacia la derecha.
La respuesta "status": "moving" demuestra que la petición fue exitosa y que el sistema está procesando el movimiento, confirmando comunicación estable entre el cliente (Postman) y el servidor.

<img width="1150" height="758" alt="image" src="https://github.com/user-attachments/assets/a4806354-ec79-41b3-b260-6d9c77fafbba" />

Esta solicitud ordena al carrito avanzar hacia adelante a una velocidad constante de 200 durante 2 segundos.
El estado "moving" nuevamente valida que el comando fue aceptado y ejecutado sin errores, confirmando el correcto funcionamiento del endpoint /move.

<img width="1355" height="814" alt="image" src="https://github.com/user-attachments/assets/bd00bedc-ae8d-4335-a635-6f73a3eba92d" />

En esta prueba se envió una orden para que el carrito girara hacia la izquierda con una velocidad de 200 durante 2 segundos.
El estado "moving" confirma que el carrito recibió y ejecutó correctamente la instrucción, indicando que los motores están en movimiento.



## Conclusión

El sistema logró establecer una comunicación estable entre el cliente (Postman) y el ESP32 mediante solicitudes HTTP tipo POST, lo que permitió controlar los movimientos del carro enviando parámetros como dirección, velocidad y duración. Las respuestas del servidor con el estado "moving" confirman que las órdenes fueron procesadas correctamente, garantizando una interacción efectiva y en tiempo real con el vehículo.
El proyecto demostró que es posible controlar el carro mediante peticiones HTTP en lugar de Bluetooth, logrando un sistema más estable y fácil de integrar.

El ESP32 actúa como servidor que recibe las instrucciones, controla el movimiento del carro y publica los datos en un broker MQTT, permitiendo monitoreo y comunicación con otros dispositivos.
En conjunto, se obtuvo una solución funcional, segura y escalable que combina HTTP y MQTT para el control remoto de sistemas IoT.
