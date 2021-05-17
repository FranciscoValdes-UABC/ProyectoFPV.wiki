## Estructura general:

Para el funcionamiento general de este sistema son necesarios los siguientes scripts:

* BoxColliderSim - Este script se colocara dentro de los objetos que requieran un collider de forma cuadrada, contiene un arreglo con un par de valores flotantes,  el primero representa la altura y el segundo la anchura, ademas contiene una función que dibujara un rectángulo verde según estos valores.

![image](https://user-images.githubusercontent.com/81935360/118422589-5dbe1080-b678-11eb-89f5-0a3ba38f9f12.png)

* CircleColliderSim - Este script se colocara dentro de los objetos que requieran un collider de forma circular, contiene solo un valor flotante, este representa el radio del circulo, ademas contiene una función que dibujara un circulo verde según este valor. 

![image](https://user-images.githubusercontent.com/81935360/118422567-50088b00-b678-11eb-85f2-8cb4d9b1c8cc.png)

* ColliderController - Este sera el encargado de verificar si existen colisiones entre los objetos, contiene dos pares de listas, el primer par consiste en una lista que contiene todos los BoxColliderSim en escena y otra con todos los CircleColliderSim. El otro par de listas contienen valores de strings que representan los "tags" que deberán ser ignorados en las colisiones, esto se explicara más adelante.

![image](https://user-images.githubusercontent.com/81935360/118422092-6235f980-b677-11eb-9bf8-0ebdab66593d.png)
![image](https://user-images.githubusercontent.com/81935360/118422099-67934400-b677-11eb-9aec-084ec4743868.png)

## Detección de colisiones:

Lo siguiente se realiza dentro del script ColliderController:
 
* Para la detección de colisiones entre círculos y cuadrados:

1. Se itera las listas de CircleColliderSim y BoxColliderSim, esto nos da todos los pares de círculos y rectángulos existentes en escena.

2. Se obtiene la posición de CircleColliderSim en relación con BoxColliderSim, esto generaliza el problema y evita conflictos en el momento en el que el cuadrado rota (lo cual ocurre constantemente debido a la naturaleza del juego).

3. Se encuentra el punto mas cercano al circulo en el perímetro del cuadrado.

4. Calculamos la distancia entre este punto y el centro del circulo, si la distancia es menor o igual al radio del circulo entonces tenemos una colisión.

Imagen del código:

![image](https://user-images.githubusercontent.com/81935360/118422290-c789ea80-b677-11eb-8c02-753b7ae7d8a3.png)

* Para la detección entre círculos:

1. Obtenemos la distancia entre los centros de los círculos.

2. Si la distancia es mayor o igual que la suma de los radios de los círculos entonces tenemos una colisión. 

Imagen del código:

![image](https://user-images.githubusercontent.com/81935360/118422342-dec8d800-b677-11eb-98b6-bcd7d4c97486.png)

## Uso de la colisión:

En el momento en el que ocurre una colisión se busca en todos los scripts, de cada objeto involucrado en ella, una función llamada OnCollision (que recibe como argumento el objeto con el que se colisiono) y se ejecuta.

![image](https://user-images.githubusercontent.com/81935360/118423260-7a0e7d00-b679-11eb-862c-72bfc1059fba.png)

Ejemplo del uso de la función: 

![image](https://user-images.githubusercontent.com/81935360/118423297-8e527a00-b679-11eb-8b5f-778709430900.png)

## Excepciones en colisiones:

Existen casos en los cuales no queremos que una colisión se registre, por ejemplo como los proyectiles aparecen dentro del jugador al momento de disparar, si no evitamos que esta colisión ocurra los proyectiles harán daño al mismo jugador que lo lanzo, para evitar que esto suceda se hizo lo siguiente:

1. Dentro de las los fors que iteran entre los scripts de colliders creamos un booleano que inicie en falso.

2. Se agrega otro set de fors que iteren sobre las dos listas de strings que representan los tags, dentro de este for se accede a los objetos actuales que contienen a los scripts de colliders en el par de fors exterior, se verifica que sus tags no concuerden con las de las listas de objetos a ignorar (el tag en el indice n de la lista uno no puede colisionar con el tag en el indice n de la lista 2).

4. Si concuerdan los tags entonces el booleano generado anteriormente pasa a verdadero y se utiliza para saltarnos la iteración en el set de fors externo. 

Imagen del código:

![image](https://user-images.githubusercontent.com/81935360/118422158-872a6c80-b677-11eb-9904-47e327dee530.png)   


## Referencias: 
https://yal.cc/rectangle-circle-intersection-test/
