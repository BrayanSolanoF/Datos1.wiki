**Introducción a la programación orientada a objetos**

`Que es un objeto?`
Es algo compuesto, con características propias y se define en base a la clase.
Cualquier cosa que usted ve en el mundo, usted puede ver cosas u objetos.
Pueden ser plantas, Animales, vehículos o casas.

`Atributos:`
El carro es:
-Negro por lo tanto el color es un atributo
-Tiene puertas que se abren de cierta forma, eso también es un atributo

`Métodos:`
El vehículo puede:
-Acelerar
-Frenar

`Conceptos importantes en programación orientada a objetos:`
* Abstracción: Se puede ver como una vista de alto nivel, sin embargo no es una representación fiel de la realidad.
* Encapsulacion: Puede ser privada o publica y se define como una manera en que los objetos ocultan la forma en que se implementaron sus detalles para otros objetos.
* Clases: Es un molde para desarrollar por ejemplo el molde un cupcake, además los atributos y métodos de los objetos están basados en la clase.
* Herencia: El hijo solo puede tener un padre, sin embargo el padre puede tener diferentes hijos. Ademas es una buena forma de reciclar código.
* Polimorfismo: Es cuando un objeto se puede comportar de manera diferente a otro objeto. Además permite el trato de diferentes objetos de la misma manera.
* Sobrescritura: Es cuando una subclase puede modificar los métodos herenciados de su padre.
* Modularizacion: La modularizacion permite a un grupo lógicamente relacionado tener abstracciones.




**Paradigmas de Programación**
Un paradigma es un estilo fundamental de programación y se clasifica en cuatro tipos de paradigmas:

`Paradigma Funcional`

Modelado mediante matemáticas y funciones teóricas 
* Ejemplos: Scheme, lisp, F#

`Paradigma Imperativo` 

Modelado mediante pasos como comandos y estructuras.
* Ejemplos: C, C++, PHP


`Paradigma Logico` 

Es modelado mediante axiomas, reglas de inferencia y consultas.
* Ejemplo: Prolog

`Paradigma Orientado a Objetos`

Es modelado como objetos
* Ejemplos: Java, C++, C#, Python




**JAVA**

`Algunos conceptos de Java`
 
* JVM (Maquina virtual de Java) se ejecuta en hardware de alto nivel.
* Esto es lo que permite la portabilidad de Java como programa.
* JVM es una capa intermedia


`API de Java`
* Esta compuesto de un conjunto de paquetes que contienen funcionalidades útiles.
JRE
JDK
IDE

`Que cosas se pueden programar en Java?`

Aplicaciones de alta calidad, web y de red.
Es muy facil encontrar bibliotecas

`Principales ambientes de Desarrollo para Java:`

* SDK
* Netbeans
* Eclipse
* IntelliJ

**Operadores en JAVA**

`Operadores Aritméticos`

Los operadores aritméticos en Java son los operadores que nos permiten realizar operaciones matemáticas: suma, resta, multiplicación, división y resto.

+	Operador de Suma. Concatena cadenas para la suma de String
-	Operador de Resta
*	Operador de Multiplicación
/	Operador de División
%	Operador de Resto

`Operadores de asignacion`

El operador Java más sencillo es el operador de asignación. Mediante este operador se asigna un valor a una variable. El operador de asignación es el símbolo igual.

La estructura del operador de asignación es:
variable = valor;

Así podemos asignar valores a variables de tipo entero, cadena, etc.

* int numero = 3;
* String cadena = "Hola Mundo";
* double decimal = 4.5;
* boolean verdad = true;


`Operadores relacionales`

Permiten comprobar si un valor es mayor que (operador >), menor que (operador <), mayor o igual que (>=) y menor o igual que (<=).

Al final el operador lo valida entre dos valores o variables con la estructura:

vble1 > vble2
vble1 < vble2
vble1 >= vble2
vble1 <= vble2

`Operadores lógicos`

En Java disponemos de los operadores lógicos habituales en lenguajes de programación como son “es igual”, “es distinto”, menor, menor o igual, mayor, mayor o igual, and (y), or (o) y not (no).

* ==  Es igual
* !=  Es distinto
* <, <=, >, >=  Menor, menor o igual, mayor, mayor o igual
* &&  Operador and (y)
* ||  Operador or (o)
* !   Operador not (no)

**Otros operadores**

`Operadores Unarios`

Los operadores unarios en Java son aquellos que solo requieren un operando para funcionar.

