# Colliders:

Para trabajar con colliders se han realizado los siguientes pasos:

1. Se crearon 2 scripts:
* BoxColliderSim - Este script contiene solo un arreglo de valores flotantes con solo 2 espacios,  uno para la el primero para la altura y el segundo para la anchura, ademas contiene una función que dibujara un rectángulo verde según estos valores.
* CircleColliderSim - Este script contiene solo un valor flotante, este representa el radio del circulo, ademas contiene una función que dibujara un circulo verde segun este valor.

2. Se creo un script llamado ColliderController: 
* Este sera el encargado de verificar si existen colisiones entre los objetos, este contiene una lista de todos los objetos en escena, de esta lista se obtendrán otras dos listas, una para los BoxColliderSim y otra para los CircleColliderSim, con esto se puede empezar a verificar colisiones entre ellos.

* Se itera sobre ambas listas para encontrar todos los pares de círculos y rectángulos que se encuentren en escena, sobre estos se verificaron intersecciones utilizando los métodos definidos en este blog:
https://yal.cc/rectangle-circle-intersection-test/
Sin embargo el blog habla de rectángulos que estén alineados con el los ejes globales, mientras que nuestros rectángulos podrían rotar, para solucionar este problema se tomaron las posiciones de forma relativa al rectángulo mismo, esto anula cualquier rotación que pueda tener dentro de las formulas, haciendo que estas vuelvan a ser validas.