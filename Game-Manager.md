# Cambio de turno:

* Primero se definen las siguientes variables:

* Función Start():
  * Se manda a llamar la función ChangeTurn con un 0 para que el juego inicie con el primer jugador al mando. 

* Función ChangeTurn(int jA):
  * Se inicia la corrutina change background.
  * Se activan las funcionalidades de moverse y disparar al jugador jA.
  * Se desactivan las funcionalidades de moverse y disparar al otro jugador.

* Corrutina changeBackground(int a)
  * Este contiene dos fors, uno va de 0 a 1 lentamente y el otro va de 1 a 0 lentamente, asignamos este valor del for a el alpha de las imágenes de fondo, el for que va de 0 a 1 cambia el valor del fondo correspondiente del nuevo jugador y el que va de 1 a 0 cambia el valor del otro fondo.
  * Esta es una corrutina para que el cambio pueda ser gradual, es por esto que se agrega la linea yield return null, cada frame dentro del juego va a llegar hasta esta linea y pasara al siguiente. Si se hubiera definido como función y no corrutina el cambio seria instantáneo. 

* Función DisableMovement():
  * 

# Ganar:

* Se definen las siguientes variables:
   * Se utiliza hace la referencia al menu principal para poder obtener las funciones de menus. 

 * Función Win(int a):
   * Se cambia el texto de ganar para que corresponda con el jugador ganador, ademas se muestra el menu principal.


