### Bot
La creación del bot de telegram la realizamos en un proyecto Maven de Eclipse. Antes de comenzar con el desarrollo deberemos realizar lo siguiente:

* Agregaremos al archivo pom.xml la siguiente dependencia:<br>
`    <dependency>`<br>
        &nbsp;&nbsp;&nbsp;`<groupId>org.telegram</groupId>`<br>
        &nbsp;&nbsp;&nbsp;`<artifactId>telegrambots</artifactId>`<br>
        &nbsp;&nbsp;&nbsp;`<version>3.6</version>`<br>
    `</dependency>`

* Crear bot en Telegram. 
  -  Lo realizaremos mediante el comando /newbot que nos proporciona el bot de BotFather. 
  -  Una vez creado nos devolverá un token que deberemos referenciar en nuestro proyecto.


En el proyecto Maven crearemos una clase que herede de TelegramLongPollingBot (_extends TelegramLongPollingBot_), esta clase será la que se deberá instanciar desde el main de nuestro proyecto. Esta clase tendrá tres métodos:

* getBotUsername()
El _return_ deberá ser el nombre que le hubiéramos dado a nuestro bot (al crearlo con BotFather).

* getBotToken()
El _return_ deberá ser el token que nos hubiera asignado el BotFather al crear nuestro bot.

* onUpdateReceived(), es el evento que se produce al enviar un texto o una imagen desde la aplicación de Telegram.
Aquí implementamos toda la funcionalidad relacionada con la comunicación entre el usuario y el sistema, incluyendo el proceso de esteganografía.

La imagen recibida por el bot la recuperamos al detectar el evento update.getMessage().hasPhoto(). Esta imagen será del tipo List`<PhotoSize>`.

Para recuperar la imagen y poder realizar acciones posteriormente sobre ella, deberemos recuperar el path de la imagen enviada al bot. Utilizaremos la función getFilePath(Photosize), donde deberemos hacer un tratamiento diferenciado para los casos en los que en la propia imagen venga incluido el path (será el caso de los envíos realizados desde la aplicación de escritorio de Telegram en Windows), o en otros casos, donde deberemos obtener la ruta de la imagen a partir del objeto File al recuperar el id del archivo de la imagen (estos casos se dan en los envíos desde la app con iOS y Android, o con la aplicación de escritorio en sistemas no Windows, como Mac o Linux).

### Conversión formato imagen Telegram --> Esteganografía

Dado que el formato de imagen tratado por Telegram es PhotoSize y que el proceso de esteganografía requiere el formato BufferedImage se requiere de una conversión, en nuestro caso se decidió realizar esta conversión en el proyecto del bot.

Para realizar esta conversión se ha intentado realizarlo de varias maneras, entre las que se encuentran:
* Una conversión directa de tipos.
* Almacenar la imagen en local a partir de la ruta obtenida de la imagen para a continuación realizar esta conversión.

Los procedimientos anteriores finalmente resultaron sin éxito, en el primer caso porque el formato PhotoSize no admite una conversión directa y en el segundo caso porque tampoco permitía el cambio de imagen al formato buscado.