* +	Operador unario suma. Indica un número positivo.
* -	Operador unario resta. Niega una expresión.
* ++	Operador de incremento. Incrementa el valor en 1.
* –	Operador de decremento. Decrementa el valor en 1.
* !	Operador de complemento lógico. Invierte el valor de un booleano


`Operadores incrementales`

Los operadores de incremento se pueden aplicar como prefijo o como sufijo.

* ++ variable;
* variable ++;
* -- variable;
* variable --;

`Operador de concatenacion`

 “+”

* System.out.println(“El total es ”+ resultado + “unidades”)


**Tipos de datos**


* Byte
* Short
* Int
* Long
* Float
* Double
* Char
* String inmutable
* Boolean


**Modificadores de nivel de acceso**

* Public: Proporciona acceso y visibilidad completqa a todos los elementos
* Protected: Brinda acceso y visibilidad a los elementos dentro de un paquete, clase o subclase pero no da visibilidad a elementos externos
* Private: Otorga acceso y visibilidad solo a elementos dentro de la misma clase
* Sin modificador: Cuando no se especifica un modificador concede

**Estructuras de control:**

IfElse y return

Public class IfElse

Do-while

La diferencia entre while y do-while es que la sentencia del do-while se ejecuta siempre, al menos una vez

En un while, si la condicional es falsa la primera vez, la sentencia no se ejecuta nunca

`Arrays:`

Grupo de variables relacionadas que comparten el mismo tipo y nombre.
Un array de una dimension se le llama Vector y al de mas de una dimension es una Matriz

`Operaciones con Arrays`

For (int I = 0; I <2; i++)

For (int j = 0;)


**Que es un UML ?**


Por que es necesario modelar:

* Necesito construir un buen software
* Tratar de comunicar la estructura de la forma deseada
* Para visualizar y controlar 
* Para comprender el sistema

Un modelo es una simplificación de la realidad(Abstraccion)

`Hay tres tipos de UML:`

* Modelo functional
* Modelo Objeto
* Modelo dinamico

Uno de los más communes de tipos de diagramas es el diagrama de clase

**Diagrama de Clase**

* Es conocido como vista estatica 
* Captura los objetos de la estructura 
* No contiene informacion relacionada al comportamiento dinamico


`Relaciones de UML`

* Asociacion: Describe la conexion entre dos instancias de la clase
* Depencia: Relacion entre dos elementos del modelo 
* Generalizacion: Relacion entre especificos y descripciones mas generales, usado por herencia y polimorfismo
* Relacion: Relacion entre especificaciones e implementacion.

**Patrones de Diseño**

`Que es un patron de diseño?`

* Es una regularidad discernible en el mundo o en un diseño artificial
* Una cosa que un diseñador experto sabe que no debe hacer es resolver cada problema desde los primeros principios

Por que ?

Esto tiene sentido ?

Ah escuchado usted la frase: No reinventar la rueda?

Basicamente es una solution general y reusable

Puede ser pensado como una buena practica para dar una solución a un problema



Los patrones de diseño pueden ser pensados bajo dos criterios:
* Proposito
* Alcance

El propósito refleja lo que el patron hace.

El alcance especifica si el patron aplica para las clases u objetos.


`Patrones Creacionales`

Tienen dos propósitos principales:

Encapsular el conocimiento sobre una clase especifica.

Tipos de patrones creaciones:

`Singleton:`

* Se asegura que la clase tiene una instancia proveen punto global de acceso
* Se asegura que ninguna otra instancia de la clase puede ser creada
* Provee un punto de acceso a la instancia

Intension:
Es un patron de diseño creacional que permite asegurarse de que una clase solo tiene una instancia
Problema: 
* Asegúrese de que una clase tiene una sola instancia.
* Proporcione un punto de acceso global a esa instancia. 

Solución:
* Hacer que el constructor predeterminado sea privado para evitar que otros objetos usen el operador new con la clase Singleton.
* Crear un método de creación estática que actúe como constructor.

`Abstract Factory:`

Ofrece una interfaz para crear familias de objetos

`Façade:`

Define un alto nivel de interfaces que hacen subsistemas faciles de usar

`Adopter:`

Convierte la interfaz  de una clase en otro interfaz que espera un cliente 

Se aplica cunado se quiere usar una clase existente y esta inrface no match like you need

**Patrones de comportamientos**

`Observador:`

Define una dependencia  de uno a muchos

`Modelo vista controlador:`

