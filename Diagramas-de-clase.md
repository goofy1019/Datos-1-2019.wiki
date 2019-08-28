# Diagramas de clase

***
### 07-08-2019

- Diseñar posteriormente para poder hallar la solución a problemas.
- UML: unified modeling language
  - Se utiliza durante todo el ciclo de vida de desarrollo de software (SDLC)
  - Notación formal utilizada en el desarrollo de software.

***
### 09-08-2019

La clase comenzó con una actividad de Kahoot que consistía de cuatro preguntas relacionadas a P.O.O. y aunque acerté todas las preguntas, quedé de tercer lugar ya que no fui lo suficientemente rápido.

- UML (continuación) las principales razones por las que se debe de modelar software son:
  - Comunicar: comunicar estructura y comportamiento deseado con el equipo de desarrollo.
  - Visualizar y controlar: se puede visualizar y controlar la arquitectura que se utiliza para desarrollar la solución.
  - Entender: se quiere entender el sistema que se construye y se entiende el problema al que se le está buscando solución si no se entiende el problema no se puede usar la mejor solución al problema.
  - Gestionar riesgos: se identifican riesgos, se analizan, se hacen planes para enfrentarlos y mitigarlo.

Un modelo es una representación de algo, en otras palabras, es una abstracción.

Un diagrama de clases es una implementación de UML. Al diagrama de clases se le conoce también como vista estática ya que no se ven las clases en tiempo de ejecución real. Esto permite ver las estructuras de los objetos. Modelo de domino se hace cuando se debe de describir el problema, solo se describen títulos y atributos, SOLO se agregan objetos que se usen. En un diagrama de clases se quieren ver TODOS los objetos y sus respectos métodos y atributos.

¿Cómo se representan las clases?: primero nombre de la clase, luego atributos de la clase y por último los métodos.

Una vez identificadas las hay que explicar como se relacionan las clases y hay cinco tipos se relaciones:

1.
1. Asociación:
2. Dependencia: …………….\&gt;
3.
3.Generalización (herencia):
4.
4.Realización:
5. Uso: ……\&lt;\&lt;…\&gt;\&gt;……….\&gt;

\*Siempre tener definido la multiplicidad

Asociación:

Composición vs agregación en UML (ambos son tipos de relaciones de asociación):

En ambas hay un contenedor y un contenido.

- Agregación: Si el contenedor deja de existir los contenidos siguen existiendo, relación débil.
- Composición: Si el contenedor deja de existir, los contenidos desaparecen, relación fuerte.

Generalización:

![Ejemplo](https://imgur.com/a/6mYuPts)



Hay varias herramientas para generar diagramas de clases para hacerlos tanto en forward engineering o reverse engineering:

Microsoft VISIO

Lucid Chart

IBM Rational Software Architect