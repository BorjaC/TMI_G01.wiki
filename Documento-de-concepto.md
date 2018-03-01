# Esteganografia.

Grupo 1.

Javier Castro.

Borja Colmenarejo.

Santiago Duque.

Alfonso Serrano.

## Motivación.

Desde el siglo V a. C. se conocen obras donde se relatan historias de cómo se oculta información en diferentes agentes. Unos de los primeros casos es la obra “Historias de Herodoto”, donde se describe cómo un personaje toma un cuadernillo de dos hojas (tablillas), ralla bien la cera que las cubre y en la misma madera graba el mensaje y lo vuelve a cubrir con cera regular.

Otra historia, en el mismo libro, relata cómo otro personaje rasura a navaja la cabeza de su esclavo de mayor confianza, le tatúa el mensaje en el cuero cabelludo, y tras esperar a que le volviera a crecer el cabello, le ordena acudir ante el receptor del mensaje, con instrucciones de que le rasuren la cabeza.

Este tipo de técnicas de comunicación segura entre dos partes, fueron usadas para intercambiar información clasificada en la segunda guerra mundial, permitiendo ocultar información en agentes de una manera óptima 

Actualmente, estamos en un mundo donde la información es poder y las comunicaciones son fácilmente accesibles tanto por teleoperadores como por terceros.

Además, vivimos una época en que las comunicaciones mayoritariamente se realizan mediante aplicaciones de mensajería. Estos canales, propietarios de terceros, son capaces de acceder a nuestra información y ver, entre otras cosas, cómo, con quién y a qué hora realizamos las comunicaciones. A menudo esta información no se quiere ceder a los propietarios de los canales de comunicación, pero como usuarios no tenemos otra alternativa si queremos utilizar la aplicación, lo cual nos causa impotencia y frustración ante esta situación.

## Descripción.

Para intentar solucionar la fuga de información hacia los proveedores se quiere crear un nuevo canal de comunicación oculto a los mismos, permitiendo aportar seguridad por el lado del cliente. Así, los extremos de la comunicación serán capaces de establecer un canal seguro de intercambio de información.

El proyecto consta de una aplicación con tres partes bien diferenciadas que proveen ese canal seguro que se intenta conseguir. 

Primero, crearemos un protocolo de intercambio de información usando la técnica conocida como esteganografía, en la cual se ocultan mensajes dentro de imágenes y de esta forma establecer un canal encubierto de comunicación, de modo que el propio acto de la comunicación pase inadvertido para observadores que tienen acceso a ese canal.



En segundo lugar desarrollaremos una herramienta para analizar ruido en imágenes y detectar mensajes ocultos. 

Este análisis nos dará un punto más de seguridad al realizar la incrustación del mensaje evitando modificar la imagen demasiado, y en caso de detectarse cambios en la imagen son fácilmente atribuibles a la compresión del medio.

La siguiente imagen refleja el proceso de aplicar la técnica de estenografía para insertar texto en un objeto utilizando una función, su envío por medio de un canal inseguro a un receptor, y la posterior recuperación del mensaje original a partir de una función inversa.
En la última parte se implementará un bot para telegram, que será el encargado de realizar las funciones de insertar y extraer texto de las imágenes. Para ello, nada más empezar, el usuario elegirá su semilla, imagen y texto donde se creará el mensaje oculto que se quiere transmitir. La imagen con el contenido oculto será creada en el bot y devuelta al usuario que la solicitó. El usuario se encargará de enviar la imagen a sus contactos, y serán los receptores del mensaje los encargados de enviar la imagen junto con la semilla al bot para obtener el mensaje oculto en la imagen.

## Referencias.