Es uno de los patrones mas communes, divide al Sistema en 3 partes separadas:

* Vista
* Usuario
* Controlador

**Tipos de Datos Abstractos**

Es un conjunto de objetos junto con un conjunto de operaciones
ADT son abstracciones matemáticas. Su definición no incluye ninguna manera de implementar las operaciones

Cuando decimos tipos de datos, pensamos en:
* Integers
* Reals
* Booleans

Cada uno de ellos tienen operaciones asociadas con ellos

Pensando en los ADT tenemos:
* Listas
* Colas
* Sets
* Grafos

Al igual que cualquier otro tipo de datos, los ADT también tienen operaciones asociadas
* Agregar
* Remover
* Contains

¿Cómo podemos implementar un ADT en Java? 

Classes se puede usar para implementar ADT porque permiten ocultar los detalles de implementación
Hacer que las operaciones en los ADT no sean llamar a métodos de la clase

Qué operaciones deben estar dentro de un ADT ?? 

Es una decisión de diseño del programador
Al implementar un ADT tenga cuidado de no exponer los detalles de las implementaciones

ARRAYS

* Son objetos a una extensión muy limitada
* No hay palabra clave con la que se declaren todas las matrices
* Los pueden considerarse instancias de una clase de matriz entendida



Como declararlos

Int[ ] a;
Int a[ ];

Int[ ] a = new int[10];
Int[ ] b ={5, 4, 2, 1};

Como accesar a ellos: Mediante indices

Limitaciones que presentan

No se puede cambiar el tamaño, habría que hacer uno nuevo y meter los elementos del anterior


**Matrices**

Una matriz se puede ver como un array de dos dimensiones o un array de arrays

**Listas Enlazadas**

Estructura de datos lineales donde cada elemento (nodo) es un objeto independiente no necesariamente adyacente en la memoria

Estruturas de Datos Dinamicas:

* El número de nodos no es fijo
* Una lista puede crecer y reducirse a petición
* Cualquier aplicación que tenga que lidiar con un número no conocido de objetos tendrá que utilizar
* Un nodo contiene campos de datos que es una referencia a otro nodo. Así es como se vinculan los nodos
* Por lo que cada nodo contiene se compone de datos y una referencia a otro nodo de la lista

Para aumentar el rendimiento, especialmente al insertar al final, puede agregar una referencia al último nodo (lista de doble extremo)


**Listas Doblemente Enlazadas**

Es una variación de la lista simple
La ventaja es que facilitar la navegación hacia atrás de la lista
Cada nodo tiene dos referencias a otros nodos en lugar de uno 
La desventaja de la lista de doble vinculación se ocupa de más vínculos

**Listas Circulares**

Podemos ir desde el inicio hasta el final y nos podemos devolver
Cada nodo tiene un sucesor y el elemento "último" es sucedido por el elemento "first

Deleting
location.next = location.next.next:

Inserting
El siguiente del anterior va a ser el nuevo nodo

Cuándo utilizar una lista circular?

-Aplicaciones que necesitan acceder a ambos extremos de la lista

**Pilas**

`Ultimo en entrar, primero en salir`

Una pila permite acceso a un solo elemento de datos:

Los procesadores usan pilas de forma intensiva

Los compiladores utilizan pilas para interpretar las expresiones del lenguaje de programación


Las pilas tienen tres operaciones principales:

* Pop: remueve el elemento de la parte de arriba.
* Push: agrega un nuevo elemento.
* Peek: obtiene un elemento pero no lo elimina.

Estas formas son las únicas para poder atravesar o recorrer una pila.

**Cola**

Es similar a la pila pero sigue  FIFO(First in , First out).

Es usado como abstracción de muchas situaciones de la vida real.

`Operaciones de cola`
* Enqueue: Agrega un elemento the rar de la cola.
* Dequeue: Remueve un elemento del principio.
* Peek: Obtiene el elemento del principio sin removerlo

**Colas de prioridad**

Son estructuras de datos mas especializadas que una cola o una pila.

Es una herramienta eficiente en un numero sorprendente de situaciones.

Como una cola normal este tiene un frente y un rear. Los elementos son recorridos desde el frente 

Un artículo con la tecla más baja siempre está en la parte delantera, los elementos se insertan en la posición adecuada para mantener el orden.

**Algoritmos**

Un algoritmo es un proceso infinito de pasos precisos para resolver un problema.

Características:

