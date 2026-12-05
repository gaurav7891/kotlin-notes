# Delegated Properties in Kotlin (`by lazy`, `observable`)

Property delegation transfers getter/setter logic of a property to an external helper object. Instead of implementing getters and setters manually for every property, you delegate them using the `by` keyword.

---

## 1. Syntax of Property Delegation

```kotlin
val/var propertyName: Type by DelegateObject()
```

---

## 2. Standard Built-in Delegates

### A. `by lazy` – Lazy Initialization
Initialization of the property is deferred until it is **first accessed**. Once computed, the result is cached and returned on subsequent calls.

```kotlin
val heavyDatabase: Database by lazy {
    println("Initializing Database connection...") // Executed only once on first read!
    Database.connect()
}

fun main() {
    println("App Started")
    // Database is NOT initialized yet!
    
    heavyDatabase.query() // Prints: "Initializing Database connection..." then queries
    heavyDatabase.query() // Directly uses cached connection (no init log!)
}
```

> **Note:** By default, `by lazy` is thread-safe (`LazyThreadSafetyMode.SYNCHRONIZED`).

---

## 3. `Delegates.observable()` – Reaction to Value Changes

Triggers a callback whenever the property's value changes.

```kotlin
import kotlin.properties.Delegates

var score: Int by Delegates.observable(0) { property, oldValue, newValue ->
    println("Score changed from $oldValue to $newValue")
}

fun main() {
    score = 10 // Prints: Score changed from 0 to 10
    score = 25 // Prints: Score changed from 10 to 25
}
```

---

## 4. `Delegates.vetoable()` – Intercepting & Rejecting Changes

Similar to `observable`, but lets you decide whether to **allow or reject** the new value based on a boolean condition.

```kotlin
import kotlin.properties.Delegates

var age: Int by Delegates.vetoable(18) { property, oldValue, newValue ->
    newValue >= 18 // Only allow update if new age is >= 18
}

fun main() {
    age = 20
    println(age) // 20 (Approved)

    age = 15 // Rejected!
    println(age) // Still 20!
}
```

---

## 5. Storing Properties in a Map (`by map`)

Useful when parsing JSON or dynamic data structures:

```kotlin
class UserProfile(val map: Map<String, Any?>) {
    val name: String by map
    val age: Int     by map
}

val user = UserProfile(mapOf(
    "name" to "Gary",
    "age" to 25
))

println(user.name) // Reads map["name"] -> "Gary"
println(user.age)  // Reads map["age"] -> 25
```

---

## 💡 Summary

- Use `by lazy` for expensive-to-create read-only properties (`val`).
- Use `Delegates.observable` to observe value mutations (great for UI updates / logging).
- Use `Delegates.vetoable` to validate property updates before accepting them.
- Use `by map` when mapping key-value objects directly to class properties.
