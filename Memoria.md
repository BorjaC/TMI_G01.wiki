# Esteganografía.

<p align="center">
  <b>Grupo 1</b><br>
  <a>Javier Castro</a> |
  <a>Borja Colmenarejo</a> |
  <a>Santiago Duque</a> |
  <a>Alfonso Serrano</a>
</p>

# Motivación

Desde el siglo V a. C. se conocen obras donde se relatan historias sobre cómo se oculta información en diferentes agentes. Uno de los primeros casos es la obra “Historias de Herodoto”, donde se describe cómo un personaje oculta un mensaje en un cuadernillo compuesto por tablillas. Para ello, primeramente retira la cera que las recubre, a continuación graba el mensaje en la madera de las tablillas, y finalmente vuelve a cubrirlas con una capa de cera.

Otra historia narrada en el mismo libro, relata cómo un segundo personaje afeita la cabeza de su esclavo de mayor confianza, para tatuarle un mensaje en el cuero cabelludo. Transcurrido un tiempo le vuelve a crecer el pelo, ocultando de esta manera el mensaje. Una vez concluida la espera, el esclavo tiene que acudir ante el receptor del mensaje con instrucciones de que le rasuren la cabeza.

Durante la Segunda Guerra Mundial se emplearon este tipo de técnicas para garantizar la transmisión de la información clasificada, es decir, aquella que requiere altos niveles de seguridad y confidencialidad, ya que se hacía indispensable que el bando rival no pudiese leer los mensajes interceptados.
El objetivo era ocultar información en agentes de una manera óptima.

En la actualidad nos encontramos en un mundo altamente tecnológicos, donde la información es sinónimo de poder y las comunicaciones son fácilmente accesibles tanto por teleoperadores como por terceros.

Además, en la época actual, las comunicaciones se realizan mayoritariamente por medio de aplicaciones de mensajería. Estos canales, propietarios de terceros, son capaces de acceder a nuestra información y ver, entre otras cosas: cómo, con quién y a qué hora nos comunicamos.

Por lo general esta información no se quiere ceder a los propietarios de los canales de comunicación, pero como usuarios no nos queda otra alternativa si queremos utilizar la aplicación, lo cual nos causa impotencia y frustración ante esta situación.

# Descripción

El objetivo de este proyecto es frenar esta fuga de información hacia los proveedores. Para tal fin, se va a desarrollar una aplicación que cree un canal de comunicación que aporte mayor seguridad por el lado del cliente, y así poder garantizar que los extremos de la comunicación serán capaces de establecer un canal seguro de intercambio de información.
La aplicación consta de tres partes claramente diferenciadas.
En primer lugar se desarrollará un protocolo de intercambio de información usando la técnica de esteganografía, consistente en insertar mensajes de forma oculta en imágenes para establecer un canal encubierto de comunicación, de este modo el acto de la comunicación pasará inadvertido a los observadores que tengan acceso al canal. 

<p align="center">
  <img src="https://github.com/BorjaC/TMI_G01/blob/master/docus/images_wiki/documento_de_concepto/Imagen2.png"  
  width="266" height="252"/>
</p>

En segundo lugar se desarrollará una herramienta de análisis de ruido en imágenes para detectar mensajes ocultos.
La idea es incrementar la seguridad, ya que este análisis pretende garantizar que la imagen no se ha alterado demasiado. Los cambios detectados deben ser tan insignificantes que puedan ser atribuidos a la compresión del medio.

