# Data Classes & Destructuring in Kotlin

We often write classes whose main purpose is just to hold data or state (like DTOs, API models, or UI states). In Java, this required writing getters, setters, `equals()`, `hashCode()`, and `toString()` manually.

In Kotlin, you just mark the class with the `data` keyword!

---

## 1. What is a Data Class?

A `data class` automatically generates standard utility methods based on the properties declared in the primary constructor.

```kotlin
data class User(val id: Int, val name: String, val email: String)
```

With just this single line of code, Kotlin automatically generates:
1. `equals()` and `hashCode()` – compares properties by value instead of object memory reference.
2. `toString()` – returns a readable representation like `User(id=1, name=Gary, email=gary@example.com)`.
3. `copy()` – creates a clone with modified properties.
4. `componentN()` functions – enables destructuring declarations.

---

## 2. Standard vs Data Class Comparison

```kotlin
class RegularUser(val name: String)
data class DataUser(val name: String)

fun main() {
    val u1 = RegularUser("Gary")
    val u2 = RegularUser("Gary")
    println(u1 == u2) // ❌ false (Compares memory references)
    println(u1)       // Prints: RegularUser@6d06d69c

    val d1 = DataUser("Gary")
    val d2 = DataUser("Gary")
    println(d1 == d2) // ✅ true (Compares property values!)
    println(d1)       // Prints: DataUser(name=Gary)
}
```

---

## 3. The `copy()` Method

Data classes are often used with immutable properties (`val`). If you want to modify a data object, you don't mutate it; instead, you create a new instance with updated fields using `copy()`.

```kotlin
data class Profile(val username: String, val age: Int, val city: String)

val user1 = Profile(username = "alex", age = 25, city = "London")

// Create a new user with age updated to 26, keeping username and city the same
val user2 = user1.copy(age = 26)

println(user1) // Profile(username=alex, age=25, city=London)
println(user2) // Profile(username=alex, age=26, city=London)
```

> **Why is `copy()` great?** It makes updating state in architectures like MVI / Redux clean and predictable.

---

## 4. Destructuring Declarations

Data classes generate `component1()`, `component2()`, ..., `componentN()` functions matching the order of properties declared in the primary constructor.

This lets you unpack an object directly into separate variables:

```kotlin
data class Point(val x: Int, val y: Int)

val point = Point(10, 20)

// Destructuring unpacks point.x into x, and point.y into y
val (x, y) = point

println("X: $x, Y: $y") // Prints: X: 10, Y: 20
```

### Skipping Unneeded Components (`_`):
If you don't need a specific property during destructuring, use an underscore `_` to skip it:

```kotlin
data class Person(val name: String, val age: Int, val country: String)

val person = Person("Sarah", 28, "Canada")
val (name, _, country) = person // Skips age

println("$name from $country")
```

---

## 5. Rules & Requirements for Data Classes

To ensure data classes work as expected, Kotlin imposes a few rules:

1. **Primary Constructor Required:** Must have at least one parameter in its primary constructor.
2. **Parameters must be `val` or `var`:** All primary constructor parameters must be explicitly marked as `val` or `var`.
3. **Cannot be `open`, `abstract`, or `sealed`:** Data classes cannot be extended by other classes.
4. **Only Primary Constructor Properties are used:** Properties declared *inside the class body* (outside the constructor) are **not** included in the generated `equals()`, `hashCode()`, or `toString()`.

```kotlin
data class Employee(val name: String) {
    var salary: Double = 0.0 // ⚠️ Excluded from equals(), hashCode(), and toString()
}
```

---

## 💡 Summary

- Use `data class` whenever a class exists primarily to store data.
- Generates value-based equality (`equals`), readable logs (`toString`), and cloning (`copy`).
- Enables destructuring: `val (id, name) = user`.
- Combine with `val` properties for clean, immutable data modeling.
