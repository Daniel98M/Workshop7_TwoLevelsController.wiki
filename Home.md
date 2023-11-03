# Workshop 7 - Two levels controller`
¡Bienvenidos a la página de wiki de nuestro equipo de taller! En esta colaboración, exploraremos el fascinante mundo de los sistemas integrados y dispositivos de IoT. Estamos inmersos en un proyecto estimulante que implica la implementación de un sistema de control de 2 capas.

Descripción del Proyecto:
Nuestro proyecto consiste en crear una configuración maestro-esclavo utilizando comunicación I2C. El componente esclavo, equipado con un sensor DS18B20, captura diligentemente datos de temperatura y los transmite a la unidad maestra en intervalos regulares (por ejemplo, cada 1 segundo). El maestro, a su vez, actúa como el cerebro de la operación, activando rápidamente un actuador LED si la temperatura supera el umbral de 30°C.

Objetivos Clave:

* Implementación de Hardware: Construir una configuración robusta de control de 2 capas, asegurando una comunicación sin problemas entre los componentes maestro y esclavo.

* Desarrollo del Tablero de Instrumentos: Mostrar nuestros datos en tiempo real y facilitar el análisis histórico. Publicar la temperatura actual y las alertas en un tablero de instrumentos fácil de usar desplegado en ThingSpeak. Esta plataforma no solo mostrará la temperatura actual, sino que también almacenará datos históricos para futuras referencias.

* Documentación Integral: Preparar un informe detallado y bien documentado alojado en Bitbucket/GitHub. Este informe abarcará elementos esenciales como diagramas de actividad, documentación de código y procedimientos de prueba, proporcionando una visión completa del viaje de desarrollo de nuestro proyecto.

* Demostración con Hardware Real: Mejorar nuestra comprensión mediante la creación de un video de 5 minutos que demuestre el proyecto en acción utilizando hardware real. Este video será un testimonio de nuestros esfuerzos colectivos y la funcionalidad de nuestra creación.

Esfuerzo Colaborativo:
Fomentamos la colaboración activa y el intercambio de conocimientos dentro de nuestro equipo de taller. A medida que avanzamos en este proyecto, mantengámonos atentos a las instrucciones proporcionadas en nuestras clases. Al aprovechar nuestra experiencia y creatividad combinadas, estamos bien equipados para superar desafíos y alcanzar el éxito en este esfuerzo.

¡Embárquense en este emocionante viaje juntos, desafiemos los límites de nuestro conocimiento y habilidades en el ámbito de los sistemas integrados y dispositivos de IoT!

## Montaje Físico del Proyecto: Controlador Maestro-Esclavo con Arduino Uno y ESP32

En nuestro proyecto de controlador maestro-esclavo, hemos utilizado un Arduino Uno como el maestro y un ESP32 como el esclavo para crear una configuración robusta y eficiente. A continuación, se explica detalladamente el montaje físico realizado para lograr esta comunicación fluida entre los dispositivos.

![20231102_190725 1](https://github.com/Daniel98M/Workshop7_TwoLevelsController/assets/91224273/8fc99801-e5cc-4b44-a112-d07cea29a922)

### Componentes Utilizados:

Arduino Uno: Utilizado como el controlador maestro para supervisar y controlar el sistema.
ESP32: Actúa como el controlador esclavo, interactuando con el sensor de temperatura y el actuador LED.
Sensor DS18B20: Un sensor de temperatura digital que proporciona datos precisos y fiables.
LED: Un diodo emisor de luz que actúa como el actuador para mostrar alertas visuales.
Cables y Conexiones: Se utilizaron cables para conectar los pines y asegurar la comunicación adecuada entre los componentes.

### Configuración de Pines:

Arduino Uno:
I2C Pins: Los pines A4 (SDA) y A5 (SCL) del Arduino Uno se utilizaron para la comunicación I2C con el ESP32.
Sensor DS18B20: El pin digital 2 del Arduino Uno se conectó al sensor DS18B20 para capturar datos de temperatura.
Alimentación: Se utilizó el pin 5V del Arduino Uno para proporcionar alimentación a los componentes, el arduino Uno fue alimentado atreves de la conexión USB.
Tierra (GND): El pin GND del Arduino Uno se conectó a tierra para completar el circuito.

![20231102_190739 1](https://github.com/Daniel98M/Workshop7_TwoLevelsController/assets/91224273/a3272a4b-13d0-4fe3-ac29-4bbe6223c4aa)

ESP32:
I2C Pins: Los pines 21 (SDA) y 22 (SCL) del ESP32 se utilizaron para la comunicación I2C con el Arduino Uno.
LED Actuador: El pin 13 del ESP32 se conectó al LED para mostrar alertas visuales cuando se supera la temperatura límite.
Alimentación: Se utilizó la conexión USB para alimentar el ESP32.
Tierra (GND): El pin GND del ESP32 se conectó a tierra para completar el circuito.

![20231102_190734 1](https://github.com/Daniel98M/Workshop7_TwoLevelsController/assets/91224273/6649469d-0c8a-4653-958e-a5a33a07e10e)

### Conexiones y Funcionamiento:

El sensor DS18B20, configurado en el pin digital 2 del Arduino Uno, captura datos de temperatura del entorno.
El Arduino Uno, actuando como el maestro, establece una conexión I2C con el ESP32 utilizando los pines A4 (SDA) y A5 (SCL).
El ESP32, configurado como esclavo, recibe los datos de temperatura a través de la comunicación I2C y verifica si la temperatura supera el umbral de 30°C.
Si la temperatura es superior a 30°C, el ESP32 activa el LED conectado al pin 13, indicando una alerta visual.
Además, el Arduino Uno y el ESP32 están alimentados mediante el pin 5V y se conectan a tierra (GND) para garantizar un funcionamiento estable y seguro.
Con esta configuración física y las conexiones adecuadas, nuestro controlador maestro-esclavo está listo para supervisar la temperatura y activar el actuador LED en caso de que se alcance la temperatura límite. Este montaje físico proporciona una base sólida para el funcionamiento fluido y eficiente de nuestro proyecto.
