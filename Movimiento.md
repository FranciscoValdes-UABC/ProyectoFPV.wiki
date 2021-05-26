# Jugador

Para el movimiento del personaje se siguieron los siguientes pasos:

* Declaración de variables.

  * ![image](https://user-images.githubusercontent.com/81935360/119744601-34a03b80-be41-11eb-90d0-6953ef47d2af.png)

* En la función Awake(), que ocurre incluso antes que la función Start(), se asignan las referencias al animator, GameManager, se le da valor a pos y ocurre una iteración de la función GeneralPolarMovement(), esto logra posicionar a los personajes de forma correcta en un primer momento.

  * ![image](https://user-images.githubusercontent.com/81935360/119744613-3964ef80-be41-11eb-9ff6-2d5c62d1f3fc.png)

* En la función Update() se manda a llamar a la función GeneralPolarMovement, ademas, se verifica si el jugador esta presionando a las teclas correspondientes a movimiento, esto se usa para controlar las animaciones y la rotación del jugador, si se quiere mover a la izquierda se rota el jugador 180 grados, de no ser así se invierte esta rotación. 

  * ![image](https://user-images.githubusercontent.com/81935360/119744628-408bfd80-be41-11eb-85dd-87d259d0fa5b.png)

* En la función GeneralPolarMovement() se obtiene la dirección que debería tomarse como "arriba" según la posición del jugador a lo largo del planeta, esta dirección se le asigna a transform.up para que se vea dicha rotación. Tambien se hacen los cálculos del movimiento en coordenadas polares, para esto se utiliza la variable pos, esta representa el vector de posición en coordenadas polares, por eso solo se cambia su valor de "y" para representar el movimiento a lo largo del planeta, el valor de "x" es estático y solo se le asigna el valor de la altura (relativa al planeta) del personaje, posteriormente se calculan las coordenadas cartesianas basándose en estos valores y se asignan al personaje.   

  * ![image](https://user-images.githubusercontent.com/81935360/119744701-64e7da00-be41-11eb-8e07-f6e3481dd8ae.png)

* En la función OnCollision(Gameobject coll), que ocurre cuando se detecta una colisión con el jugador, se verifica que personaje es el que recibió la colisión y con que, basándose en esto podemos declarar un ganador y "Destruir" al jugador actual.

  * ![image](https://user-images.githubusercontent.com/81935360/119744646-4a156580-be41-11eb-8781-3ac1cce0c740.png)

# Proyectiles

#### Invocación de proyectil

Para lograr una creación nueva de un proyectil se utilizaron los siguientes puntos:

* Declaración de variables a utilizar

  * ![image](https://user-images.githubusercontent.com/81935334/118872556-86731f80-b89d-11eb-812e-da963a81ec53.png)

* Función Start

  * ![image](https://user-images.githubusercontent.com/81935334/118874594-f08cc400-b89f-11eb-91c9-f79ce73c0e99.png)

Esta se manda a llamar en cuanto un objeto con el script es generado.
Se busca un objeto GameManager y se asigna a una variable para tener su referencia. De igual manera con el animador y el collider manager.
Y se inicializa la flechaDireccion en su posición.

* Función Update

  * ![image](https://user-images.githubusercontent.com/81935334/118875799-588fda00-b8a1-11eb-8b43-c32178ff3465.png)

Los primeros dos if que se encuentran dentro de la función, se utilizan para que el jugador solo pueda disparar una vez. Dentro del primer if se encuentran las opciones para generar el disparo, como primera acción se realiza la animación de disparo, se instancia el objeto de proyectil y se le agrega su colisionador.
Posteriormente se le asignan los valores iniciales y los que se imprimirán en las etiquetas de la escena.

Las condiciones siguientes de telcas modifican la velocidad, dada una variable si es que se desea incrementar más rápido la velocidad. Como se observa en la imagen, en las dos condicionales se cambia la velocidad inicial y el tamaño de la flechaDireccion, para mostrar gráficamente el cambio de velocidad.

Para asignar el ángulo en el cual se disparará el proyectil se utiliza el eje "vertical" ya que se utilizarán las teclas w y s, ya que Unity las delimita como predeterminadas para este eje. De igual manera que el cambio de velocidad se tiene una variable que permite cambiar la velocidad de cambio dentro del ángulo, y se cambia la rotación de la flecha, sin embargo se modifica el centro con la opción RotateAround.

* Comienzo de movimiento

  * ![image](https://user-images.githubusercontent.com/81935334/119416783-43ec8100-bca9-11eb-9101-eb6fb548ac87.png)

Para comenzar el movimiento de proyectil, se asigna un gameManager (se encarga de el sistema de turnos), un vector P de posición, uno de velocidad y un peso predeterminado en 1.
Posteriormente se buscan todos los camposGravitatorios que se encuentran en la escena.
Y se imprimen los valores de dichos vectores.

* Funcion Update

  * ![image](https://user-images.githubusercontent.com/81935334/119418457-e22e1600-bcac-11eb-927b-1f5433c1de48.png)

El fragmento de código que se muestra en la imagen, verifica si el tiempo transcurrido desde el disparo es mayor al tiempo máximo de turno. Si esta condición es verdadera, se cambia de turno, realiza la animación de explosión y lo destruye.

* Verificación planetaria

  * ![image](https://user-images.githubusercontent.com/81935334/119420496-7b5f2b80-bcb1-11eb-84c5-7c9d2678717e.png)

Dentro de los condicionales anteriores se verifica si es que se encuentra dentro de un planeta o no, tomando como variable bandera, "dentro" que inicialmente es 0, se realiza un recorrido por cada campo encontrado anteriormente, y se realiza una operación de distancia para verificar si se encuentra dentro de este mismo. 
Si es así se cambia el valor de dentro, se asigna la variable g a la gravedad de dicho campo y se crea un vector A (aceleración) unitario con dirección al centro del campo. Si la condición resulta ser falsa significa que se encuentra dentro de un campo, y se realiza una operación de distancia para verificar si en algún momento sale de este, si llega a salir se asigna g a 0 ya que en el espacio no hay gravedad y el vector A se reinicia.

A continuación se mostrarán los diferentes comportamientos dependiendo si se encuentra dentro de un planeta o fuera.

## Movimiento Espacial

  * ![image](https://user-images.githubusercontent.com/81935334/119426079-71dbc080-bcbd-11eb-9f92-d748d2b9818d.png)

En la imagen anterior se muestra una condición, la cual verifica con el valor bandera obtenido anteriormente, si es que se encuentra dentro de un planeta. Si el resultado es falso, las siguientes líneas muestran que debido a que se encuentra en el espacio el movimiento es lineal, y sin una aceleración, por lo tanto solo se utiliza la velocidad asignada actualizando su posición multiplicando por el tiempo entre frame y frame.

## Movimiento Gravitacional

  * ![image](https://user-images.githubusercontent.com/81935334/119426332-dd259280-bcbd-11eb-94f0-f960ee2ed56a.png)

En la primera línea lo primero a realizar es el calculo de un vector apuntando desde la posición del proyectil hacia el centro del planeta.
Posteriormente se utiliza la formula F = Gm1m2/r2 para calcular la fuerza de gravedad dentro del planeta, tomando como masa, la escala del objeto, y radio la magnitud del vector A.
Para calcular la velocidad se toma el resultado anterior multiplicado por el vector unitario de A, para que la fuerza de gravedad apunte hacia el centro del planeta y el peso dado, todo multiplicado por el tiempo transcurrido entre frame y frame.
Las últimas dos líneas se utilizan debido a que la posición se encuentra en terminos de x, y y z por lo tanto se trasforma la velocidad a un vector con x, y y z. Y se asigna a la posición multiplicado por el tiempo.
