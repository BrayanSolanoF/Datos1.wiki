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
`Intension:` 

Es un patron de diseño creacional que permite you ensure that a class has only one instance
Problem: 
•Ensure that a class has just a single instance.
•Provide a global access point to that instance.
Solution:
•Make the default constructor private, to prevent other objects from using the new operator with the Singleton class.
•Create a static creation method that acts as a constructor. 

Abstract Factory:
Ofrece una interfaz para crear familias de objetos

Façade:
Define un alto nivel de interfaces que hacen subsistemas faciles de usar

Adopter:
Convierte la interfaz  de una clase en otro interfaz que espera un cliente 
Se aplica cunado se quiere usar una clase existente y esta inrface no match like you need

Patrones de comportamientos

Observador:
Define una dependencia  de uno a muchos

Modelo vista controlador:
Es uno de los patrones mas communes, divide al Sistema en 3 partes separadas:
•Vista
•Usuario
•Controlador

Abstract Data Types

It is a set of objects together with a set of operations
ADTs are mathematical abstractions. Their definition does not include any way to implement the operations

When we say data types, we think of:
•Integers
•Reals
•Booleans
Each of those have operations associated whit them

Thinking on ADTs we have:
•Lists
•Queues
•Sets
•Graphs
Just like any other data type, ADTs also have operations associated
•Add
•Remove
•Contains

How can we implement an ADT in Java?
Classes can be used to implement ADTs because they allow to hide the implementation details
Doing operations on the ADTs is just calling methods of the class

ADT is not an OO concept

In the OO context, and ADT can be the same as an interface or a class with some characteristics

Which operations should be inside an ADT ??
That is a design decision of the programmer
When implementing an ADT be careful of not exposing implementations details

ARRAYS

•They are objects to a very limited extend
•There is no keyword with which all arrays are declared
•The may be considered instances of an understood array class


How to declare:

Int[ ] a;
Int a[ ];

Int[ ] a = new int[10];
Int[ ] b ={5, 4, 2, 1};

How to access elements 

Mediante indices

Some limitations
No se puede cambiar el tamaño, habria que hacer uno nuevo y meter los elementos del anterior
Changing the size of the array is expensive:
•Create a new array
•Copying all data from the array with the old size to the array with the new size
The data in the array are next to each other sequentially in memory

MATRIX

A matrix can be thought as a two dimensional array or an array of arrays

**LINKED LISTS**

Linear data structure where each element (node) is a separate object a not necessarily adjacent in memory

A dynamic data structures:
•The numbers of nodes is no fixed
•A list can grow and shrink on demand
•Any application which has to deal with an unknow number of objects will need to use
A node contains s data field that is a reference to another node. This is how the nodes are linked
So each node holds is composed of data and a reference to another node in the list

To increase performance, specially when inserting at the end, u can add a reference to the last node(double-ended list)

DOUBLE-LINKED LISTS

Is a variation of the simple list
The advantage is that ease backward navigation of the list
Each node has two references to other nodes instead of one 
The downside of double-linked list is dealing with more links

Linked List
-There is more than one specific way to implement a linked list

Double linked lists
Puedo pasar del primero nodo hasta el ultimo

The downside of double-linked list is dealing with more links while inserting/deleting nodes.
Nodes are little bigger because they have an extra link

Insert at the beginning

Circular Lists 
Podemos ir desde el inicio hasta el final y nos podemos devolver
Every node has a successor and the “last” element is succeeded by the “first” element
Deleting
location.next = location.next.next:
Inserting
El siguiente del anterior va a ser el nuevo nodo
When to use a circular lists
-Applications that need to access both ends of the list


STACKS
ultimo en entrar, primero en salir
A stack allos access to only one data item:

Processors use stacks intensively
Compilers use stacks to interpret the programming language expressions


Las pilas tienen tres operaciones principales:
Pop: remueve el elemento de la parte de arriba.
Push: agrega un nuevo elemento.
Peek: obtiene un elemento pero no lo elimina.

Estas formas son las únicas para poder atravesar uo recorrer una pila.

