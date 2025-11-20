# Robot 2WD con Detección de Obstáculos y Control Remoto mediante MQTT y API REST

* Juan Felipe Cepeda
* Lucas Reales
* Juan Camilo Portocarrero

## 1. Introducción
Bienvenido al repositorio del proyecto de robot 2WD con sensores de ultrasonido y control remoto mediante MQTT y API REST. Este proyecto tiene como objetivo construir un robot capaz de detectar obstáculos utilizando un sensor de ultrasonido y permitir el control remoto a través de una interfaz gráfica que consume una API REST.

## 2. Planteamiento del Proyecto
### Objetivo General
El proyecto tiene como objetivo el desarrollo de un robot 2WD (2 ruedas motrices) capaz de detectar obstáculos en su entorno utilizando un sensor de ultrasonido. El robot estará diseñado para ser controlado remotamente a través de una interfaz gráfica que se comunica con un servidor MQTT para el envío de comandos y la recepción de datos. La comunicación con el servidor MQTT será segura mediante encriptación SSL/TLS, garantizando la protección de la información transmitida.

### Objetivos Específicos
1. **Desarrollar el sistema de control del robot 2WD** utilizando un microcontrolador y motores para su desplazamiento, con el objetivo de garantizar el movimiento eficiente en distintas direcciones.
2. **Implementar un sensor de ultrasonido** para la detección de obstáculos, que permita al robot identificar objetos en su camino y evitar accidentes.
3. **Configurar un servidor MQTT seguro** utilizando encriptación SSL/TLS para asegurar las comunicaciones entre el robot y la interfaz gráfica.
4. **Crear una API REST** que permita interactuar con el robot a través de solicitudes HTTP, y que sirva de intermediaria entre la interfaz gráfica y el servidor MQTT.
5. **Desarrollar una interfaz gráfica web** que permita al usuario controlar el robot de forma remota, visualizar los datos de los sensores y enviar comandos de movimiento.

## 3. Alcance del Proyecto
El robot será diseñado para operar en entornos controlados, como espacios interiores, y será capaz de detectar obstáculos en su trayectoria utilizando el sensor de ultrasonido. La comunicación entre el robot y la interfaz gráfica se gestionará a través de un servidor MQTT encriptado, garantizando la seguridad en la transmisión de datos. La interfaz gráfica permitirá controlar el robot, recibir información de los sensores y ajustar parámetros de movimiento.

## 4. Requerimientos Técnicos
- **Hardware:**
  - Microcontrolador (Arduino, ESP32, etc.)
  - Motores de corriente continua (DC)
  - Sensor de ultrasonido (HC-SR04 u otro compatible)
  - Conexión Wi-Fi para la comunicación MQTT
- **Software:**
  - Servidor MQTT con soporte SSL/TLS (por ejemplo, Mosquitto)
  - API REST (en Node.js, Python, etc.)
  - Interfaz gráfica (usando tecnologías web como HTML, CSS, JavaScript)
  - Librerías de comunicación MQTT (PubSubClient, MQTT.js, etc.)

## 5. Diagrama de Secuencia o Flujo
A continuación se presenta el diagrama de flujo o secuencia del proyecto. Este diagrama describe cómo interactúan los diferentes componentes del sistema, desde la detección de obstáculos hasta la comunicación con el servidor MQTT y la interfaz gráfica.
```mermaid
graph TD;
    A[Inicio del Robot] --> B[Inicializar Sensores y MQTT];
    B --> C[Esperar datos de sensor de ultrasonido];
    C --> D{¿Obstáculo detectado?};
    D -->|Sí| E[Publicar en `robot/ultrasonido`];
    D -->|No| F[Esperar más datos del sensor];
    E --> G[Esperar Comando MQTT];
    F --> G[Esperar Comando MQTT];
    G --> H[Recibir comando de movimiento desde `carro/movimiento`];
    H --> I[Ejecutar movimiento del robot];
    I --> J[Fin del ciclo];
    J --> K[Repetir ciclo];
```

## 6.  Resultados Esperados
- Un robot funcional con capacidad para detectar obstáculos y reaccionar en consecuencia.
- Un sistema de comunicación seguro utilizando MQTT y SSL/TLS.
- Una API REST funcional para interactuar con el robot.
- Una interfaz gráfica intuitiva para el control remoto y monitoreo del robot.

## 7. Conclusión

El desarrollo de un robot 2WD con detección de obstáculos y control remoto mediante MQTT y API REST representa una integración efectiva de tecnologías clave como la robótica, la comunicación segura y el control remoto. A través de la implementación de un sensor de ultrasonido, se logra la capacidad de detectar obstáculos, mejorando la seguridad del robot y evitando posibles accidentes durante su operación.

La elección de MQTT como protocolo de comunicación, combinado con encriptación SSL/TLS, asegura que las transmisiones de datos entre el robot y la interfaz gráfica sean seguras, lo que es crucial en aplicaciones donde la privacidad y la integridad de los datos son fundamentales.

La creación de una API REST facilita la interacción con el robot a través de solicitudes HTTP, lo que permite un control remoto flexible y accesible. La interfaz gráfica desarrollada ofrece una manera intuitiva para que los usuarios puedan controlar y monitorear el robot, haciendo que este proyecto sea no solo funcional sino también accesible para diferentes tipos de usuarios, desde entusiastas de la robótica hasta profesionales en el campo.

