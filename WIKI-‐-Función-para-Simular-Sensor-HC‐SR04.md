# Simulacion de Sensor HC-SR04

- **Juan Felipe Cepeda U.**
- **Lucas Reales C.**
- **Juan Camilo Portocarrero M.**

## Introducción
El sensor ultrasónico HC-SR04 es un dispositivo ampliamente utilizado para medir distancias mediante ondas sonoras. En entornos de desarrollo con ESP32, puede utilizarse para evitar obstáculos o recopilar datos ambientales. Sin embargo, cuando no se dispone del sensor físico o se busca realizar pruebas sin riesgo de dañar los pines del microcontrolador, se puede simular la lectura del sensor mediante una función que genera valores aleatorios dentro de un rango realista.
Esta simulación permite verificar la comunicación con el servidor MQTT, probar la lógica del sistema y garantizar el correcto funcionamiento del código antes de conectar el hardware real.

## Objetivos
### Objetivo General
Implementar una función en el ESP32 que simule la lectura del sensor HC-SR04 y publique sus valores periódicamente en un tema MQTT distinto al de las instrucciones de movimiento.

### Objetivos Específicos

* Comprender el funcionamiento del sensor HC-SR04.

* Simular lecturas de distancia mediante una función que retorne valores float.

* Configurar la publicación automática de los datos en un broker MQTT.

* Evitar el uso de hardware físico para pruebas iniciales, reduciendo riesgos eléctricos.

## Marco Teórico

### Sensor ultrasónico HC-SR04

El HC-SR04 mide la distancia enviando un pulso ultrasónico (a través del pin TRIG) y recibiendo el eco reflejado (por el pin ECHO).
El tiempo transcurrido entre emisión y recepción se usa para calcular la distancia:
En simulación, esta lógica se reemplaza generando valores aleatorios dentro de un rango (por ejemplo, entre 5 y 200 cm).

### MQTT (Message Queuing Telemetry Transport)

MQTT es un protocolo ligero de mensajería basado en el modelo publicador/suscriptor, ideal para IoT.

El publicador envía mensajes a un topic (tema).

El suscriptor recibe los mensajes de los temas a los que está suscrito.

En este caso, el ESP32 actúa como publicador, enviando lecturas simuladas del sensor a un topic

## Planteamiento del Problema
Durante el desarrollo de sistemas IoT basados en el ESP32, el acceso a hardware puede ser limitado o riesgoso si no se cuenta con la circuitería de protección adecuada.
El reto consiste en crear una función que emule el comportamiento del sensor HC-SR04, generando lecturas realistas que puedan ser publicadas periódicamente a través del protocolo MQTT.
Esto permitirá verificar la comunicación, la estabilidad del sistema y la correcta integración con los servicios externos antes de usar el sensor real.

## Código - Funcionamiento de Simulación Sensor HC-SR04

El programa inicia configurando la conexión Wi-Fi mediante la función setupWiFi(), que mantiene al ESP32 intentando conectarse hasta obtener una dirección IP válida. Luego, se establece la conexión con el servidor MQTT usando reconnectMQTT(), que garantiza la reconexión automática si el cliente se desconecta.
La parte central del proyecto se encuentra en la función leerDistanciaSimulada(), la cual genera un valor aleatorio entre 5 y 100 cm para emular el comportamiento del sensor HC-SR04. Este valor se publica periódicamente cada cierto intervalo definido (por defecto 5 segundos) en el tema MQTT asignado (MQTT_TOPIC_SENSOR) mediante la función publicarDistancia(), que envía un mensaje en formato JSON con la lectura simulada.

En el bucle principal loop(), se ejecuta continuamente la comprobación de la conexión MQTT (client.connected()), la rutina client.loop() para mantener viva la sesión, y un control de tiempo que decide cuándo realizar una nueva lectura. Gracias a esta estructura, el ESP32 simula lecturas constantes y las transmite de manera autónoma al broker MQTT, permitiendo monitorear las “distancias” sin necesidad de usar un sensor físico.

## Conclusión

La implementación de la función para simular la lectura del sensor HC-SR04 permitió comprobar el flujo completo de comunicación del sistema sin necesidad de contar con el hardware físico. Gracias a esta simulación, el ESP32 puede generar valores realistas de distancia y publicarlos periódicamente en un tema MQTT independiente, demostrando la correcta integración entre la lectura de sensores (reales o simuladas) y el envío de datos a la nube.
Esta práctica no solo facilita las pruebas y depuración del código, sino que también refuerza la comprensión de cómo los dispositivos IoT recopilan, procesan y transmiten información, permitiendo una transición fluida entre el entorno de simulación y el uso real del sensor ultrasónico.