* Finito: Termina después de un numero finito de pasos.
* Indefinido: Cada paso es precisamente definido.
* Tiene definida la entrada
* Son efectivos
* Determinista
* Tiene una salida
* Son efectivos

`Qué es un algoritmo de análisis?`

Es un metodo para estimar el recurso

Para que analizar un algoritmo:

* Para descubrir caracteristicas de un algoritmo en orden o evaluar la idoneidad por varias aplicaciones.
* Comparar un algoritmo con otro con la misma aplicación 
* Clasificar problemas y algoritmos por dificultad
* Mejorar la compresión, mejorar implementaciones y algoritmos.

Factores que afectan el runtime

* Computer system(CPU, Memoria, Disco)
* Compilador
* Lenguaje de programación
* Sistema operativo
* Desarrollador
* Tamaño de entrada
* Aplicaciones que corren en la computadora

Características de interes

* Tiempo(CPU)
* Espacio en memoria 
* Que tanto espacio requerimos
* Ancho de banda
* Espacio en el disco
* Dispositivos de periferia 
* Cualquier recurso en la computadora

Buenas medidas, Malas medidas:

* Empiricas: Benchmark
* Simulational: Casos de prueba de datos simulados
* Analytical: Modelo matemático (tiempo y espacio)


**Complejidad Computacional**

Clasifica los problemas computacionales según su dificultad

* Complejidad de tiempo
* Complejidad del espacio


`Complejidad de tiempo`
* Clasifica la cantidad de tiempo que tarda un algoritmo
* Enfoque en las operaciones dominantes, las que realizan operaciones más "primitivas
* Rendimiento de CPU
* Ciclos por instrucción
* Instrucciones por ciclo
* Instrucción por segundo
* Instrucciones elementales vs Instrucciones compuestas 

`Instrucciones de tiempo constante `

* operadores aritméticos básicos
* operadores bit a bit
* operadores lógicos
* Jumps

Mejor, peor y promedio

* Mejor caso: uso de recursos al menos
* Peor caso Escenario: uso de recursos como máximo
* Escenario de caso promedio: uso de recursos en promedio


`Notación Big-O`

El trabajo se puede calcular como una función del tamaño de la entrada al algoritmo
Es posible expresar una aproximación de esta función utilizando una notación matemática llamada orden de magnitud o Big-O


`Selection sort:`

Tenemos una lista de nombres y preguntamos en que parte ponerlo en orden alfabético.

Encuentre el nombre que viene primero en orden alfabético y escriba una segunda hoja de papel.

Tache el nombre en la lista original.

Continúe el ciclo hasta que todos los nombres en la lista original hayan sido tachados y escritos en la segunda lista, que está ordenada.

Un ligero ajuste implica el intercambio de elementos:

A medida que "tacha" elementos de la lista original, se abre un espacio libre
Cambie el elemento encontrado con la posición "actual".

`Algoritmo de la burbuja`

No es muy eficiente.

Organice la siguiente línea de niños por su altura (ascendente) pero solo puede ver dos niños adyacentes al mismo tiempo

Comience en el extremo izquierdo de la línea y compare a los dos niños en la posición 0 y 1.

Si el de la izquierda es más alto, los intercambias

Si el de la derecha es más alto, no haga nada.

Muévase sobre una posición y compare a los niños en las posiciones 1 y 2.

Continúa hasta llegar al extremo derecho.

En este punto, sabes que el niño más alto está en el extremo derecho. A medida que el algoritmo progresa, los ítems de los biggets "burbujean" hasta el final de la matriz.


`Insertion Sort`

-Organizar la siguiente línea de los niños por su altura (ascendente).

`Shell Sort`

* Propuesto por DonaldL. Shell
* Basado en la ordenación de inserción, pero agrega una nueva característica que mejora drásticamente su performance.
* Bueno para matrices de tamaño mediano (hasta unos pocos miles de elementos)


`MergeSort`

La ordenación de mezcla primero divide la matriz en mitades iguales y luego las combina de una manera ordenada



`QuickSort`

`RadixSort`

* Utiliza un enfoque diferente para el resto de algoritmos. 
*  Otros algoritmos ven la llave de cada elemento como una unidad atómica. 
* Radix sort desensambla los dígitos y organiza los elementos de datos según el valor de los dígitos.

**Arboles**

`Busqueda Binaria`

