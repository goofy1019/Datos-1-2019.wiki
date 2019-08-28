# Patrones de diseño

***
### 16-08-2019

Al principio de la clase se realizó el primer quiz del curso.

A través de patrones de logran resolver los problemas.

Patrón: Regularidad discernible en el mundo de algo que haya hecho una persona y la capacidad de identificarlo.

Expertos en diseño buscan ajustar diseños o soluciones que han hecho anteriormente.

Patrón diseño (POO)

- Solución general reutilizable a un problema común en un contexto específico.
- Como se resuelve el problema, pero a mi contexto.
- Manera en la que se deberían de comunicar clases y objetos para resolver un problema.

El primer catálogo de Patrones de Diseño 1994 por Erich Gamma, Richard Helm, Ralph Johnson y John Vlissides. Decidieron documentar varias de las mejores practicas de programación e incluso ofrecen nuevos patrones.

Los patrones de diseño pueden ser clasificados en categorías:

- Alcance: modificar creación de objetos en las clases.
  - Clases
  - Objetos
- Propósito:
  - Creacionales: Proceso de crear objetos. Permite abstraer el proceso de instanciación. En otras palabras, hacer un sistema en donde el proceso mediante el cual se crean los objetos sea independiente del resto de procesos del sistema. Dos objetivos:
    - Encapsular del conocimiento de cómo el sistema usa las clases concretas.
    - Encapsular los detalles de como se crean las instancias.
  - Estructurales: composición entre clases y objetos para proveer un resultado. Como se logra mediante composición que dos objetos o más o clases logren los resultados.
  - Comportamiento: comunicación entre objetos.

Al final de la clase se realizó una actividad de categorizar ciertos patrones en base a su alcance y propósito. Aunque el equipo quedó en un empate por el primer lugar, por variar, no ganamos la rifa de los chocolates D: . Además se asignaron temas a presentar la próxima clase, mi clase siendo el patrón de diseño "Facade".

***
### 21-08-2019

Realizamos las exposiciones relacionadas a patrones de diseño.

Singleton (creacional): modificadores de acceso para que solo pueda ser accesada una vez. Su propósito es ahorrar memoria y recursos haciendo que la instancia sea única en el código. Asegura que una clase solo tenga una instancia y provee una estancia global, máximo una instancia. Solo se puede acceder al sistema mediante esa instancia. Hay un método que regula la creación de nuevas instancias. Aplica cuando ocupamos que haya solo un punto de acceso. Buscar cómo se aplica.

Abstract Factory (creacional): simplificarle al cliente. Se hacen familias de clases en donde hay dependencias e independencias entre estas clases. Crean familias de objetos dependientes o relacionados mediante la especificación de clases concretas. Se aplica cuando un sistema va a configurarse con varias familias de productos.

Facade (estructural): interfaz de alto nivel para hacer más fácil el uso de algo complejo. Sirve para dar interfaz simple para un sistema complejo.

Adapter (estructural): hace que una clase se adapte para que dos clases sean compatibles. Convertir interfaz de una clase en una interfaz que necesita de otra clase. Permite que eventualmente clases que no puedan trabajar en conjunto puedan hacerlo. Son dos clases, y en medio de ellas se hace un adapter que permite establecer la comunicación entre los dos.

Observer (comportamiento): observa si hay cambios en los objetos y genera una dependencia entre los objetos. Usando principalmente cuando un objeto requiere del cambio de algún otro. Define dependencia o dependencias entre objetos de manera que, si el objeto observado cambia, los observadores deban ser notificados de ese cambio. Se aplica cuando hay objetos que dependan de otro objeto. Desacopla el sujeto del observer.

### Patrones de arquitectura:

Antes de diseñar, se hace arquitectura, las tecnologías que vamos a utilizar para darle solución a un problema. En la etapa de diseño no se pueden establecer patrones de diseño. Uno de los más comunes es el &quot;mvc&quot; que divide en modelo, vista y controlador.

Controller: recibe solicitudes de las vistas, las gestiona y decide que hacer con esas solicitudes.

Modelo: almacenamiento de datos a.k.a base de datos.

View: gestiona las solicitudes del usuario.