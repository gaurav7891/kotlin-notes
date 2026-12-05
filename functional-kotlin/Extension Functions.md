# Extension Functions & Properties in Kotlin

Kotlin gives you the ability to extend a class with new functionality without having to inherit from the class or use design patterns like Decorator. These are called **Extension Functions** and **Extension Properties**.

---

## 1. What is an Extension Function?

An extension function is a member function that can be called on an instance of a class as if it were defined inside that class, even if you don't own the source code of that class (e.g. `String`, `List`, `Context`).

### Syntax:
```kotlin
fun ReceiverClass.functionName(params): ReturnType {
    // Inside here, 'this' refers to the Receiver object instance
}
```

### Example:
```kotlin
// Adding an extension function to String
fun String.removeFirstAndLastChar(): String {
    return this.substring(1, this.length - 1)
}

fun main() {
    val text = "Kotlin"
    val formatted = text.removeFirstAndLastChar()
    println(formatted) // Prints: otli
}
```

---

## 2. Real-World Android Example

Extension functions make Android development much cleaner:

```kotlin
// View extensions
fun View.show() {
    this.visibility = View.VISIBLE
}

fun View.hide() {
    this.visibility = View.GONE
}

// Usage in Activity/Fragment:
binding.progressBar.show()
binding.errorText.hide()
```

---

## 3. Extension Properties

You can also define extension properties. Since extension properties don't actually insert fields into existing classes, they **cannot hold state** and must use explicit custom getters:

```kotlin
val String.isEmailValid: Boolean
    get() = this.contains("@") && this.endsWith(".com")

fun main() {
    val email = "test@example.com"
    println(email.isEmailValid) // Prints: true
}
```

---

## 4. Key Behaviors to Keep in Mind

### A. Extensions are Dispatched Statically
Extension functions **do not actually modify** the class they extend. They are compiled down to standard static utility methods.

```kotlin
open class Shape
class Rectangle : Shape()

fun Shape.getName() = "Shape"
fun Rectangle.getName() = "Rectangle"

fun printName(s: Shape) {
    println(s.getName()) // Called based on declared type 'Shape', NOT runtime type!
}

fun main() {
    printName(Rectangle()) // Prints: Shape
}
```

### B. Member Functions Win Over Extensions
If a class has a member function and an extension function with the **exact same signature**, the **member function always wins**:

```kotlin
class Person {
    fun greet() = println("Member greet")
}

fun Person.greet() = println("Extension greet")

fun main() {
    Person().greet() // Prints: Member greet
}
```

---

## 💡 Summary

- Extension functions let you cleanly add utility methods to existing types (like `String.toCamelCase()`).
- `this` inside an extension refers to the object calling the function (Receiver).
- Extensions are resolved statically at compile time based on the declared reference type.
- Member functions take precedence over extension functions if signatures match.
