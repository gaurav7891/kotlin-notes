# Classes and Objects

- Kotlin is both Object-Oriented and Functional language.
- Object stores data using properties (val and var) and perform operations with this data using functions.

```kotlin 
class Student {/*......*/} 
```
- Empty class declaration
```kotlin 
class Empty 
```

- A class in Kotlin can have primary and secondary constructor. Primary constructor is declared in class header like below

```kotlin 
class Student constructor (firstName:String, lastName:String) {/*....*/}
```
- One can omit the key `constructor` if there is no annotation and visibility modifiers.
  >Primary constructor initialises a class instance and its properties in the class header. The class header can't contain any runnable code.

  >initializer blocks provision has been given in the class body where one can write the runnable code.

- During the initialization of an instance, the initalizer blocks are executed in the same order as they appear in the class body.

```kotlin
class InitOrderDemo(name: String) {
    val firstProperty = "First property: $name".also(::println)
    
    init {
        println("First initializer block that prints $name")
    }
    
    val secondProperty = "Second property: ${name.length}".also(::println)
    
    init {
        println("Second initializer block that prints ${name.length}")
    }
}
````

#### Secondary constructors
- A class can also have secondary constructors. If the class has a primary constructor, each secondary constructor needs to delegate to primary constructor.
  
```kotlin
class Student(val firstName:String) {
    constructor(firstName:String, subjectName:String): this(firstName)
}
```
- The code in init block effectively becomes part of the primary constructor. Delegation to the primary constructor happens at the moment of access to the first statement of a secondary constructor, `so the code in init block and property initializers is executed before the body of the secondary constructor`.


#### Abstract class

- A class may be declared abstract along with some or all of its members. An abstract class dont need to annotate abstract classes or functions with `open`
  
```kotlin
abstract class Shape {
    abstract fun draw()
}
```

#### Companion objects
- If you need to write a function that can be called without having a class instance but that needs access to the internals of a class (such as a factory method), you can write it as a member of an object declaration inside that class.

- Even more specifically, if you declare a companion object inside your class, you can access its members using only the class name as a qualifier.