![](https://github.com/BorjaC/TMI_G01/blob/master/docus/images_wiki/documento_de_concepto/Imagen1.png)

Finalmente, se implementará un bot en Telegram, encargado de realizar las funciones de inserción y extracción de mensajes en imágenes. 
El usuario tendrá que elegir la semilla, el mensaje y la imagen dónde se quiere insertar el mensaje oculto que se desea transmitir nada más comenzar a usar la aplicación. 
A continuación, el bot generará una nueva imagen a partir de la original modificando determinados píxeles para insertar el texto. Una vez concluido este paso, el bot enviará la nueva imagen al usuario.
A partir de este momento el usuario ya podrá enviar la imagen a sus contactos. Para poder conocer el mensaje oculto, los receptores deberán enviar la imagen junto con la semilla al bot, y este les devolverá el texto detectado

# Esteganografía
### Modelo de color RGB

Su nombre procede de las siglas en inglés: Red, Green y Blue (rojo, verde y azul). Es la composición de color por medio de la adición de los tres colores primarios. 
La representación de cada componente de color permite la oscilación entre 0-255. Cada una de las componentes se representa por medio de 8 bits, es decir, para representar el color con una intensidad más clara se usaría 11111111 en notación binaria y 00000000 para una tonalidad más oscura. Con esas tres componentes una forma muy normal de representar los colores es agrupar en hexadecimal.

### Pixel

Es la unidad mínima de color que forma una imagen, emplea el modelo de color RGB. Cómo serían 8 bits por cada componente la forma común de agruparlos es en hexadecimal, donde las componentes están ordenadas en rojo, verde y azul. Así, por ejemplo, el color negro sería 0x000000, el blanco 0xFFFFFF, el rojo 0xFF0000 , el verde 0x00FF00 y el azul 0x0000FF.

### Código ASCII

Por sus siglas American Standard Code for Information Interchange o Código Estándar Estadounidense para el Intercambio de Información en español, es un código de caracteres basado en el alfabeto latino que utiliza 7 bits para representar los caracteres. ASCII fue publicado como estándar por primera vez en 1967 y fue actualizado por última vez en 1986. En la actualidad define códigos para 32 caracteres no imprimibles, de los cuales la mayoría son caracteres de control que tienen efecto sobre cómo se procesa el texto, más otros 95 caracteres imprimibles que les siguen en la numeración (empezando por el carácter espacio).

A medida que la tecnología informática se difundió a lo largo del mundo, se desarrollaron diferentes estándares y las empresas desarrollaron muchas variaciones del código ASCII para facilitar la escritura de lenguas diferentes al inglés que usan alfabetos latinos. Se pueden encontrar algunas de esas variaciones clasificadas como "ASCII Extendido", aunque en ocasiones el término se aplica erróneamente para cubrir todas las variantes, incluso las que no preservan el conjunto de códigos de caracteres original ASCII de siete bits.
Como en nuestro caso, usamos un lenguaje en el que existen estos caracteres distintos, vamos a usar el ASCII Extendido. Usa un juego de caracteres de 8 bits, en el cual los códigos 32 a 126 (0x20 a 0x7E) coinciden con los caracteres imprimibles de ASCII, así como los caracteres comúnmente llamados "de espacio", estos son los códigos de control de 8 a 13 (0x08 a 0x0D), ambos inclusive y que nos permite codificar caracteres que aparecen en nuestro lenguaje.

### Algoritmo

Lo primero que necesita el algoritmo es una imagen que cargada en un objeto Java denominado ImageRgb ,con él podemos acceder fácilmente a las componentes de color de cada pixel y en segunda instancia un texto que ocultar dentro de la imagen.
Una vez que tenemos la imagen en ese objeto, hemos optado por el método de esteganografía llamado Método LSB (Least Significant Bit) donde se reemplaza algunos de los bits menos significativos de un píxel de la imagen huésped con bits provenientes de la descodificación en bits mediante ASCII extendido del texto a ocultar. La cantidad de bits a modificar en la imagen huésped depende de la imperceptibilidad y capacidad de ocultamiento deseados. A mayor cantidad de bits modificados, menor será la imperceptibilidad, pero mayor será la capacidad de ocultamiento. Convencionalmente, los esquemas basados en LSB son reversibles, es decir que la imagen recuperada es exactamente igual a la imagen secreta original.
Luego, la misión del algoritmo es ir cogiendo bit a bit del texto a ocultar e ir modificando el bit menos significativo de una componente de color de la imagen para esconder el mensaje dentro de la misma.

### Semilla

El algoritmo anterior no indica que pixel se van a modificar, normalmente se suele hacer de una forma secuencial empezando en el primer pixel. Si nos fijamos en la imagen siguiente los cuadrados representa pixeles y los rojos sería donde guardaremos la información. Como vemos es secuencial y esto permitiría a un tercero poder conocer el texto de la imagen realizando el camino inverso.
 
![](https://github.com/BorjaC/TMI_G01/blob/master/docus/images_wiki/memoria/Imagen4.png)

Para evitar esto y añadiendo un sistema más de seguridad a nuestra herramienta, los pixeles que se van a modificar van estar distribuidos pseudo aleatoriamente.

![](https://github.com/BorjaC/TMI_G01/blob/master/docus/images_wiki/memoria/Imagen3.png)

Se nos presenta el problema de que las posiciones no pueden ser aleatorias íntegramente porque no podríamos realizar el camino inverso, a partir de una imagen obtener el texto oculto.
Con esta premisa y conociendo que hay una técnica que ya explota esta circunstancia como son las funciones hash hemos creado una forma pseudoaleatoria de obtener que pixel vamos a editar sin que un tercero pueda hacer reversible el algoritmo sin conocer el secreto.
Partiendo desde una semilla que para nosotros está formada por una cadena de 512 bits que la generamos usando métodos random de Java. Esta semilla que utilizamos en hexadecimal, vamos a ir partiéndola en trozos de tantos bits como tamaño máximo menos uno tenga el cuadrado de la imagen donde vamos a introducir el texto. Así, para un cuadrado de 2048 x 2048 partiremos en 11 bits. Estos 11 bits serán la primera coordenada de la X del pixel a editar , la Y serán los siguientes 11 bits. Así, hasta que no podamos partir más esa semilla, en ese momento usando la función hash sha512 generamos otra semilla a partir de la anterior, hasta que tengamos todas las posiciones que necesitamos para ocultar el mensaje. En caso, de que generemos la misma coordenada desechamos ese pixel y generemos otro.
Además, para dificultar la que en un futuro, sea por descubrir alguna propiedad de la función hash o porque se mejore la tecnología, si se pudiese revertir la funciona hash hemos ordenado los pixel para que no se sepa que semilla generó esa posición.
El flujo de generación de la semilla quedaría definido como sigue:

![](https://github.com/BorjaC/TMI_G01/blob/master/docus/images_wiki/memoria/Imagen2.png)

![](https://github.com/BorjaC/TMI_G01/blob/master/docus/images_wiki/memoria/Imagen1.png)

# Análisis de ruido en imágenes

Una de las dudas que nos surgía al implementar la esteganografía era si realmente un tercero sería capaz de coger la imagen donde hemos guardado la información y mirando pixel a pixel comparando con los pixeles que le rodean si resaltaría sobre los demás. Como hace los píxeles cambiados de la imagen siguiente.

![](https://github.com/BorjaC/TMI_G01/blob/master/docus/images_wiki/memoria/Imagen5.png)

Como se puede apreciar los píxeles son detectados fácilmente de manera muy visual al ser comparados con sus vecinos. Esta es la idea que queríamos probar si analizando la imagen generada en el proceso de esteganografía un algoritmo sería capaz de sacar los pixeles editados.
De esta premisa salió la herramienta que lo que hace es ir pasando pixel a pixel por la imagen y comparando el color de ese píxel con el de sus vecinos y ver si hay mucha diferencia. Lo que se trata es ver cuánto de distantes son los colores alrededor del pixel a analizar. En nuestro caso hemos decidido que si al menos un tercio de los pixeles vecinos tienen el mismo color es un pixel bueno e imaginamos que no guarda información.
Después de pasar varias imágenes por nuestra herramienta hemos concluido que en principio no seríamos capaces analizando la imagen de saber si un píxel contiene o no información oculta.

# Chatbot

La creación del bot de telegram la realizamos en un proyecto Maven de Eclipse. Antes de comenzar con el desarrollo deberemos realizar lo siguiente:
Agregaremos al archivo pom.xml la siguiente dependencia:
<dependency>
 <groupId>org.telegram</groupId>
  <artifactId>telegrambots</artifactId>
   <version>3.6</version>
</dependency>

Crear bot en Telegram.
Lo realizaremos mediante el comando /newbot que nos proporciona el bot de BotFather.
Una vez creado nos devolverá un token que deberemos referenciar en nuestro proyecto.
En el proyecto Maven crearemos una clase que herede de TelegramLongPollingBot (extends TelegramLongPollingBot), esta clase será la que se deberá instanciar desde el main de nuestro proyecto. Esta clase tendrá tres métodos:
getBotUsername() El return deberá ser el nombre que le hubiéramos dado a nuestro bot (al crearlo con BotFather).
getBotToken() El return deberá ser el token que nos hubiera asignado el BotFather al crear nuestro bot.
onUpdateReceived(), es el evento que se produce al enviar un texto o una imagen desde la aplicación de Telegram. Aquí implementamos toda la funcionalidad relacionada con la comunicación entre el usuario y el sistema, incluyendo el proceso de esteganografía.

La imagen recibida por el bot la recuperamos al detectar el evento update.getMessage().hasPhoto(). Esta imagen será del tipo List<PhotoSize>.
Para recuperar la imagen y poder realizar acciones posteriormente sobre ella, deberemos recuperar el path de la imagen enviada al bot. Utilizaremos la función getFilePath(Photosize), donde deberemos hacer un tratamiento diferenciado para los casos en los que en la propia imagen venga incluido el path (será el caso de los envíos realizados desde la aplicación de escritorio de Telegram en Windows), o en otros casos, donde deberemos obtener la ruta de la imagen a partir del objeto File al recuperar el id del archivo de la imagen (estos casos se dan en los envíos desde la app con iOS y Android, o con la aplicación de escritorio en sistemas no Windows, como Mac o Linux).

### Modelado del sistema

La siguiente imagen refleja el diagrama de casos de uso del sistema.

![](https://github.com/BorjaC/TMI_G01/blob/master/docus/images_wiki/memoria/Imagen6.png)

![](https://github.com/BorjaC/TMI_G01/blob/master/docus/images_wiki/memoria/Imagen7.png)

![](https://github.com/BorjaC/TMI_G01/blob/master/docus/images_wiki/memoria/Imagen8.png)

# Integración

La API de inserción y extracción de texto en imágenes se diseñó con la limitación de poder usarse con imágenes cuyo formato fuera mapa de bit de windows (windows bitmap) debido a la naturaleza del algoritmo LSB, el cual modifica los bits de los pixeles, y que es uno de los pocos formatos de imágenes que no comprime los pixeles respetando la modificación de los bits. Por ello, la API quedó limitada a poder usarse solo con formatos de imagen .bmp. 

En la integración con el bot nos encontramos con el problema de que Telegram implementa sus propios objetos de imágenes a los cuales aplica diferentes transformaciones, comprensión y descompresión. 

Para evitar sortear dicho problema se planteó la solución de guardar la imagen en el formato correcto y volver a cargarla para posteriormente ocultar el texto en la imagen y realizar el proceso inverso, guardarla y cargarla como objeto de imagen de telegram, a la hora de enviar la imagen. De esta forma se sortearán las trabas que impone el uso del objeto de telegram.

Al tratar de realizar el proceso de guardado, nos dimos cuenta que la la solución propuesta presentaba los problemas, primero, que había que diferenciar entre diferentes plataformas, ya que el cliente de telegram de escritorio recibe la imagen de una forma diferente a la que la recibe el cliente de móviles. Y segundo que al guardar la imagen siempre se guardaba con formato jpg.

Existia el riesgo de que telegram manipulara los archivos enviados y modificara el formato. Por ello, la integración no ha sido posible de llevar a cabo.

# Guía de usuario

La guía de usuario trata el uso de la API de esteganografía creada para la inserción de texto en imágenes. 

Para hacer uso de dicha API se puede descargar el proyecto directamente desde https://github.com/BorjaC/TMI_G01 y compilarlo manualmente para crear el .jar y  añadirlo como dependencia en los proyectos que se quiera usar.

O se usar mediante maven. Para ello los pasos a seguir son:
1. Descargar el proyecto desde https://github.com/BorjaC/TMI_G01 
2. En la raíz del proyecto ejecutar mvn clean install
3. Añadir la dependencia al proyecto donde se desea usar
		<dependency>
			<groupId>es.ucm</groupId>
			<artifactId>stenography</artifactId>
			<version>1.0</version>
		</dependency>

# Conclusiones

El tratamiento de las imágenes digitales es muy complicado debido a la naturaleza de los formatos de imagen donde se suelen aplicar transformaciones a la imagen, como la compresión o la descompresión de la imagen.

La integración con la API de telegram es costosa debido a los objetos propios que tienes... (FALTA)

Los problemas encontrados durante la realización del proyecto han sido principalmente relacionados con la integración del bot de Telegram con el proyecto que realiza el proceso de esteganografía. Estos problemas vienen dados por la diferencia de formato de imagen entre la que utiliza Telegram, formato PhotoSize y la que utiliza el proceso de esteganografía.

La esteganografía en imágenes digitales es campo con mucho recorrido que puede llegar a usarse como canal seguro para ocultar información y llegar a ser muy util.

# Referencias

* [https://www.xataka.com/historia-tecnologica/cuando-una-imagen-oculta-mas-informacion-de-lo-que-parece-que-es-y-como-funciona-la-esteganografia](https://www.xataka.com/historia-tecnologica/cuando-una-imagen-oculta-mas-informacion-de-lo-que-parece-que-es-y-como-funciona-la-esteganografia)
* [https://es.wikipedia.org/wiki/Historias_(Her%C3%B3doto)](https://es.wikipedia.org/wiki/Historias_(Her%C3%B3doto))
* [http://kuboosoft.blogspot.com.es/2012/07/oculta-lo-que-quieras-en-cualquier.html](http://kuboosoft.blogspot.com.es/2012/07/oculta-lo-que-quieras-en-cualquier.html)
* [https://www.pabloyglesias.com/mundohacker-esteganografia/](https://www.pabloyglesias.com/mundohacker-esteganografia/)

Repositorios de este proyecto:
* Api: [https://github.com/BorjaC/TMI_G01](https://github.com/BorjaC/TMI_G01)
* Bot: [https://github.com/BorjaC/TMI_G01_Bot](https://github.com/BorjaC/TMI_G01_Bot)
* Herramienta de análisis: [https://github.com/BorjaC/TMI_G01_Analisis_de_imagen](https://github.com/BorjaC/TMI_G01_Analisis_de_imagen)