**Cola**
Es similar a la pila pero sigue  FIFO(First in , First out).
Es usado como abstracción de muchas situaciones de la vida real.
Operaciones de cola
Enqueue: Agrega un elemento the rar de la cola.
Dequeue: Remueve un elemento del principio.
Peek: Obtiene el elemento del principio sin removerlo

**Colas de prioridad**
Son estructuras de datos mas especializadas que una cola o una pila.
Es una herramienta eficiente en un numero sorprendente de situaciones.

Como una cola normal este tiene un frente y un rear. Los elementos son recorridos desde el frente 

An item with the lowest key is always at the front, items are inserted in the proper position to maintain order.

**Algoritmos**

Un algoritmo es un proceso infinito de pasos precisos para resolver un problema.

Características:

-Finito: Termina después de un numero finito de pasos.
-Indefinido: Cada paso es precisamente definido.
-Has a well defined input
-Son efectivos
-Determinista
-Tiene una salida
-Son efectivos

Qué es un algoritmo de análisis?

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

* Empiricas: 
Benchmark
* Simulational:
Simulated Data
Test Cases
* Analytical:
Mathematical Model(time & Space)

Computational Complexity

Classifies computational problems according their difficulty
Time complexity
Space Complexity

Time complexity
•Classifies the amount of time taken by an algorithm
•Focus on dominant operations, the ones which  perform more ”primitive” operations
CPU Performance
•Cycles per instruction
•Instructions per cycle
•Instruction per second
•Elementary instruction vs Composed instructions

Constant Time Instructions 
-Basic Arithmetic Operators
-Bitwise operators
-Logical operators
-Jumps

Best, worst and average

-Best case scenario: resource usage at least
-Worst case Scenario: resource usage at most
-Average case scenario: resource usage on average


Big-O notation 

Work can be calculated as a function of the size of the input to the algorithm
It is possible to express an approximation of this function using a mathematical notation called order of magnitude or Big-O

11/09/2019

Selection sort:

Tenemos una lista de nombres y preguntamos en que parte ponerlo en orden alfabético.
Encuentre el nombre que viene primero en orden alfabético y escriba una segunda hoja de papel.

Tache el nombre en la lista original.
Continúe el ciclo hasta que todos los nombres en la lista original hayan sido tachados y escritos en la segunda lista, que está ordenada.
Mantener un segundo elemento listo f implica usin más memoria.

Un ligero ajuste implica el intercambio de elementos:
A medida que "tacha" elementos de la lista original, se abre un espacio libre
Cambie el elemento encontrado con la posición "actual".

Algoritmo de la burbuja

No es muy eficiente.
Organice la siguiente línea de niños por su altura (ascendente) pero solo puede ver dos niños adyacentes al mismo tiempo

Comience en el extremo izquierdo de la línea y compare a los dos niños en la posición 0 y 1.

Si el de la izquierda es más alto, los intercambias

Si el de la derecha es más alto, no haga nada.

Muévase sobre una posición y compare a los niños en las posiciones 1 y 2.

Continúa hasta llegar al extremo derecho.
En este punto, sabes que el niño más alto está en el extremo derecho. A medida que el algoritmo progresa, los ítems de los biggets "burbujean" hasta el final de la matriz.

13/09/2019

Insertion Sort

-Arrange the following line of kids by its height(ascending).

Shell Sort

-Proposed by DonaldL. Shell
-Based on insertion sort, but adds a new feature that dramatically improves its performance.
-Good for medium-sized arrays(up to a few thousand items)

25/09/2019

MergeSort

Merge sort first divides the array into equal halves and then combines them in a sorted manner

02/10/2019

QuickSort
RadixSort
* Uses a different approach to the rest of algorithms.
* Other algorithms see the 🔑 of each element as an atomic unit.
* Radix sort disassembles the 🔑 into digits and arranges the data items according to the value of the digits.


09/10/2019

Binary Search 

* Finds a number in a sorted array
* Compares the input element with the middle of the array.
* If the input element matches, return the index to chat element.
* Otherwise, runs the algorithm with the right or left subarray, depending if the input key is greater or less than the middle element.
* Array mus be sorted
* O(log(N))
* Para aplicar este algoritmo debo tener ordenado el array

Hashing

