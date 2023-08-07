### ¿Qué es R.S.P.T?

R.S.P.T es un videojuego en el cual el jugador tendrá que aguantar la mayor cantidad de tiempo posible en una partida completando los distintos micro juegos dentro de esta. El jugador contara con cuatro vidas si el jugador no logra completar el micro juego en el momento se le restara una de sus cuatro vidas, si el jugador pierde todas el juego termina.

### ¿Cómo se juega?

R.S.P.T usa un control creado en Arduino para jugarse (también se puede usar un teclado pero es mas limitado). El control tendrá botones, perillas, un Joystick, un switch y un giroscopio. Cada una de las funciones del control se usara individualmente en un micro juego especifico.

### ¿Cuáles son los micro juegos que contiene el juego?

**Super OTAG Run**

El jugador corre de forma automatica y su meta es llegar hasta un punto determinado una vez llega existe la posibilidad de que si la partida este avanzada el jugador tenga que hacer bactracking y llegar hasta el principio para terminar el minijuego, no habra aviso cuando esto ocurra.

**Does this speaker work?**

Regular 3 perillas en una posicion en pantalla al azar a un nivel determinado al azar en la pantalla antes de que se acabe e tiempo. A veces las perillas cambiaran de posicion pero se podran diferenciar por sus numeros correspondientes.

**3 seconds at OTAG**

Se utilizara un switch para apagar una luz antes de que otag entre al cuarto, Otag puede entrar desde diferentes lugares de la habiacion: ventana, puerta, un cuadro.

**This is why I will never have a job**

Balancear comida en un plato y aguantar hasta que el tiempo termine.

**Cloudy with a chance of asteroids**

En este minijuego el jugador tendrá que controlar al personaje principal usando el joystick para evitar los meteoritos que caen del cielo. Estos proyectan una sombra que indican donde caerán y el jugador tendrá que ir a las zonas donde no hay sombra. Mientras mas se avance habra mas meteoritos y menos tiempo para reaccionar a ellos.

### ¿Como se que funcion del control tengo que usar?

La pantalla de transicion entre cada micro juego tendra una imagen del control el cual especificara que funcion va a ser usada asi el jugador se podra hacer una idea de cual es el micro juego que tendra que superar.

### Magic moments

Cada microjuego tendra algo que lo hara resaltar y gustara al jugador, algunos ejemplos son: "Super OTAG Run" tendra un sound effect cuando el jugador salte y otro cuando se deslice pero solo se reproducira si el jugador supera ese obstaculo, tambien "Does this speaker work?" resaltara con un aura dorada a cada una de las perillas que se hayan calibrado perfectamente y "This is why I will never have job" te dara puntos extras por no tirar una sola cosa del plato.

### Pilares de diseño

R.S.P.T es un juego al estilo de los micro juegos de Wario Ware que busca ser dificil y recompensara si uno demuestra su experiencia en el juego, esto por el sistema de puntaje el cual aumentara cuando uno llegue mas lejos.  
