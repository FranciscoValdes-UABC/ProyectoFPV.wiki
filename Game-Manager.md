# Cambio de turno:

* Primero se definen las siguientes variables:
  * ![image](https://user-images.githubusercontent.com/81935360/119752725-5ce46600-be52-11eb-8178-05834787cd11.png)
* Función Start():
  * Se manda a llamar la función ChangeTurn con un 0 para que el juego inicie con el primer jugador al mando. 
  * ![image](https://user-images.githubusercontent.com/81935360/119752707-55bd5800-be52-11eb-8eb7-71858bd4ecf9.png)
* Función ChangeTurn(int jA):
  * Se inicia la corrutina change background.
  * Se activan las funcionalidades de moverse y disparar al jugador jA.
  * Se desactivan las funcionalidades de moverse y disparar al otro jugador.
  * ![image](https://user-images.githubusercontent.com/81935360/119752672-46d6a580-be52-11eb-83a2-f4ff8574904d.png)
* Corrutina changeBackground(int a)
  * Este contiene dos fors, uno va de 0 a 1 lentamente y el otro va de 1 a 0 lentamente, asignamos este valor del for a el alpha de las imágenes de fondo, el for que va de 0 a 1 cambia el valor del fondo correspondiente del nuevo jugador y el que va de 1 a 0 cambia el valor del otro fondo.
  * Esta es una corrutina para que el cambio pueda ser gradual, es por esto que se agrega la linea yield return null, cada frame dentro del juego va a llegar hasta esta linea y pasara al siguiente. Si se hubiera definido como función y no corrutina el cambio seria instantáneo. 
  * ![image](https://user-images.githubusercontent.com/81935360/119752632-36262f80-be52-11eb-865c-6b1ed796c451.png)
* Función DisableMovement():
  * Se desactivan las funcionalidades de moverse y disparar a ambos jugadores.
  * ![image](https://user-images.githubusercontent.com/81935360/119752692-4fc77700-be52-11eb-8c13-15d4539446c3.png)

# Ganar:
* Se definen las siguientes variables:
   * Se utiliza hace la referencia al menu principal para poder obtener las funciones de menus. 
   * ![image](https://user-images.githubusercontent.com/81935360/119752744-6372dd80-be52-11eb-9e0e-61b12e713feb.png)
 * Función Win(int a):
   * Se cambia el texto de ganar para que corresponda con el jugador ganador, ademas se muestra el menu principal.
   * ![image](https://user-images.githubusercontent.com/81935360/119752651-3faf9780-be52-11eb-90e6-88be401b1a4b.png)

