A continuación se describen las diferentes versiones de script desarrolladas empleando el [Azure IoT Device SDK para Python](https://github.com/Azure/azure-iot-sdk-python):

* **send_message.py** : versión básica incluida en azureiotsdk. Cuenta con múltiples bucles *for* separados para mandar distintas ráfagas de mensajes. 
Se trata de un script simple que se conecta a un dispositivo, manda distintas ráfagas de mensajes para que el desarrollador aprenda su funcionamiento, y se desconecta.

* **send_message_127KB.py** : versión modificada del _send_message.py_ básico. Se han eliminado los bucles _for_ y se ha copiado el código desde _basic_discovery.py_.
También se ha creado una variable con el _connection_string_ necesario para poder conectarse al dispositivo gateway. 
Al utilizar el mismo código que su homólogo de AWS, conforma una versión lista para su uso.

* **send_message_60s_255KB.py** : esta versión presenta el mismo código que la versión de 127KB. El tamaño máximo de mensaje es el doble que con IoT Core, siendo el máximo permitido por IoT Hub.

[:arrow_left:Volver a Home](https://github.com/AdrianUEx/ScriptsTFG/wiki)