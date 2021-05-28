# ↙⨸⨷⨸⨷⨸⨷⨸↘
# ⨭↣EPIC QUEST↢⨮
# ↖⨸⨷⨸⨷⨸⨷⨸↗

***

## _`"Todo gran jugador, ha de probar grandes juegos"-Javi`_

![](https://github.com/aigora/twIQ_2021-epic_quest/blob/master/Images/logo.png)

### ¿En que consiste?😲
EPICQUEST, es un juego de rol-didáctico estilo Lrofesor-Layton en el que el usuario comienza una historia, y mediante sus conocimientos matemáticos e ingenio deberá resolver una serie de preguntas para poder superar el juego o perecer en el intento. (Le adevertimos que no lo ponemos fácil)

***
### Introducción:🧐

**Epic Quest** surgió debido a la unión de diversos gustos acerca de los videojuegos que más nos habían influenciado a los _developers_ durante nuestra vida, y en especial nuestra infancia. Este proyecto tiene su inicio a principios del segundo semestre de la carrera universitaria, pero únicamente como idea, ya que se trataba de un trabajo para la asignatura de **Informática** y apenas se nos habían empezado a mostrar el lenguaje de programación en el que se encuentra escrito el programa, **C**.
En un principio no sabíamos de qué manera orientar esa idea primigenia, ya que las propuestas eran abundantes y muy diversas, desde un programa más práctico que sirviera para la realización de gran variedad de operaciones estadísticas (o uno relacionado con nuestro campo de estudio principal, la química), hasta juegos de gran capacidad de interacción por parte del usuario, más dinámicos y de menor complejidad argumental y estructural. Pero, tras días de análisis y debate, surgió una idea final, que en su gran mayoría sería la que llevaríamos a cabo en nuestro proyecto, es decir, un **juego lógico-narrativo**, el cual se procede a detallar a continuación.

***

### El juego como sistema:🙄
Este es un programa cuya principal funcionalidad es contar una historia (a elección del usuario) mientras va imponiendo al jugador pequeñas pruebas lógicas durante su avance. Para que esto fuera posible, se han utilizado diversas funcionalidades, tales como gran cantidad de **bucles** para la repetición sistemática de procesos de control como la detección de errores por parte del usuario, entre muchos otros; **estructuras** para la mejor distribución de distintos apartados del programa en pequeños grupos, como pueden ser las respuestas correspondientes a cada pregunta de cada historia; una cantidad considerable de **funciones** con la intención de simplificar ciertos subprocesos muy repetitivos como el sistema de monedas o el de vidas entre otros; y finalmente, la utilización de un sistema de lectura y escritura de **ficheros** con el fin de almacenar grandes cantidades de información requeridas en el programa, siendo un claro ejemplo las historias.

***

### Descripción del juego:😁

Una vez el usuario inicia el juego le aparecerá un menú en el que se le presenta el titulo del juego donde además aparece un texto dando indicaciones para poder disfrutar mas de la experiencia de juego.

![](https://github.com/aigora/twIQ_2021-epic_quest/blob/master/Images/Captura_inicio.png)

Al usuario se le pedirá pulsar la tecla "enter" para avanzar en el menú, poco después se le pedirá su nombre (El cual llevara su personaje) , lo que esto dará paso a una ventana donde saldrán muchos tipos de personajes variados en el que el usuario deberá elegir el que más le convenga , apetezca , o se sienta identificado , esto es a elección del usuario.

IMAGEN PERSONAJES

Antes de poder comenzar la historia al jugador se le dará la opción de leer o no las instrucciones, si selecciona si se le abrirá una ventana con las instrucciones la cual dice asi.

     Las intrucciones y normas son básicas:

       -El jugador ha de ir resolviendo una serie de preguntas para avanzar en la historia.

       -Se comienza con determinada vida y monedas, según el nivel de dificultad escogido.

       -Las monedas se pueden utilizar para comprar las soluciones a los acertijos, etc.

       -No esta permitido hacer trampas, el jugador obtendrá un fichero con sus estadísticas durante el juego.


Ahora al jugador se le pedirá elegir una de las dos historias lo que implica que el usuario podrá elegir una de las dos aventuras las cuales tienen una trama y pruebas, diferentes además de que el jugador participara con menos vidas y menos monedas (las monedas son un beneficio que se le ofrece al jugador para así saltarse pruebas en las que esta atascado) en la segunda historia lo que hace que esta sea mas difícil.

IMAGES ELECCION DE HISTORIA

A continuación al jugador le aparecerá una breve introducción dando así paso al prologo lo que inicia la trama y el juego (en este caso hemos elegido la historia nuero 1).

IMAGEN INTRODUCCION

IMAGEN PROLOGO

Al jugador se le pedirá pulsar la tecla "enter" para iniciar la primera prueba, antes de cada prueba siempre va a haber un texto continuando la historia e introdeujendo también la prueba dada.

IMAGEN PRIMERA PRUEBA (EDU)

Si se responde una respuesta de forma errónea dará paso a una cara de decepción y un mensaje diciendo "La solución es incorrecta" , además se le quitara una vida al jugador, pero también se le dará la opción de gastar 2 monedas para superar la prueba o de volver a introducir una respuesta. Si este elige la tienda (gastar 2 monedas) , el jugador pasara de prueba, pero si elige introducir otra respuesta el jugador no gastara monedas , pero si falla otra vez la respuesta perderá vidas hasta que se quede sin ellas, haciendo así que aparezca un mensaje de "game over" , pero si acierta la respuesta pasara de prueba con las vidas restantes que le queden.

-Imagen de prueba fallida.

IMAGEN DE PRUEBA UNO EDU FALLIDA

-Imagen de GAME OVER (cuando se queda sin vidas).

IMAGEN DE UNA VEZ QUE NO TENGAS VIDAS , EL MENSAJE QUE SALE

-Imagen de prueba superada eligiendo la opción de tienda.

IMAGEN PRUEBA 1 SUPERADA EDU (MEDIANTE LA OPCION DE TIENDA)

Si se responde una respuesta de forma correcta aparecerá un mensaje que dice "La solución es correcta" y se imprimirán las vidas y monedas restantes del jugador.

-Imagen prueba superada.

IMAGEN PUEBA 1 DE EDU SUPERADA

A continuación irán apareciendo el resto de pruebas junto a la historia correspondiente.

Una vez que el jugador consigue superar todas las pruebas con al menos una vida restante dará paso al final del juego donde se le felicita al jugador. Después de esto se le ofrecerá volver a jugar y si este elige no , se acaba el juego , pero si elige si se le ofrecerá jugar de nuevo pero teniendo disposición un unos hacks lo que le dará significativa ventaja a la hora de jugar la historia que elija .

IMAGEN DE LOS HACKS

-Hack de inmortalidad.

     Se le permite al jugador realizar cualquier historia con vidas y monedas infinitas.

-Hack para saltarse pruebas.

     Como bien dice su nombre se le permitirá al jugador saltarse el numero de pruebas que el desee.

-Ambos hacks.

     Este hack le permite al jugador tanto saltarse las pruebas que el desee como tener vidas y monedas infinitas.

-También se le ofrece al jugador el jugar sin ningún hack.

     Si se elige esta opción se felicitará al usuario por jugar honestamente.






### Funcionalidad del juego:😉







