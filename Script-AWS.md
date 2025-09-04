A continuación se describe el script desarrollado empleando el [AWS IoT Device SDK para Python](https://github.com/aws/aws-iot-device-sdk-python-v2).

El _basic_discovery_v5.py_ es un script realizado en Python empleando el AWS IoT Device SDK for Python v2. Este script es una modificación del script basic_discovery.py provisto en el directorio /samples dentro del AWS IoT Device SDK for Python al clonarlo.
Este script viene ya preparado para ser ejecutado desde el directorio /samples, por lo que el _basic_discovery_v5.py_ ha de encontrarse en el mismo lugar para ser ejecutado correctamente.

El _basic_discovery.py_ cuenta con un mecanismo llamado Cloud Discovery, que permite al dispositivo conectarse a la nube y buscar otros dispositivos a los que conectarse. Para ello se hace un tratamiento de los argumentos del comando de ejecución y se efectúa el Cloud Discovery.

Después, simplemente se lanza un bucle de 10 iteraciones con un _sleep(1000)_ para detener la ejecución durante un segundo con cada iteración para que el usuario pueda ver por consola cómo se van lanzando los mensajes.

El _basic_discovery_v5.py_ añade los módulos para convertir la imagen a Base64 y fragmentar dicha cadena a un tamaño aceptable por AWS IoT Core para poder mandarlo hacia el dispositivo core equipado con Greengrass.

El bucle se ha realizado estableciendo un intervalo máximo de ejecución, y este bucle realiza una resta para averiguar el tiempo transcurrido. Cuando el tiempo es mayor o igual al del intervalo, el bucle se detiene con un retardo variable entre unos milisegundos y dos segundos.
Dentro de ese bucle se forma el cuerpo del mensaje MQTT que se enviará y unos contadores ayudan a diagnosticar el rendimiento de la ráfaga una vez esta termina.


[:arrow_left:Volver a Home](https://github.com/AdrianUEx/ScriptsTFG/wiki)