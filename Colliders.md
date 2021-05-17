## Estructura general:

Para el funcionamiento general de este sistema son necesarios los siguientes scripts:

* BoxColliderSim - Este script se colocara dentro de los objetos que requieran un collider de forma cuadrada, contiene un arreglo con un par de valores flotantes,  el primero representa la altura y el segundo la anchura, ademas contiene una función que dibujara un rectángulo verde según estos valores.
* CircleColliderSim - Este script se colocara dentro de los objetos que requieran un collider de forma circular, contiene solo un valor flotante, este representa el radio del circulo, ademas contiene una función que dibujara un circulo verde segun este valor. 
* ColliderController - Este sera el encargado de verificar si existen colisiones entre los objetos, contiene dos pares de listas, el primer par consiste en una lista que contiene todos los BoxColliderSim en escena y otra con todos los CircleColliderSim. El otro par de listas contienen valores de strings que representan los "tags" que deberán ser ignorados en las colisiones, esto se explicara más adelante.


## Detección de colisiones:

Lo siguiente se realiza dentro del script ColliderController.
 
* Se itera sobre ambas listas para encontrar todos los pares de círculos y rectángulos que se encuentren en escena, sobre estos se verificaron intersecciones utilizando los métodos definidos en este blog:
https://yal.cc/rectangle-circle-intersection-test/
Sin embargo el blog habla de rectángulos que estén alineados con el los ejes globales, mientras que nuestros rectángulos podrían rotar, para solucionar este problema se tomaron las posiciones de forma relativa al rectángulo mismo, esto anula cualquier rotación que pueda tener dentro de las formulas, haciendo que estas vuelvan a ser validas.