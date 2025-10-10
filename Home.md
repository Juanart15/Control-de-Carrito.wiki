# Control del Carro mediante Peticiones HTTP

- **Juan Felipe Cepeda U.**
- **Lucas Reales C.**
- **Juan Camilo Portocarrero M.**

## Introducción
El presente proyecto tiene como objetivo controlar un carro utilizando peticiones HTTP en lugar de Bluetooth, aprovechando la capacidad del ESP32 para manejar comunicación Wi-Fi y recibir comandos desde un servidor HTTP.
Este enfoque permite un control más flexible, multiplataforma y escalable, además de facilitar la integración con otros sistemas IoT o servicios en la nube.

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
Este diagrama representa el flujo de ejecución dentro del ESP32 cuando se recibe una instrucción: procesa la orden, activa los motores, publica en MQTT y detiene el carro una vez finalizado el tiempo indicado.

## Conclusión
El proyecto demostró que es posible controlar el carro mediante peticiones HTTP en lugar de Bluetooth, logrando un sistema más estable y fácil de integrar.
El ESP32 actúa como servidor que recibe las instrucciones, controla el movimiento del carro y publica los datos en un broker MQTT, permitiendo monitoreo y comunicación con otros dispositivos.
En conjunto, se obtuvo una solución funcional, segura y escalable que combina HTTP y MQTT para el control remoto de sistemas IoT.
