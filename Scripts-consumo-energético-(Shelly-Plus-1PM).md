# Explicación
Para llevar a cabo la medición del consumo energético se ha empleado un dispositivo Shelly Plus 1PM.
La extracción habitual de los datos de consumo energético se realiza a través del portal [Shelly Cloud](https://control.shelly.cloud/), pero debido a un fallo de backend el traspaso de la identidad del dispositivo no se pudo realizar.

Sin embargo, introduciéndose en el interior del Shelly a través de su red AP se pudo introducir un script en el apartado indicado para ello dentro de la interfaz de usuario del dispositivo.
Dicho apartado incluye algunos snippets para ayudar a la labor del programador, pero no hizo falta usar ninguno.

Utilizando el script es posible tomar los datos de manera local en tiempo real de igual manera a como funciona el propio dispositivo, información extraída de la [API de Shelly](https://shelly-api-docs.shelly.cloud/gen2/ComponentsAndServices/Switch/#status) y su empleo.
Esta solución permite, si se tiene acceso al dispositivo, comprobar el consumo registrado sin necesidad de registrarse en el portal, eludiendo así el problema de backend de Shelly.

#Explicación del script
El script consumo_v3.js emplea una variante de JavaScript que la compañía Shelly emplea en sus dispositivos. Esta variante no está preparada para realizar operaciones complejas como ocurre en el JavaScript original, ni cuenta con los métodos y objetos del desarrollo web que generalmente incluye este lenguaje.

No obstante, conserva múltiples objetos y funcionalidades iguales, por lo que el cambio no es tan brusco, y la documentación de la API de Shelly indica las operaciones que se pueden llevar a cabo con el dispositivo.

El script consumo_v3.js realiza primero una cuenta atrás para que el usuario prepare las ventanas de ejecución tanto en el dispositivo cliente como en el dispositivo core/Edge. Después de que la cuenta atrás termina, este lanza un Timer que consulta cada 500ms el estado del medidor y guarda la información de la energía, llamada 'apower' dentro del Shelly, en un array. Cuando este array crece hasta las 120 posiciones que corresponden a las mediciones de un minuto, este array se muestra por pantalla y se borra para dejar espacio con las métricas del nuevo minuto. Esta accion se repite hasta que se alcanza el intervalo establecido al principio, momento en el cual se muestra el mensaje de fin y se vacía por última vez el array de información.

En caso de no realizar esta gestión de memoria, la limitada memoria RAM del dispositivo Shelly colapsa y deja de mostrar los resultados por consola sin crashear. Este hecho muestra cómo el fabricante ha tenido en cuenta esta circunstancia e impide que el dispositivo deje de funcionar por completo, manteniéndose operativo y evitando fallos que podrían ser críticos.

Al principio del script se encuentra una tabla con relaciones proporcionales entre los intervalos a emplear y el número de posiciones a establecer para el array a modo de ayuda para el desarrollador.

# Ejecución del script
El script debe ejecutarse habiendo accedido a la interfaz de usuario del Shelly, dirigiéndose al apartado 'Scripts', seleccionando el script y pulsando 'Start', o en su defecto, Alt + R.

En ese momento la ejecución del script comenzará y el botón 'Start' se convertirá en un botón 'Stop' que el usuario podrá pulsar para detener la ejecución en cualquier momento, o bien, emplear de nuevo Alt + R.

La consola en la que aparecen los resultados debe tener marcado el checkbox que indica que solo se muestren los valores arrojados por el script en ejecución, y puede borrarse para subsiguientes ejecuciones pulsando el botón 'Clear console'.

Como detalle, este dispositivo permite ejecutar según se encienda aquellos scripts que estén marcados con dicha opción en la pantalla 'Scripts', aunque esto en este caso no es necesario.

# Información sobre el dispositivo
**Fabricante:** Shelly

**Modelo:** Plus 1PM

**Firmware:** 1.6.1

[:arrow_left:Volver a Home](https://github.com/AdrianUEx/ScriptsTFG/wiki)