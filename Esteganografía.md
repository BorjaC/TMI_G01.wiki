# Algoritmo de esteganografía.

## Introducción

Antes de explicar el algoritmo de esteganografía, es necesario entender los siguientes conceptos.

### Modelo de color RGB

Proviene de las siglas en ingles Red, Green y Blue (rojo, verde y azul). Es la composición de color por medio de la adición de los tres colores primarios colores. (TODO) La representación de cada componente de color permite la oscilación entre 0-255. Cada una de las componentes es representada con 8 bits, es decir, para representar el color con una intensidad más clara se usaría 11111111 en notación binaria y 00000000 para una tonalidad más oscura. Con esas tres componentes una forma muy normal de representar los colores es agrupar en hexadecimal.

### Pixel: 
Es la unidad mínima de color que forma una imagen, emplea el modelo de color RGB. Como serían 8 bits por cada componente la forma común de agruparlo es en hexadecimal, donde la componentes están ordenadas en rojo, verde y azul.  Así, por ejemplo, el color negro sería 0x000000, el negro 0xFFFFFF, el rojo 0xFF0000 , el verde 0x00FF00 y el azul 0x0000FF.
 
### Código ASCII: 
Por sus siglas American Standard Code for Information Interchange o Código Estándar Estadounidense para el Intercambio de Información en español, es un código de caracteres basado en el alfabeto latino que utiliza 7 bits para representar los caracteres. ASCII fue publicado como estándar por primera vez en 1967 y fue actualizado por última vez en 1986. En la actualidad define códigos para 32 caracteres no imprimibles, de los cuales la mayoría son caracteres de control que tienen efecto sobre cómo se procesa el texto, más otros 95 caracteres imprimibles que les siguen en la numeración (empezando por el carácter espacio).

A medida que la tecnología informática se difundió a lo largo del mundo, se desarrollaron diferentes estándares y las empresas desarrollaron muchas variaciones del código ASCII para facilitar la escritura de lenguas diferentes al inglés que usaran alfabetos latinos. Se pueden encontrar algunas de esas variaciones clasificadas como "ASCII Extendido", aunque en ocasiones el término se aplica erróneamente para cubrir todas las variantes, incluso las que no preservan el conjunto de códigos de caracteres original ASCII de siete bits.

Como en nuestro caso, usamos un lenguaje en el que existen estos caracteres distintos, vamos a usar el ASCII Extendido.  Usa un juego de caracteres de 8 bits, en el cual los códigos 32 a 126 (0x20 a 0x7E) coinciden con los caracteres imprimibles de ASCII, así como los caracteres comúnmente llamados "de espacio", estos son los códigos de control de 8 a 13 (0x08 a 0x0D), ambos inclusive y que nos permite codificar caracteres que aparecen en nuestro lenguaje.


## Algoritmo

Lo primero que necesita el algoritmo es una imagen que cargada en un objeto Java denominado ImageRgb ,con el podemos acceder fácilmente a las componentes de color de cada pixel y en segunda instancia un texto que ocultar dentro de la imagen.

Una vez que tenemos la imagen en ese objeto, hemos optado por el método de estaganografia llamado **Método LSB** (Least Significant Bit) donde se reemplaza algunos de los bits menos significativos de un píxel de la imagen huésped con bits provenientes de la descodificación en bits mediante ASCII extendido del texto a ocultar. La cantidad de bits a modificar en la imagen huésped depende de la imperceptibilidad y capacidad de ocultamiento deseados. A mayor cantidad de bits modificados, menor será la imperceptibilidad, pero mayor será la capacidad de ocultamiento.
Convencionalmente, los esquemas basados en LSB son reversibles, es decir que la imagen recuperada es exactamente igual a la imagen secreta original.

Luego, la misión del algoritmo es ir cogiendo bit a bit del texto a ocultar e ir modificando el bit menos significativo de una componente de color de la imagen para esconder el mensaje dentro de la misma.


## Semilla

El algoritmo anterior no indica que pixel se van a modificar, normalmente se suele hacer de una forma secuencial empezando en el primer pixel. Esto permitiría a un tercero poder conocer el texto de la imagen realizando el camino inverso. Como no queremos que esto pase, además, añadiendo un sistema más de seguridad a nuestra herramienta, hemos decidido que los pixeles que se van a modificar van estar distribuidos pseudoaleatoriamente. 

Con esta decisión se nos presenta un problema las posiciones no pueden ser aleatorias íntegramente porque no podríamos realizar el camino inverso,  a partir de una imagen obtener el texto oculto. 

Con esta premisa y conociendo que hay una técnica que ya explota esta circunstancia como son las funciones hash hemos creado una forma pseudoaleatoria de obtener que pixel vamos a editar sin que un tercero pueda hacer reversible el algoritmo sin conocer el secreto.

### Como funciona

Vamos a partir desde una semilla que para nosotros esta formada por una cadena de 512 bits que la generamos usando métodos random de Java. Esta semilla que utilizamos en hexadecimal, vamos a ir partiendola en cachos de tantos bits como tamaño máximo menos uno tenga el cuadrado de la imagen donde vamos a introducir el texto. Así, para un cuadrado de 2048 x 2048 partiremos en 11 bits. Estos 11 bits serán la primera coordenada de la X del pixel a editar , la Y serán los siguientes 11 bits. Así, hasta que no podamos partir más esa semilla, en ese momento usando la función hash sha512 generaremos otra semilla a partir de la anterior, hasta que tengamos todas las posiciones que necesitamos para ocultar el mensaje. En caso, de que generemos la misma coordenada desechamos ese pixel y generemos otro.

Además, para dificultar la que en un futuro, sea por descubrir alguna propiedad de la función hash o porque se mejore la tecnología, si se pudiese revertir la funciona hash hemos ordenado los pixel para que no se sepa que semilla genero esa posición.

