# Bot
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






