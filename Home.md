# El proyecto

El juego existe de un mundo virtual, lo cual debería verse como una fabrica de robots. En ese mundo, el jugador tiene que colectar algunos chips que contienen información sobre la fabrica, y llegar al fin para extraer esa información.

Para llegar al fin, el jugador tiene que recoger tarjetas que le dan entrada a diferentes partes de la fabrica, donde tiene que buscar los chips. Pero mientras está navegándose por la fabrica, el jugador va a encontrarse con robots que le quieren parar y matar.  Los robots perseguirán al jugador si lo pueden ver, si no siguen su camino a puntos fijos y a veces aleatorios (depende del tipo de enemigo - en mi juego hay dos tipos, lo que se explica en https://github.com/DEV21-G07/practica2/wiki/Las-pruebas en la parte sobre "Los enemigos").

El jugador puede disparar al robot para defenderse (pero lo mejor es evitarlos) y puede destruir los spawners de los robots para qué dejan de aparecer en el mundo. Disparando va perdiendo balas, por eso hay paquetes de munición que se puede recoger para tener más balas. Los robots también pueden dañar al jugador, quitándose las vidas. Después de un tiempo esas vidas se recuperan.

----

# Proceso

## Preproducción (Oct 14)

#### Estética 
Primero había que decidir para usar el sci-fi pack  (https://www.unrealengine.com/marketplace/en-US/product/modular-scifi-season-2-starter-bundle) o crear el mundo desde cero. Utilizar el mundo ya hecho podría resultar más difícil, ya que hay muchos detalles y extender ese mundo con muchos detalles podría tomar más tiempo. Pero si pensamos en la estética, seguramente será mejor con el mundo sci-fi, lo que hará el mundo parecer a la realidad más que si yo hubiera hecho el escenario. 

#### Planificación
Habrá que averiguar como hacer los AIs. Por eso también hay que investigar como funcionan los Nav Meshes.

Después de eso, iré haciendo todos los objetos que se necesita para la jugabilidad del juego, antes de preocuparme con como se va a ver el mapa. 

Cuando todo funcione bien, voy a empezar con añadir más partes de la fabrica. Quiero que el mapa sea un pasillo grande, a veces pasando una sala más grande. Así el jugador va abriendo las puertas una por una hasta que llega a la ultima puerta.

A veces hay que haber trampas como objetos un poco escondidos, o pequeñas salas escondidas para que el jugador que no tenga cuidada abra la puerta equivocada.

## Produccion

**Fri 29 Oct - feature: add initial menu, play and exit options**: Cuando el jugador abre el juego, ve un menu inicial con las opciones para jugar, configurar, o salir. En este commit solo implementé la opcion para jugar y salir.

**Fri 29 Oct - feature: pause menu**: El menu de pausa es igual al menu inicial. Solo el boton de "jugar" cambiara a "seguir jugando" y habra un texto diciendo que el juego esta pausado.

**Sun 31 Oct - feature: add start of configuration menu**: He empezado con el menu de configuracion, que en este commit solo tiene la opcion de cambiar la resolucion (hay 4 opciones).

**Sun 31 Oct - feature: add end menu**: Cuando el jugador obtiene el oro, el juego se acaba y el jugador puede ver un menu que le da la opcion de salir, o jugar otra vez.

**Wed 3 Nov - feature: add timer, start landscape**: Este es el empiezo del HUD, en donde el jugador puede ver cuanto tiempo le queda de una habilidad. Por eso, tuve que cambiar el codigo del jugador cuando toca una pocima. En la practica 1, lo hice con un delay. Pero ahora necesito algo que puede actualizar el tiempo que le queda al jugador. Por eso, uso un Timer de UE4, que cada x segundos va actualizando un percentaje, que se necesita para el progress bar. En este commit también empezé a jugar un poco con el landscape y los textures.

**Thu 4 Nov - feature: automatic landscape**: Para darle un poco mas de realidad a las montanas y para no tener que hacerlo todo con la mano, hice que solo hay snow/grass en partes que no tienen demasiada inclinacion (como en el mundo real).

**Fri Nov 5 - feature: realistic mountains**: Por el momento las montanas se ven un poco fluido, no como montanas deberian verse. Con la herramienta "erosion" pude hacer que se ve un poco mas realista.

**Fri Nov 5 - fix: adjust HUD code**: Hay dos "timers", uno para correr y uno para saltar. Aun tuve que implementar lo de correr, y ademas cambie la repeticion de 1 segundo a 0,x segundos para que el progress bar va bajandose sin saltos.

**Fri Nov 5 - package: add spruce forest**: Anadir el "spruce forest" usando git LFS para ficheros grandes.

**Nov 8 - feature: start foliage**: Empezar a poner los arboles por el tereno. Aqui empeze

**Nov 9 - feature: add to landscape, add blocking volumes**:

**Wed Nov 10 - fix: restructure files in folders**:

**Wed Nov 10 - fix: restructure levelmap assets**:

**Wed Nov 10: fix: make lighting dynamic, fix widget layouts**:

----

# Diseño del juego 
## Jugabilidad

### Mecánica
**Salud**
- El jugador tiene 10 vidas 
- Al tocar un robot, el jugador pierde una vida. Después sigue perdiendo vidas cada 1 segundo.
- El jugador recupera vida cada 5 segundos.

**Combate**
- El jugador pierde balas mientras está disparando.
- Se puede matar a los robots disparándolos 3 veces.
- Se puede destruir los spawners disparándolos 3/4/5 veces (depende del nivel).

**Coleccionar**
- El jugador puede recoger munición caminando sobre el objeto o tocándolo.
- El jugador puede recoger tarjetas de entrada caminando sobre el objeto o tocándolo.
- El jugador puede recoger chips caminando sobre el objeto o tocándolo.
- Se puede abrir puertas si tiene una tarjeta de entrada.
- Se puede abrir la puerta final si tiene todos los chips.

### Dinámica
- El jugador necesita evitar o matar a los robots para que no se muera. Necesita acumular munición para seguir disparando.
- Se necesita coleccionar tarjetas de entradas, para superar a la parte actual del mapa y seguir a una otra parte.
- El jugador se va juntando todos los chips del nivel. Así podrá abrir la ultima puerta y acabar con el juego.

### Estética
- El mundo debería verse como una fabrica real, para que el jugador se siente realmente adentro de una fabrica de robots.
- El jugador necesita tener miedo de no saber de donde vienen los robots, no debería ser obvio donde está el spawner. Al descubrirlo se sentirá aliviado.
- Dará susto descubrir un robot fuerte detrás de una esquina, la apariencia de esos robots darán más miedo que los robots normales.
- En alguna parte el jugador puede abrir la puerta equivocada si va avanzando demasiado rápido, tendrá que volver lo que le da frustración pero también curiosidad por no haber descubierto algo antes.
- En alguna parte también hay que mirar bien que no se ha perdido un chip que está un poco escondido.  Aquí también tendrá que regresar, para buscarlo. Si ha acabado con todos los spawners se sentirá tranquilo, sin mucho apuro, si no será más miedoso y difícil.
- El acercarse de los robots al jugador tiene que darle miedo, cuando está perdiendo vidas también habrá un efecto de la vista que se da cuenta de que se va a perder su vida.



## Contenido
Todas las siguientes partes se encuentra en el wiki:  https://github.com/DEV21-G07/practica2/wiki/Las-pruebas
### Los enemigos
### Los objetos especiales 
### Los niveles