* A hash value also called a message digest is a number generated from a string of text.
* Maps large sets of data to small sets
* It's fast search method
* Transforms keys to indexes
* Tiene problemas de colisiones
* Like two or more keys with the same index

16/10/2019

Good Measures & Bad Measures

CPU PERFORMANCE
Constant Time Instructions
* Basic Arithmetic Operators

Best, worst & average
* Best case scenario: resource usage at least
* Worst case scenario: resource usage at most
* Average case scenario resource usage on average

Big-O-Notation

Usamos la notación Θ grande para acotar de manera asintótica el crecimiento de un tiempo de ejecución a que esté dentro de factores constantes por arriba y por abajo. A veces queremos acotar solo por arriba.

Constant Time: O(1)
* Assigning a value to some variable
* Inserting an element in an array
* Determining if a binary number is even or odd
* Retrieving element I from an array

Logarithmic Time: O(Log n)
* Logarithmic time grows slower as n grows
* Some common examples pf logarithmic time are:
Binary search

Insert or delete an element into a heap

Linear Time: O(n)
The loop executes N times
* Assume the statement inside the loop is O(1)
* The total time for the loop is N*O(1) which equals O(N) also known as linear time

Linearithmic Time: O(n*Log n)

* Linearithmic algorithms are capable If good performance with very large data sets.
* Some examples of linearithmic algorithms are: Heapsort, MergeSort, QuickSort.

Quadratic Time: O(n**2)

Some extra examples of quadratic time are:
* Performing linear search in a matrix.
* Time complexity of QuickSort which is highly.
* InsertionSort

Hierarchical Data Structure (Arboles y Grafos)

What is a tree

* A tree is one of the fundamental data storage structure used in programming 
* It combines the advantages of an ordered array and a linked list(Fast searches & Fast insertion and deletion)

A tree consists of nodes connected by edges(aristas). Nodes are represented as circles and the edges as lines connecting the circles.

* Just like in linked lists, nodes are omposed of data and references(edges) to other nodes
* Given that trees are mathematical entities there is many theoretical knowledge about trees
* Trees are small on top and large on the bottom. like inverted real life trees.
* There are many types of trees:

Binary trees

Heap trees

AVL

SPLAY

B, B+, B*

Expression Trees

N-array Trees

* Implement file systems
* Organizate data that needs to be search
* In databases, data is stored as B trees or any of its variations
* Compression algorithms 
* Compilers use trees to represent syntactic expressions

Tree terminology 

"Walking" from node to node results in a sequence of nodes, this is called path

The node at the top of the tree is called the root. There is only one root.

Ant node(except the root) has exactly one edge running upward to another node.

Any node may have one or more lines running downward to other nodes. These nodes below are called children.

A node that has no children is called a leaf

Any node can be considered to be the root of a subtree 

Nodes with the same parent are called siblings 

The length of a path is the number of edges on the path. There is a path of length zero from every node to itself

The depth of a bode is the length pf the unique path from the root to the node

Root is at a depth zero

The height of a node is the length of the longest path from the node to a leaf

23/10/2019

* Depending on the insertion order, a tree can become unbalanced.
* Delete Operation: When the node is a leaf, is as simple as deleting that node.
* When the node has one child, the parent has to adjust its link to bypass node
* Is a Binary search tree with a balance condition. This condition is easy to maintain ensuring that the depth of the tree is.
* In the AVL context, the height of a tree is the maximum level of a tree plus one.
* A null tree has a height of zero.
* Balancear un árbol me ayuda a tener búsquedas en menor tiempo.

AVL TREE
Insert Operation 

* Inserting a new node can result in a violation of the AVL condition 
* After the insertion, only nodes that are on the path from the insertion point to the new.
* Follo the same process as the binary  search algorithm. New node is added as a leaf with a balance facto of 0.
* Backtrack the path to recalculate the balance factor
* Only the nodes in the search path could have change its value.

**Splay Tree**

* Simple Rotation

The simple tree rotation used in AVL trees and treaps is also applied at the root of the splay tree, moving the splayed node x up to become the new tree root. Here we have A < x < B < y < C, and the splayed node is either x or y depending on which direction the rotation is. It is highlighted in red.

* Zig-Zig and Zag-Zag

