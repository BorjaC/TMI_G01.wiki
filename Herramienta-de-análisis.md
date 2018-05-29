Una de las dudas que nos surgía al implementar la esteganografia era si realmente un tercero sería capaz de coger la imagen donde hemos guardado la información y mirando pixel a pixel comparando con los pixeles que le rodean si resaltaría sobre los demás. Como hace los pixeles cambiados de la imagen siguiente.

[[https://github.com/BorjaC/TMI_G01/raw/master/images/flor.png|alt=flower]]

Como se puede apreciar los pixeles son detectados fácilmente de manera muy visual al ser comparados con sus vecinos. Esta es la idea que queríamos probar si analizando la imagen generada en el proceso de esteganografia un algoritmo sería capaz de sacar los pixeles editados.

De esta premisa salió la herramienta que lo que hace es ir pasando pixel a pixel por la imagen y comparando el color de ese pixel con el de sus vecinos y ver si hay mucha diferencia. Lo que se trata es ver cuánto de distantes son los colores alrededor del pixel a analizar. En nuestro caso hemos decido que si al menos un tercio de los pixeles vecinos tienen el mismo color es un pixel bueno e imaginamos que no guarda información.

Después de pasar varias imágenes por nuestra herramienta hemos concluido que en principio no seriamos capaces analizando la imagen de saber si un pixel contiene o no información oculta.

