A continuación se describe el script desarrollado empleando el [Azure IoT Device SDK para Python](https://github.com/Azure/azure-iot-sdk-python).

El send_message_v2.py es un script desarrollado a partir del send_message_v2.py existente en el Azure IoT Device SDK for Python al clonarlo.
Este script original contiene varios bucles que efectúan distintos envíos de mensaje para que el desarrollador pueda consultarlos para aprender sobre el funcionamiento del SDK.

Sin embargo, debido a que este script fue desarrollado después de basic_discovery_v5.py para AWS, solo hubo que pegar el código funcional y adaptarlo ligeramente para utilizar las clases del SDK, algo que fue sencillo debido a que send_discovery.py no cuenta con ningún mecanismo como el Cloud Discovery de AWS, por lo que el código es prácticamente original y genuino.

Su funcionamiento es igual que el de basic_discovery_v5.py, a excepción del mecanismo de Cloud Discovery: añade los módulos para convertir la imagen a Base64 y fragmentar dicha cadena a un tamaño aceptable por AWS IoT Core para poder mandarlo hacia el dispositivo Edge equipado con IoT Edge.

El bucle se ha realizado estableciendo un intervalo máximo de ejecución, y este bucle realiza una resta para averiguar el tiempo transcurrido. Cuando el tiempo es mayor o igual al del intervalo, el bucle se detiene con un retardo variable entre unos milisegundos y dos segundos. Dentro de ese bucle se forma el cuerpo del mensaje MQTT que se enviará y unos contadores ayudan a diagnosticar el rendimiento de la ráfaga una vez esta termina.


[:arrow_left:Volver a Home](https://github.com/AdrianUEx/ScriptsTFG/wiki)