* Encuentra un número en una matriz ordenada
* Compara el elemento de entrada con el centro de la array.
* Si el elemento de entrada coincide, devuelva el índice al elemento de chat. 
* De lo contrario, ejecuta el algoritmo con la subbarra derecha o izquierda, dependiendo de si la clave de entrada es mayor o menor que el elemento central. 
* Array mus ser ordenado
* O(log(N))
* Para aplicar este debo algoritmo tener ordenado el array


`Hashing`

* Un valor hash también llamado resumen de mensaje es un número generado a partir de una cadena de texto. 
* Asigna grandes conjuntos de datos a conjuntos pequeños
* Es un método de búsqueda rápida
* Transforma las claves en índices
* Problemas de colisiones
* Como dos o más claves con el mismo índice



Buenas medidas y malas medidas

`Rendimiento de la CPU`

Instrucciones de tiempo constante
* Operadores aritméticos básicos

Mejor, peor y promedio
* Mejor escenario de caso: uso de recursos al menos
* Peor escenario de caso: uso de recursos como máximo
* Uso promedio de recursos de escenario de caso en promedio

`Big-O-Notation`

Usamos la notación Θ grande para acotar de manera asintótica el crecimiento de un tiempo de ejecución a que esté dentro de factores constantes por arriba y por abajo. A veces queremos acotar solo por arriba.

`Tiempo constante: O(1)`
* Asignación de un valor a alguna variable
* Insertar un elemento en una matriz
* Determinar si un número binario es par o impar
* Recuperar el elemento I de una matriz

`Tiempo logarítmico: O(Log n)`
* El tiempo logarítmico crece más lento a medida que n crece
* Algunos ejemplos comunes pf tiempo logarítmico son:
Búsqueda binaria

`Tiempo lineal: O(n)`
El bucle ejecuta N veces
* Supongamos que la instrucción dentro del bucle es O(1)
* El tiempo total para el bucle es N*O(1) que es igual a O(N) también conocido como tiempo lineal

`Tiempo lineal: O(n*Log n)`
* Los algoritmos lineales son capaces Si un buen rendimiento con conjuntos de datos muy grandes.
* Algunos ejemplos de algoritmos linealitmáticos son: Heapsort, MergeSort, QuickSort.
Quadratic Time: O(n**2)

Algunos ejemplos adicionales de tiempo cuadrático son: 
* Realizar búsqueda lineal en un matrix.
* Complejidad de tiempo de QuickSort que es altamente. 
* InsertionSort

**Estructura jerárquica de datos (Arboles y Grafos)**

`Que es un arbol?`

* Un árbol es una de las estructuras fundamentales de almacenamiento de datos utilizada en la programación 
* Combina las ventajas de una matriz ordenada y una lista vinculada (Búsquedas rápidas & Inserción y eliminación rápida)

Un árbol consta de nodos conectados por edges(aristas). Los nodos se representan como círculos y las aristas como líneas que conectan los círculos.

* Al igual que en las listas vinculadas, los nodos son omposed de datos y referencias (bordes) a otros nodos
* Dado que los árboles son entidades matemáticas hay muchos conocimientos teóricos sobre los árboles
* Los árboles son pequeños en la parte superior y grandes en la parte inferior 
* Hay muchos tipos de árboles:

* Arboles Binarios

* Heap trees

* AVL

* SPLAY

* B, B+, B*

* Expression Trees

* N-array Trees

* Implementar sistemas de archivos
* Organizar datos que necesitan ser de búsqueda
* En bases de datos, los datos se almacenan como árboles B o cualquiera de sus variaciones
* Algoritmos de compresión 
* Los compiladores utilizan árboles para representar expresiones sintácticas

Terminología del árbol

* "Caminar" de nodo a nodo da como resultado una secuencia de nodos, esto se denomina ruta de acceso
* El nodo en la parte superior del árbol se denomina raíz. Sólo hay una raíz. 
* Ant node (excepto la raíz) tiene exactamente un borde que se ejecuta hacia arriba a otro node.
* Cualquier nodo puede tener una o más líneas que se ejecutan hacia abajo a otros nodos. Estos nodos siguientes se denominan niños. 
* Un nodo que no tiene elementos secundarios se denomina hoja
* Cualquier nodo se puede considerar como la raíz de un 
* de subárbol
* Nodos con el mismo elemento primario son hermanos 
* La longitud de un trazado es el número de aristas en el trazado. Hay una ruta de longitud cero de cada nodo a sí mismo
* La profundidad de un bode es la longitud pf la ruta única desde la raíz hasta el nodo
* Root está en una profundidad cero
* La altura de un nodo es la longitud de la ruta más larga desde el nodo hasta una hoja
* Dependiendo del orden de inserción, un árbol puede desequilibrarse. 
* Eliminar operación: cuando el nodo es una hoja, es tan simple como eliminar ese nodo. 
* Cuando el nodo tiene un elemento secundario, el elemento primario tiene que ajustar su vínculo para omitir el nodo
* Es un árbol de búsqueda binario con una condición de equilibrio. Esta condición es fácil de mantener asegurando que la profundidad del árbol es. 
* En el contexto AVL, la altura de un árbol es el nivel máximo de un árbol más uno. 
* Un árbol nulo tiene una altura de cero. 


