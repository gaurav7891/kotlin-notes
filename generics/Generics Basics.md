# Generics Basics & Constraints in Kotlin

Generics allow classes, interfaces, and functions to accept types as parameters. This enables code reuse while maintaining strong type safety compile-time checks.

---

## 1. Generic Classes & Functions

### Generic Class:
```kotlin
class Box<T>(val content: T)

val intBox = Box<Int>(100)
val stringBox = Box<String>("Kotlin")
```

### Generic Function:
```kotlin
fun <T> printElement(element: T) {
    println("Element: $element")
}

printElement(42)       // Type inferred as Int
printElement("Hello")  // Type inferred as String
```

---

## 2. Generic Type Constraints (Upper Bounds)

By default, the type parameter `<T>` can be replaced by any type (it defaults to `<T : Any?>`). 

If you want to restrict the allowed types for `T`, specify an **Upper Bound**:

```kotlin
// Restrict T to only Number or its subclasses (Int, Double, Float, Long, etc.)
fun <T : Number> sum(a: T, b: T): Double {
    return a.toDouble() + b.toDouble()
}

sum(10, 20)        // ✅ Allowed (Int is a Number)
sum(5.5, 4.5)      // ✅ Allowed (Double is a Number)
// sum("A", "B")   // ❌ Compiler Error: String is not a subtype of Number!
```

---

## 3. Multiple Constraints (`where` Clause)

Sometimes a generic parameter needs to satisfy **more than one constraint** (e.g., must be a `CharSequence` AND implement `Comparable`).

In Kotlin, use the `where` clause for multiple upper bounds:

```kotlin
fun <T> process(item: T) 
        where T : CharSequence, 
              T : Comparable<T> {
    if (item.length > 5) {
        println(item)
    }
}
```

---

## 💡 Summary

- Use `<T>` to declare generic classes or functions.
- Limit type parameters using upper bounds: `<T : Comparable<T>>`.
- Use the `where` clause when a generic parameter must extend/implement multiple bounds.
