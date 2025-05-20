# Explicación
Para llevar a cabo la medición del consumo energético se ha empleado un dispositivo Shelly Plus 1PM.
La extracción habitual de los datos de consumo energético se realiza a través del portal [Shelly Cloud](https://control.shelly.cloud/), pero debido a un fallo de backend el traspaso de la identidad del dispositivo no se pudo realizar.

Sin embargo, introduciéndose en el interior del Shelly a través de su red AP se pudo introducir un script en el apartado indicado para ello.
Este apartado incluye algunos snippets para ayudar a la labor del programador, pero no hizo falta usar ninguno.

Utilizando el script es posible tomar los datos de manera local en tiempo real de igual manera a como funciona el propio dispositivo, información extraída de la [API de Shelly](https://shelly-api-docs.shelly.cloud/gen2/ComponentsAndServices/Switch/#status) y su empleo.
Esta solución permite, si se tiene acceso al dispositivo, comprobar el consumo registrado sin necesidad de registrarse en el portal, eludiendo así el problema de backend de Shelly.

# Scripts
Los scripts desarrollados para este fin se describen a continuación:
* **consumoShelly_1s.js** : primera versión funcional del script. Devuelve los valores de consumo en tiempo real en intervalos de un segundo durante un minuto a través de la consola interna del medidor.

* **consumoShelly_500ms.js** : versión mejorada del script anterior. Se ha reducido el intervalo para extraer las métricas con mayor precisión. Adicionalmente se extraen los valores recogidos al final de la ejecución. Incluye una tabla con distintos datos para ajustar las variables del script y adaptarlo a las necesidades de medición.

* **consumoShelly_500ms_v2.js** : intento fallido de mejora del script anterior, conservando el mismo funcionamiento. Esta versión trataba de devolver los valores como CSV, así como otros cambios menores para reducir el uso de variables para aligerar el peso del script.

# Información sobre el dispositivo
**Fabricante:** Shelly

**Modelo:** Plus 1PM

**Firmware:** 1.6.1

[:arrow_left:Volver a Home](https://github.com/AdrianUEx/ScriptsTFG/wiki)