Lower down in the tree rotations are performed in pairs so that nodes on the path from the splayed node to the root move closer to the root on average. In the "zig-zig" case, the splayed node is the left child of a left child or the right child of a right child ("zag-zag").

* Zig-Zag

In the "zig-zag" case, the splayed node is the left child of a right child or vice-versa. The rotations produce a subtree whose height is less than that of the original tree. Thus, this rotation improves the balance of the tree. In each of the two cases shown, y is the splayed node:

**Splay tree operations**

`Insertion`

When an item is inserted, a splay is performed 

`Find`

The last accessed during the search is splayed

`FindMin and FinMax`

Perform a splay after the success 

`DeleteMin`

`DeleteMax`

`Remove`

**Heap Tree**

In a previous topic, we learned about priority queues

Traditionally a priority queue can be implemented with arrays or linked lists

A heap is a binary tree with the following characteristics 
* It is complete 
* Implemented as an array
* Satisfies the heap condition 



01/11/2019

**HEAP**

Los arboles Heap son estrictamente binarios
Buscar formulas del heap para ver quien es padre y etc.

Removal Operation 

Removes the node with the maximum key
The maximum key is always the root, so it is easy to find

Insertion 
Siempre se hace al final


**N-ary tree**

As the name implies, in a n-ary tree, each node can have an arbitrary number of children 
Are definitely harder to implement than binary trees
Also called non-binary tress

How to access the children of a tree
Provide access to the left most child and from that node, provide access to the next sibling to the right

**B trees**

The trees we have seen so far assume that the entire data structures is in the main memory of the machine
When the data grows, it has to be kept in the disk (at least part of it)


A B-tree of order m, is a m-ary tree with the following properties:
* Property #1 - If the root node is a non leaf node, then it must have a maximum of m branches, but not less than 2 children.
* Property #2 - All non leaf nodes(except the root) have between m/2 and m children.
* Property #3 - A non leaf node with n-1 keys must have n number of children 
* Property #4 - All nodes, except the root, must have at least [m/2]-1 keys and a maximum  of m-1 keys.
* Property #5 - All the key values within a node must be in ascending order.
* Property #6 - All the leaf nodes must be at same level.

A B-tree is always perfectly balanced 

Nodes are usually called pages

The purpose of a B-tree is to reduce tree depth, reducing the disk access.

Keep in mind that B-Tree grow upwards, from the root.

In summary, the insert involves:
* Search the key to insert in the tree. There will be a search path determined by the keys in the pages.
* If the key is not in the in tree, search path will end in a leave
* If the leaf is not full, the insertion is possible 
* If the leaf is full, split starts to happen.

Spliting a node involves:
* Separate the node in halves in the same level
* Mid key goes upward in the search path repeating the insertion process in the in the precedent node.
* The ascension of the mid key can propagate up to the root.

Delete Operation 

* Deletion is analogous to insertion but a little more complicated
* Must ensure that a node don't get too small during deletion (only root is allowed to have less than m/2 keys)
* There are 3 cases for deleting a key 


What is a B+ Tree

Advantages of a B+ Tree
* Records can be fetched in equal number of disk accesses.
* Height of the tree remains balanced and less as compare to B tree.
* We can access the data stored in a B+ tree sequentially as well as directly.
* Keys are used for indexing.
* Faster search queries as the data is stored only on the leaf nodes.

B Tree VS B Tree +

insertar tabla de comparación aqui 

https://www.javapoint.com/b-plus-tree

What is a B* Tree?

Is a variation of a B-Tree
* Every node except the root has at most m children
* Every node except for the root and the leaves, has at least(2m-1)/3 children
* The root has at least 2 and most2[(2m-2)/3] + 1 children 
* All leaves are on the same level
* A non leaf node with k children contains k-1 keys

Uses space more efficiently, but the insertion process is slower

**Expression Trees**

An important application of the binary trees are expression trees

An expression is a sequence of tokens(lexical components that follow a set of specific rules)

Think of a token as an operator or keyword in a programming language 

An expression tree is a binary tree with the following properties:
* Each leaf is an operand
* The root and internal nodes are nodes are operators
* Every subtree is a subexpression which its root is an operator

Mostly used in compilers to represent the programming language expressions in memory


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


**Kruskal**



 