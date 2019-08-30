# Estructuras de datos lineales (continuación)

***
### 28-08-2019

**Arreglos:**

Se puede acceder a una posición directamente ya que tiene índices. Limitaciones:

- Para cambiar tamaño, se tiene que crear un nuevo arreglo con los datos del arreglo viejo.
- Los datos se tienen que poner de manera secuencial en la memoria.

**Matrices:**

Es un arreglo bidimensional (un arreglo de arreglos)

int [][] nums = new int [5][4]; (5 filas, 4 columnas).

**Listas enlazadas:**

Estructura de datos lineal donde cada elemento (nodo) es un objeto separado y no necesariamente está adyacente en memoria.

Estructura de datos dinámica:

- La cantidad de nodos no es fija.
- La lista puede crecer libremente.
- Cualquier aplicación que maneje con un número desconocido de objetos necesitará utilizar listas enlazadas.

El nodo de una lista contiene el data y otro campo que contiene la referencia a otro nodo. El ultimo nodo referencia a &quot;null&quot;. Hay más de una manera de implementar una lista enlazada.

En las siguientes imágenes se puede observar el código utilizado para crear nodos de la lista y modificarla: 

![Nodo:](https://i.imgur.com/yXG5mRL.png)

![Lista enlazada](https://i.imgur.com/WctZZgE.png)