`Arbol AVL`

Insertar:

* La inserción de un nuevo nodo puede dar lugar a una infracción de la condición AVL 
* Después de la inserción, solo los nodos que están en la ruta de acceso desde el punto de inserción al new.
* el mismo proceso que el algoritmo de búsqueda binaria. El nuevo nodo se agrega como una hoja con un error de equilibrio de 0. 
* Retroceder la ruta de acceso para volver a calcular el factor de equilibrio
* Solo los nodos de la ruta de búsqueda podrían haber cambiado su valor.

`Arbol Splay`

* Rotation Simple

La simple rotación del árbol utilizada en los árboles AVL y treaps también se aplica en la raíz del árbol splay, moviendo el nodo splayed x hacia arriba para convertirse en la nueva raíz del árbol. Aquí tenemos una < x < B <y C, y el nodo splayed es x o y dependiendo de la dirección en la que se encuentra la rotación. Se resalta en rojo.

* Zig-Zig and Zag-Zag

Las rotaciones más abajo en el árbol se realizan en pares para que los nodos de la ruta de acceso desde el nodo splayed hasta la raíz se acerquen a la raíz en promedio. En el caso "zig-zig", el nodo splayed es el hijo izquierdo de un niño izquierdo o el hijo derecho de un niño derecho ("zag-zag").

* Zig-Zag

En el caso "zig-zag", el nodo splayed es el elemento secundario izquierdo de un elemento secundario derecho o viceversa. Las rotaciones producen un subárbol cuya altura es menor que la del árbol original. Por lo tanto, esta rotación mejora el equilibrio del árbol. En cada uno de los dos casos mostrados, y es el nodo splayed.

`Operaciones de Arbol Splay`

Insertar:

Cuando se inserta un elemento, se realiza una splay

Encontrar:

El último acceso durante la búsqueda se reproduce

EncontrarMinimo y EncontrarMaximo:

Realizar una repetición después del éxito

BorrarMinimo

BorrarMaximo

Remover

Arbol Heap


Un  árbol Heap es un árbol binario con las siguientes características 
* Se completa 
* Implementado como una matriz
* Satisface la condición del montón

**HEAP**

Los arboles Heap son estrictamente binarios
Buscar formulas del heap para ver quien es padre y etc.

Operación de Remover

Elimina el nodo con la clave máxima
La clave máxima siempre es la raíz, por lo que es fácil de encontrar

Insertar
 
Siempre se hace al final


`Arboles N-array`

* Como su nombre indica, en un árbol n-ary, cada nodo puede tener un número arbitrario de hijos 
* Es definitivamente más difícil de implementar que los árboles binarios
* También se llama telones no binarios
* Cómo acceder a los hijos de un árbol
* Proporcionar acceso a la izquierda más secundario y desde ese nodo, proporcionar acceso al siguiente hermano a la derecha

``Arboles B

Los árboles que hemos visto hasta ahora suponen que todas las estructuras de datos están en la memoria principal de la máquina
Cuando los datos crecen, tiene que mantenerse en el disco (al menos parte de él)


Un árbol B de orden m, es un árbol m-arry con las siguientes propiedades:
* propiedad #1 - Si el nodo raíz es un nodo no hoja, debe tener un máximo de ramas m, pero no menos de 2 children.
* Propiedad #2 - Todos los nodos no hoja (excepto la raíz) tienen entre m/2 y m niños. 
* Property #3 - Un nodo no hoja con claves n-1 debe tener n número de elementos secundarios 
* Property #4 - Todos los nodos, excepto la raíz, deben tener al menos [m/2]-1 claves y un máximo de m-1 keys.
* Propiedad #5 - Todos los valores clave con


Un árbol B siempre está perfectamente equilibrado 

Nodos se denominan normalmente páginas

El propósito de un árbol B es reducir la profundidad del árbol, reduciendo el acceso al disco.

