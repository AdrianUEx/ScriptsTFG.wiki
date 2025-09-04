A continuación se describe el script desarrollado empleando el [Azure IoT Device SDK para Python](https://github.com/Azure/azure-iot-sdk-python).

El send_message_v2.py es un script desarrollado a partir del send_message_v2.py existente en el Azure IoT Device SDK for Python al clonarlo.
Este script original contiene varios bucles que efectúan distintos envíos de mensaje para que el desarrollador pueda consultarlos para aprender sobre el funcionamiento del SDK.

Sin embargo, debido a que este script fue desarrollado después de basic_discovery_v5.py para AWS, solo hubo que pegar el código funcional y adaptarlo ligeramente para utilizar las clases del SDK, algo que fue sencillo debido a que send_discovery.py no cuenta con ningún mecanismo como el Cloud Discovery de AWS, por lo que el código es prácticamente original y genuino.

Su funcionamiento es igual que el de basic_discovery_v5.py, a excepción del mecanismo de Cloud Discovery:


[:arrow_left:Volver a Home](https://github.com/AdrianUEx/ScriptsTFG/wiki)