## Animación:

Para implementar las animaciones primero se agregaron "Animation controllers" a todos los objetos que debían estar animados, se definió un set de animaciones especifico a cada uno de los objetos y en base de estos se modificaron los controladores. Se terminaron definiendo los siguientes:

 * Jugador: Este controlador, como lo dice su nombre, define las animaciones del jugador, contiene 3 estados:
   * IDLE: Esta es una animación por defecto, debe ocurrir siempre que no exista ningún input por parte del jugador.
   * Moviéndose: Esta animación deberá incluir siempre que el jugador este caminando.
   * Disparo: Esta deberá ocurrir solo en el momento en que el jugador dispare.
   
   Para pasar entre animaciones el controlador deben de haber variables dentro del mismo, las variables definidas son las siguientes:
   * Moving: Es una variable de tipo booleana.
   * Shoot: Es una variable de tipo Trigger.
 
 * Flecha:

 * Explosión:
 


## Recursos:

Para obtener las imágenes que se utilizaron dentro del juego se recurrieron a itch.io esta es una página web que ofrece recursos como imágenes, animaciones o sonidos de forma gratuita, los recursos tomados se describen detalladamente en la pagina de créditos.

 