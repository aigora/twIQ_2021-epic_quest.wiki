# ↙⨸⨷⨸⨷⨸⨷⨸↘
# ⨭↣EPIC QUEST↢⨮
# ↖⨸⨷⨸⨷⨸⨷⨸↗

***

## _`"Todo gran jugador, ha de probar grandes juegos"-Javi`_

[Ir a otros](https://github.com/aigora/twIQ_2021-epic_quest/wiki/Otros:)

![](https://github.com/aigora/twIQ_2021-epic_quest/blob/master/Images/logo.png)

### ¿En que consiste?😲
EPICQUEST, es un juego de rol-didáctico estilo Profesor-Layton en el que el usuario comienza una historia, y mediante sus conocimientos matemáticos e ingenio deberá resolver una serie de preguntas para poder superar el juego o perecer en el intento. (Le advertimos que no lo ponemos fácil)

***
### Introducción:🧐

**Epic Quest** surgió debido a la unión de diversos gustos acerca de los videojuegos que más nos habían influenciado a los _developers_ durante nuestra vida, y en especial nuestra infancia. Este proyecto tiene su inicio a principios del segundo semestre de la carrera universitaria, pero únicamente como idea, ya que se trataba de un trabajo para la asignatura de **Informática** y apenas se nos habían empezado a mostrar el lenguaje de programación en el que se encuentra escrito el programa, **C**.
En un principio no sabíamos de qué manera orientar esa idea primigenia, ya que las propuestas eran abundantes y muy diversas, desde un programa más práctico que sirviera para la realización de gran variedad de operaciones estadísticas (o uno relacionado con nuestro campo de estudio principal, la química), hasta juegos de gran capacidad de interacción por parte del usuario, más dinámicos y de menor complejidad argumental y estructural. Pero, tras días de análisis y debate, surgió una idea final, que en su gran mayoría sería la que llevaríamos a cabo en nuestro proyecto, es decir, un **juego lógico-narrativo**, el cual se procede a detallar a continuación.

***

### El juego como sistema:🙄
Este es un programa cuya principal funcionalidad es contar una historia (a elección del usuario) mientras va imponiendo al jugador pequeñas pruebas lógicas durante su avance. Para que esto fuera posible, se han utilizado diversas funcionalidades, tales como gran cantidad de **bucles** para la repetición sistemática de procesos de control como la detección de errores por parte del usuario, entre muchos otros; **estructuras** para la mejor distribución de distintos apartados del programa en pequeños grupos, como pueden ser las respuestas correspondientes a cada pregunta de cada historia; una cantidad considerable de **funciones** con la intención de simplificar ciertos subprocesos muy repetitivos como el sistema de monedas o el de vidas entre otros; y finalmente, la utilización de un sistema de lectura y escritura de **ficheros** con el fin de almacenar grandes cantidades de información requeridas en el programa, siendo un claro ejemplo las historias.

***

### Descripción del juego:😁

Una vez el usuario inicia el juego le aparecerá un menú en el que se le presenta el título del juego donde además aparece un texto dando indicaciones para poder disfrutar más de la experiencia de juego.

![](https://github.com/aigora/twIQ_2021-epic_quest/blob/master/Images/Captura_inicio.png)

Al usuario se le pedirá pulsar la tecla "enter" para avanzar en el menú, poco después se le pedirá su nombre (El cual llevará su personaje), lo cual dará paso a una ventana donde saldrán muchos tipos de personajes variados donde el usuario deberá elegir el que más le convenga, apetezca, o se sienta identificado, esto es a elección del usuario.

![](https://github.com/aigora/twIQ_2021epic_quest/blob/master/Images/Captura_Personajes.png)

Antes de poder comenzar la historia, al jugador se le dará la opción de leer o no las instrucciones, si selecciona **sí** se le abrirá una ventana con las instrucciones la cual dice así.

     Las instrucciones y normas son básicas:

      -El jugador ha de ir resolviendo una serie de preguntas para avanzar en la historia.

      -Se comienza con determinada vida y monedas, según el nivel de dificultad escogido.

      -Las monedas se pueden utilizar para comprar las soluciones a los acertijos, etc.

      -No esta permitido hacer trampas, el jugador obtendrá un fichero con sus estadísticas durante el juego.


Ahora al jugador se le pedirá elegir una de las dos historias lo que implica que el usuario podrá elegir una de las dos aventuras, las cuales tienen una trama y pruebas diferentes, además de que el jugador participara con menos vidas y menos monedas (las monedas son un beneficio que se le ofrece al jugador para así saltarse pruebas en las que esta atascado) en la segunda historia lo que hace que esta sea mas difícil.

![](https://github.com/aigora/twIQ_2021-epic_quest/blob/master/Images/Captura_Eleccion_Historia.png)

A continuación al jugador le aparecerá una breve introducción dando así paso al prologo lo que inicia la trama y el juego (en este caso hemos elegido la historia numero 1)


![](https://github.com/aigora/twIQ_2021-epic_quest/blob/master/Images/Captura_prologo.png)

Al jugador se le pedirá pulsar la tecla "enter" para iniciar la primera prueba, antes de cada prueba siempre va a haber un texto continuando la historia e introduciendo también la prueba dada.

![](https://github.com/aigora/twIQ_2021-epic_quest/blob/master/Images/Captura_primera_prueba.png)

Si se responde una respuesta de forma errónea dará paso a una cara de decepción y un mensaje diciendo "La solución es incorrecta" , además se le quitara una vida al jugador, pero también se le dará la opción de gastar 2 monedas para superar la prueba o de volver a introducir una respuesta. Si este elige la tienda (gastar 2 monedas) , el jugador pasara de prueba, pero si elige introducir otra respuesta el jugador no gastara monedas , pero si falla otra vez la respuesta perderá vidas hasta que se quede sin ellas, haciendo así que aparezca un mensaje de "game over" , pero si acierta la respuesta pasara de prueba con las vidas restantes que le queden


-Imagen de GAME OVER (cuando se queda sin vidas)

IMAGEN DE UNA VEZ QUE NO TENGAS VIDAS , EL MENSAJE QUE SALE

-Imagen de prueba superada eligiendo la opción de tienda

IMAGEN PRUEBA 1 SUPERADA EDU (MEDIANTE LA OPCION DE TIENDA)

Si se responde una respuesta de forma correcta aparecerá un mensaje que dice "La solución es correcta" y se imprimirán las vidas y monedas restantes del jugador

-Imagen prueba superada

IMAGEN PUEBA 1 DE EDU SUPERADA

El jugador continuara superando las pruebas mientras que la historia avanza y si consigue superar todas las pruebas teniendo alguna vida restante se le presentara el final del juego, donde se le felicita por conseguir completar la historia. Después de esto al jugador se le ofrecerá jugar de nuevo y si este dice que "no" el juego acabara , pero si responde "si" se le permitirá la opción de poder tener un ventaja extra en cualquiera de la historia que desee jugar.

IMAGEN HACKS

Al jugador se le ofrecen estos hacks que supondrán un cambio en la siguiente sesión de juego.

-Hack de inmortalidad

     Se le permitirá al jugador tener vidas y monedas infinitas

-Hack para saltarse alguna parte

     Como bien dice el nombre se le permitirá al jugador saltarse las partes que el desee

-Ambos hacks

     Este hack permite al jugador tener tanto el hack para saltarse partes como el de las vidas y monedas infinitas

-Ningún hack

     Si se selecciona esta opción se le felicitara al jugador por volver a iniciar el juegos sin disponer de ninguna ventaja extra






***

### Funcionalidad del juego:😉

Para poder entender el código de este programa de la forma más óptima, es necesario hacer una división dentro de este apartado entre las funcionalidades que conforman el núcleo de este, y las _"periféricas"_, es decir, aquellas que son externas al **main** o que son utilizadas sin ningún tipo de conexión con el resto. 
#### Funciones internas:
Justo en el inicio del código, tras la declaración de las librerías utilizadas, se encuentra una estructura, que es la encargada del almacenaje de las respuestas de cada una de las historias. 

`struct respuesta{`
`char nresp1[N],nresp2[N],nresp3[N],nresp4[N],nresp5[N],nresp6[N],nresp7[N],nresp8[N],nresp9[N],nresp10[N];`
`};` 

Esta será utilizada en la sección de la impresión de las partes de la historia y y de la comprobación de las respuestas, de la forma:

```

if(strcmp(respu,respuestas[difi-1].nresp1)==0){ //Comparamos la respuesta introducida con la respuesta correcta de un vector estructuras
 	    	
     caraacierto(); //Dibujamos una cara curiosa
 	    	
     i=1; //Si se cumple lo anterior se termina la parte
        
} else{ //Si la respuesta intrudicuda es incorrecta se ejecuta el else
 	    	
     carafallo(); //Dibujamos una cara curiosa triste
 	    	
     printf("Vuelva a introducir otra respuesta o introduzca 'tienda' para comprar la solución la cual le cuesta 2 monedas:\n");
 	    	
     vidas--; //Se le quita una vida
 	    	
     fflush(stdin); //Borramos el buffer de entrada
 	    	
     gets(respu);

```

Donde la función _strcmp_ comprueba la similitud entre la respuesta dada por el usuario y la guardada en esta estructura.

A continuación, dentro ya del _Main_ se engloban todas las funcionalidades en el interior de un bucle que finalizará cuando el usuario introduzca la palabra _no_ al finalizar la historia pertinente:

```

do{

} while(fin==0);//bucle que ejecuta todo el programa hasta que queramos terminarlo

```

Dentro de la sección de las preguntas, se utilizaron funciones de menor categoría como las de impresión de caras:

```

if(strcmp(respu,respuestas[difi-1].nresp1)==0){ //Comparamos la respuesta introducida con la respuesta correcta de un vector estructuras
 	    	caraacierto(); //Dibujamos una cara curiosa
 	    	i=1; //Si se cumple lo anterior se termina la parte
        } else{ //Si la respuesta intrudicuda es incorrecta se ejecuta el else
 	    	carafallo();

```

Y otras funciones de menor categoría como las de monedas, vidas o clases:

```

moneda(monedas); //Se imprimen las monedas
vida(vidas); //Se imprimen las vidas

```

Además de estas, se utilizaron funciones de mayor complejidad como la de hacks, donde se podrán elegir mediante un switch-case el tipo y la cantidad de estos:


```

while (h==0){
		 			hack();
		 			scanf("%d",&hacks); //Se le pregunta que hack quiere elegir o si prefiere continuar sin ellos
		 			switch (hacks){
		 				case 0://Hack de vidas y monedas infinitas
		 					monedas=1000;
		 					vidas=1000;
		 					printf("Hack activado, pulse enter\n");
		 					fflush(stdin);
		 					gets(espacios);
		 					h=2;
		 					break;
		 				case 1://Hack para poder saltarse partes
		 					    printf("¿Cuántas partes quiere saltar?\n");
                			    scanf("%d",&sal); //Se pregunta cuantas partes se quiere saltar
                			    for (i=0;i<sal;i++){//bucle que para preguntar las n partes saltadas
		 		     			printf("Introzuca un numero: (comenzando la primera parte por 1=pregunta 1)\n");
		 		     			scanf("%d",&saltar);
		 		     			partes[saltar-1]=1;//la  parte saltada se cambia para que no se cumpla la condición para que se realice 
				 			}
				 			h=1;
                            break;
		    			case 2://Hack para tener vidas y monedas infinitas y tambien poder saltarse partes
		    				 monedas=1000;
		 					 vidas=1000;
		 					 printf("¿Cuántas partes quiere saltar?\n");
                			 scanf("%d",&sal); //Se pregunta cuantas partes se quiere saltar
                			 for (i=0;i<sal;i++){
		 		     			printf("Introzuca un número: (comenzando la primera parte por 1=pregunta 1)\n");
		 		     			scanf("%d",&saltar);
		 		     			partes[saltar-1]=1;
				 			 }
				 			 h=2;
				 			 break;
		    			case 3://Si se escoge la opcion 3 la cual se presenta como "Ninguno" entonces se le felicitara al jugador por no  elegir ningun hack
		   	     			printf("Gracias por no usar hacks :D .\n");
		   	     			h=1;
		   	     			break;
					}

```

Otra de estas funciones más complejas sería la de estadísticas, que creará y guardará en un fichero las estadísticas de los distintos usuarios que utilicen ese programa y logren pasárselo al menos una vez:


`estadisticas(nombre,10,personaje,10,vidas,monedas); //Estadisticas de partida concreta de jugador especifico`

Existen también dentro del programa algunas pequeñas funciones distribuidas en diversas secciones como la de limpiar pantalla o las de cambiar colores:

`system("cls"); //Limpiar pantalla`


`system ("color 89"); //Cambio de color del fondo`


En la sección de los ficheros, se ha implementado una serie de funcionalidades que permiten leer fragmentos de la historia:


```

for(i=0;i<tamanoparte[part];i++){//Imprimimos todos los caracteres que tiene el prólogo
			printf("%c",historia[i]);
		}

```



**Diagrama de flujo:**


![Diagrama de flujo EPIC GUEST](https://github.com/aigora/twIQ_2021-epic_quest/blob/master/Images/Diagrama%20de%20flujo.png)

En el diagrama de flujo, se explica el funcionamiento del juego de manera sencilla, primero se se imprime el inicio del juego (funcionalidad básica, pedir datos iniciales), a continuación se imprimen unas normas e instrucciones si se quiere, más adelante comienza el juego, es decir a imprimirse las partes de la historia con su correspondiente pregunta, si esta es acertada continua el juego pasando a la siguiente pregunta, sino se le imponen al jugador una serie de penalizaciones,  hasta que no introduzca una respuesta correcta o compre esta y así hasta n preguntas (depende de la historia escogida). Tras superar las n preguntas, se pregunta al usuario si quiere volver a jugar o terminar el programa. Si el usuario responde si (volver a  jugar), le otorgamos la opción de activar o no unos hacks.


⨁⨂⨁⨂⨁⨂⨁⨂⨁⨂⨁⨂⨁⨂⨁⨂⨁⨂⨁⨂⨁

Gracias por llegar hasta aquí.😇

⨁⨂⨁⨂⨁⨂⨁⨂⨁⨂⨁⨂⨁⨂⨁⨂⨁⨂⨁⨂⨁


