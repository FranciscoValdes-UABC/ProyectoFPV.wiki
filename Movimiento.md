# Jugador

a

# Proyectiles

#### Invocación de proyectil

Para lograr una creación nueva de un proyectil se utilizaron los siguientes puntos:

* Declaración de variables a utilizar

![image](https://user-images.githubusercontent.com/81935334/118872556-86731f80-b89d-11eb-812e-da963a81ec53.png)

* Función Start

![image](https://user-images.githubusercontent.com/81935334/118874594-f08cc400-b89f-11eb-91c9-f79ce73c0e99.png)

Esta se manda a llamar en cuanto un objeto con el script es generado.
Se busca un objeto GameManager y se asigna a una variable para tener su referencia. De igual manera con el animador y el collider manager.
Y se inicializa la flechaDireccion en su posición.

* Función Update

![image](https://user-images.githubusercontent.com/81935334/118875799-588fda00-b8a1-11eb-8b43-c32178ff3465.png)

Los primeros dos if que se encuentran dentro de la función, se utilizan para que el jugador solo pueda disparar una vez. Dentro del primer if se encuentran las opciones para generar el disparo, como primera acción se realiza la animación de disparo, se instancia el objeto de proyectil y se le agrega su colisionador.
Posteriormente se le asignan los valores iniciales y los que se imprimirán en las etiquetas de la escena.

Las condiciones siguientes de telcas modifican la velocidad, dada una variable si es que se desea incrementar más rápido la velocidad. Como se observa en la imagen, en las dos condicionales se cambia la velocidad inicial y el tamaño de la flechaDireccion, para mostrar gráficamente el cambio de velocidad.

Para asignar el ángulo en el cual se disparará el proyectil se utiliza el eje "vertical" ya que se utilizarán las teclas w y s, ya que Unity las delimita como predeterminadas para este eje. De igual manera que el cambio de velocidad se tiene una variable que permite cambiar la velocidad de cambio dentro del ángulo, y se cambia la rotación de la flecha, sin embargo se modifica el centro con la opción RotateAround.

* Comienzo de movimiento

![image](https://user-images.githubusercontent.com/81935334/119416572-ca549300-bca8-11eb-8800-3cd2d282cb5b.png)

Para comenzar el movimiento de proyectil, se asigna un gameManager, un vector P de posición y uno de velocidad

## Movimiento Espacial



## Movimiento Gravitacional