Tenga en cuenta que el árbol B crece hacia arriba, desde la raíz.

En resumen, la inserción implica:
* Buscar la clave que se va a insertar en el árbol. Habrá una ruta de búsqueda determinada por las claves de las páginas.
* Si la clave no está en el árbol en, la ruta de búsqueda terminará en una licencia
* Si la hoja no está llena, la inserción es posible 
* Si la hoja está llena, la división comienza a suceder.

La división de un nodo implica:
* Separar el nodo en mitades en el mismo nivel
* La tecla media va hacia arriba en la ruta de búsqueda repitiendo el proceso de inserción en el nodo precedente.
* La ascensión de la tecla media puede propagarse hasta la raíz.

Operación Eliminar

* La eliminación es análoga a la inserción, pero un poco más complicada
* Debe asegurarse de que un nodo no se vuelva demasiado pequeño durante la eliminación (solo se permite que root tenga menos de m/2 claves)
* Hay 3 casos para eliminar una clave


¿Qué es un árbol B?

Las ventajas de un árbol B
* Los registros se pueden obtener en el mismo número de accesos de disco.
* La altura del árbol permanece equilibrada y menos en comparación con el árbol B. 
* Podemos acceder a los datos almacenados en un árbol B de forma secuencial y directa. 
* Las claves se utilizan para la indexación. 
* Consultas de búsqueda más rápidas, ya que los datos se almacenan solo en los nodos hoja.



`Arboles de Expresion`

Una aplicación importante de los árboles binarios son árboles de expresión

Una expresión es una secuencia de tokens (componentes léxicos que siguen a un conjunto de reglas específicas)

Pensar en un token como operador o palabra clave en un lenguaje de programación 


Un árbol de expresiones es un árbol binario con las siguientes propiedades:
* Cada hoja es un operando
* Los nodos raíz e interno son nodos son operadores
* Cada subárbol es una subexpresión que su raíz es un operador

Mayormente utilizado en compiladores para representar las expresiones del lenguaje de programación en la memoria


**Grafos**

Grafos son generales en estructuras de datos que tienen una amplia gama de aplicaciones

* Sociologia
* Quimica
* Geografia 
* Ingeniería Electrica

Un grafo G grupos fisicamente juntos o entidades conceptuales.

Un grafo esta compuesto de:

* Vertices, nodos o puntos que representan relaciones entre entidades
* Aristas, arcos o lineas que representan relaciones entre nodos

Un grafo es denotado como G={V,A}

Un grafo puede ser dirigido o no dirigido

