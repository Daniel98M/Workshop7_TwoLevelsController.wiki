# Testing: Medición de temperatura, conexión a internet y a ThingsSpeak
El proceso de pruebas es una etapa fundamental en cualquier proyecto de desarrollo, asegurando que el software o sistema desarrollado cumpla con los requisitos establecidos y funcione de manera confiable y eficiente. Las pruebas desempeñan un papel crucial en la identificación y corrección temprana de errores, garantizando la calidad y la confiabilidad del producto final. Para este proyecto se hicieron dos pruebas, la primera para comprobar la medición de temperaturas y la segunda para comprobar la conexión del ESP32 a internet y a la plataforma ThingsSpeak. El proceso de pruebas se pueden ver en los siguientes dos videos:

1. ## Medición de temperatura
Para poder comprobar el funcionamiento del sensor DB18B20, se conecto el sensor al arduino uno con un código basico para leer el sensor e imprimir la información obtenida atreves del monitor serial, Para verificar que los datos fueran correctos se comprobó la temperatura del medio medido con un termómetro digital.

Video de evidencia: https://youtu.be/dIL0qHbU0iM

2. ## Conexión a internet y a ThingsSpeak
Para comprobar la conexión del ESP32 a internet y a ThingSpeak se genero una variable de tipo float que seria enviada a ThingsSpeak atreves de la red Wifi, se determinaría que fue exitoso el proceso si se visualizaba en el dashboard de ThingSpeak el dato enviado.

Video de evidencia: https://youtu.be/hZdj44SDncE