## Animación:

Para implementar las animaciones primero se agregaron "Animation controllers" a todos los objetos que debían estar animados, se definió un set de animaciones especifico a cada uno de los objetos y en base de estos se modificaron los controladores. Se terminaron definiendo los siguientes:

 * Jugador: Este controlador, como lo dice su nombre, define las animaciones del jugador, contiene 3 estados:
   * IDLE: Esta es una animación por defecto, debe ocurrir siempre que no exista ningún input por parte del jugador.
   * Moviéndose: Esta animación deberá incluir siempre que el jugador este caminando.
   * Disparo: Esta deberá ocurrir solo en el momento en que el jugador dispare.
   
   Para pasar entre animaciones el controlador deben de haber variables dentro del mismo, las variables definidas son las siguientes:
   * Moving: Es una variable de tipo booleana. Cuando esta tiene valor verdadero positivos el estado de animación "Moviendose" se activara, de otra forma el estado sera "IDLE".
   * Shoot: Es una variable de tipo Trigger. Esta variable funciona de la misma forma que una variable booleana pero solo se activa lo suficiente para suscitar un cambio de estados. En su activación la animación tomara el estado Disparo. 
 
 * Flecha: Este controlador define la animación de la flecha que indica la dirección y fuerza del disparo, por lo tanto solo contiene un estado:
   * IDLE: Es la animación por defecto.

 * Explosión: Este controlador define las animaciones de las explosiones, este contiene dos estados: 
   * Explotar: Esta es la animación por defecto de una explosión.
   * Placeholder: Este estado no contiene ninguna animación.
   Ademas, la transición del estado "Explotar" al estado "Placeholder" tiene un comportamiento especifico, este elimina el objeto al terminar la transición, es por esto que el estado "Placeholder" no contiene ninguna animación.


## Recursos:

Para obtener las imágenes que se utilizaron dentro del juego se recurrieron a itch.io esta es una página web que ofrece recursos como imágenes, animaciones o sonidos de forma gratuita, los recursos tomados se describen detalladamente en la pagina de créditos.

 