![](https://github.com/BrayanSolanoF/Datos1/blob/master/Geog597i_Lesson8_directedgraph.jpg)

`Conceptos y definiciones`

Una arista puede tener un peso asociado denotando una magnitud asociada con la relación.

Grafos con peso establecidos en los bordes se pueden llamar grados con peso.

El grado de v es una cualidad de un nodo de un grafo. En un grafo no dirigido es el numero de aristas que contiene v

En un grafo dirigido los grados internos es el numero de extremos de la cola adyacentes a v. Los grados externos es el numero de puntas de la cabeza adyacentes a v

Un camino P=(V0,V1,V2,...VN) is a set of vertices que forman el camino desde V0 hasta VN

Un ciclo es un camino simple que comienza y termina en un mismo nodo

Un DAG es un grafo acíclico dirigido , un grafo donde no hay ciclos

Un grafo esta conectado si el camino entre cualquier par de nodos que lo componen esta conectado.

Un grafo esta fuertemente conectado si el grafo esta conectado y es un dígrafo

![](https://github.com/BrayanSolanoF/Datos1/blob/master/slide_9.jpg)

`Los grafos pueden ser representados usando dos approaches diferentes:`

* Usando un array bidimensional conocido como matriz adyacente

* Usando una representación dinamica conocida como lista adyacente

Eligiendo entre una representación o la otra depende de el tipo de array y las operaciones que se van hacer



`Lista de adyacencia `

Una lista de adyacencia es una lista enlazada donde cada elemento representa un nodo de un grafo.

Cada elemento contiene una lista de relaciones con otro nodo.

![](https://github.com/BrayanSolanoF/Datos1/blob/master/graph-ajacency-list-cpp.jpg)

`Grafos trasversales`

Un grafo trasversal involucra visitar nodos accesibles empezando desde un nodo especifico


`Breadth-First`

BFS significa Breadth First Search es una técnica basada en vértices para encontrar una ruta más corta en el gráfico. Utiliza una estructura de datos Cola que sigue primero en primero. En BFS, se selecciona un vértice en un momento en que se visita y se marca, a continuación, se visita y almacena su adyacente en la cola. Es más lento que DFS.


`Depth-First`

DFS significa Profundidad Primera Búsqueda es una técnica basada en bordes. Utiliza la estructura de datos Stack, realiza dos etapas, los vértices visitados primero se insertan en stack y en segundo lugar si no hay vértices y se extraen los vértices visitados.


![](https://github.com/BrayanSolanoF/Datos1/blob/master/687474703a2f2f7777772e6373652e756e73772e6564752e61752f7e62696c6c772f4a757374736561726368312e676966.gif)


`Shortest-path: Dijkstra`

Algoritmo Dijkstra encuentra el camino mas corto entre un nodo origen hacia todos los demás nodos en un grafo con pesos positivos.


`Algoritmos de Grafos`

**Floyd**

El algoritmo de ruta más corta de todos los pares también se conoce como algoritmo Floyd-Warshall se utiliza para encontrar todo el problema de ruta más corta del par de un gráfico ponderado determinado. Como resultado de este algoritmo, generará una matriz, que representará la distancia mínima desde cualquier nodo a todos los demás nodos del gráfico.

![](https://github.com/BrayanSolanoF/Datos1/blob/master/Screen%20Shot%202019-11-13%20at%208.30.59%20AM.png)

Al principio, la matriz de salida es la misma que la matriz de coste dada del gráfico. Después de eso, la matriz de salida se actualizará con todos los vértices k como vértice intermedio. 

La complejidad temporal de este algoritmo es O(V3), aquí V es el número de vértices en graph.

Entrada: la matriz de costes del gráfico

![](https://github.com/BrayanSolanoF/Datos1/blob/master/Screen%20Shot%202019-11-13%20at%208.32.12%20AM.png)


Salida: matriz de todos los pares de trayectos más cortos.

![](https://github.com/BrayanSolanoF/Datos1/blob/master/Screen%20Shot%202019-11-13%20at%208.32.19%20AM.png)


`Camino mas corto`

Como calcular el camino mas corto entre dos pares de nodos
* Se ejecuta el algoritmo de Dijkstra para cada nodo
* Pero es una solución mas directa

El algoritmo de Floyd calcula usando programación dinámica el camino mas corto para cada par de nodos.

El algoritmo de Floyd representa el grafo com un peso en la matriz.

Este algoritmo determina una nueva matriz de n*n elementos.


**Minimal Spanning Tree**

Un grafo no dirigido es usado como modelo simétrico relacionado entre varices de el grafo. Cualquier arco(V,W) de un grafo no dirigido es el mismo la arco(W,V)

Una tarea común es determinar si para cualquier par de vertices.

Un minimal spanning tree is a subset of the grafo que 


**Prim**

Algoritmo de Prim es un algoritmo perteneciente a la teoría de los grafos para encontrar un árbol recubridor mínimo en un grafo conexo, no dirigido y cuyas aristas están etiquetadas.

En otras palabras, el algoritmo encuentra un subconjunto de aristas que forman un árbol con todos los vértices, donde el peso total de todas las aristas en el árbol es el mínimo posible. Si el grafo no es conexo, entonces el algoritmo encontrará el árbol recubridor mínimo para uno de los componentes conexos que forman dicho grafo no conexo.

![](https://github.com/BrayanSolanoF/Datos1/blob/master/Screen%20Shot%202019-11-13%20at%2010.19.20%20PM.png)


**Kruskal**

Es un algoritmo de la teoría de grafos para encontrar un árbol recubridor mínimo en un grafo conexo y ponderado. Es decir, busca un subconjunto de aristas que, formando un árbol, incluyen todos los vértices y donde el valor total de todas las aristas del árbol es el mínimo. Si el grafo no es conexo, entonces busca un bosque expandido mínimo (un árbol expandido mínimo para cada componente conexa).

`Características`:

El algoritmo de Kruskal es un ejemplo de algoritmo voraz.
Un ejemplo de árbol expandido mínimo. Cada punto representa un vértice, el cual puede ser un árbol por sí mismo. Se usa el Algoritmo para buscar las distancias más cortas (árbol expandido) que conectan todos los puntos o vértices.


![](https://github.com/BrayanSolanoF/Datos1/blob/master/Screen%20Shot%202019-11-13%20at%2010.24.44%20PM.png)

 