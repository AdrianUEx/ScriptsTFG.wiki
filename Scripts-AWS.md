A continuación se describen las diferentes versiones de script desarrolladas empleando el [AWS IoT Device SDK para Python](https://github.com/aws/aws-iot-device-sdk-python-v2):
* **basic_discovery.py** : versión básica incluida en el awsiotsdk. Permite realizar el descubrimiento de dispositivos y posteriormente mandar 10 mensajes con un intervalo de 1 segundo cada uno para poder visualizar correctamente el funcionamiento por consola.

* **basic_discovery_v2.py** : esta versión cuenta con muchísimos comentarios nuevos, realizados según se investigaba. También cuenta con *print()* adicionales para organizar mejor la información por consola y facilitar la labor de debug. 
También cuenta con un método 'convertir_imagen_b64()' que convierte una imagen a base64, pero no está usándose. 
Por último, este script lanza 10 veces un mensaje 'test' codificado a mano en base64 con éxito para probar un payload con esta codificación y el correcto envío.

* **basic_discovery_v3.py** : esta mejora de la v2 incluye el nuevo método 'fragmentar_imagen_b64()' y el bucle *for* para lanzar los fragmentos, después de la codificación. 
Se han optimizado los *print()*, y cuenta con algunas variables globales e _imports_ nuevos para las nuevas funcionalidades. Manda los fragmentos con éxito una vez y devuelve el tiempo empleado.

* **basic_discovery_v4.py** : esta mejora sobre la v3 es capaz de mandar los mensajes durante un periodo de tiempo de 60 segundos. Manda cada imagen con un segundo de intervalo, lo que facilita el debug, y cuenta con pequeños reajustes para los mensajes por consola.

* **basic_discovery_v4_40s.py** : una modificación de la v4, pero con un límite de 40 segundos para ser medido por *iftop* en pruebas preliminares. 
Además, no cuenta con el *time.sleep(1)*, por lo que la ráfaga es continuada a máxima cadencia. 
También codifica la imagen solo una vez en lugar de hacerlo con cada iteración como en la v4 anterior, siendo así más eficiente.
Al final muestra el número de imágenes completas enviadas.

* **basic_discovery_v4_60s.py** : igual que la versión anterior, solo que no se muestran los prints de envío de fragmento para ahorrar CPU y ganar claridad en consola. 
Es una versión completamente funcional para cumplir el objetivo de envío y poder tomar mediciones precisas de métricas por minuto.

* **basic_discovery_v5_60s.py** : versión mejorada de basic_discovery_v4_60s, donde ya no se intenta recibir los datos en suscripción. 
Tampoco muestra la variable 'cmdData' por consola, por lo que queda más limpia la salida al lanzar el comando. Gracias a esto es una versión con algo menos consumo de CPU que la versión anterior.

* **basic_discovery_v6_60s.py** : igual que la v5 en términos de rendimiento y consumo de recursos, ya que cuenta con el mismo código funcional. 
Esta versión presenta un código mucho más limpio de comentarios para su posible reutilización y modificación en otros entornos.

[:arrow_left:Volver a Home](https://github.com/AdrianUEx/ScriptsTFG/wiki)