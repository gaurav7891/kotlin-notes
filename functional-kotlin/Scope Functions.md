# Scope Functions in Kotlin (`let`, `run`, `with`, `apply`, `also`)

Kotlin provides 5 standard scope functions: `let`, `run`, `with`, `apply`, and `also`. Their main purpose is to execute a block of code within the context of an object.

---

## 📌 Summary Comparison Table

| Function | Context Object | Return Value | Main Use Case |
| :--- | :--- | :--- | :--- |
| `let` | `it` | Lambda result | Null-checks and transformation |
| `apply` | `this` | Context object | Object configuration / initialization |
| `also` | `it` | Context object | Side effects (logging, validation) |
| `run` | `this` | Lambda result | Object setup + computing a result |
| `with` | `this` | Lambda result | Grouping function calls on an object |

---

## 1. `let` – Null-checks & Transformations

- **Context Object:** Referred to as `it`
- **Returns:** Result of the lambda expression

`let` is most commonly combined with the safe call operator `?.` to run code only when an object is **not null**.

```kotlin
val name: String? = "Gary"

name?.let {
    println("Name length is ${it.length}") // Executes only if name != null
}
```

It is also used to transform an object:
```kotlin
val numbers = listOf("one", "two", "three")
val lengthOfFirst = numbers.first().let { it.length } // Returns Int (3)
```

---

## 2. `apply` – Object Builder & Configuration

- **Context Object:** Referred to as `this` (can omit `this.`)
- **Returns:** The context object itself!

`apply` is ideal when configuring fields on a newly created object.

```kotlin
class Person {
    var name: String = ""
    var age: Int = 0
    var city: String = ""
}

// Configures and returns the Person instance
val person = Person().apply {
    name = "Alex" // equivalent to this.name = "Alex"
    age = 30
    city = "New York"
}
```

---

## 3. `also` – Side Effects & Logging

- **Context Object:** Referred to as `it`
- **Returns:** The context object itself!

`also` is great for performing side actions (like logging, debugging, or validation) without modifying or returning a different value in a call chain.

```kotlin
val numbers = mutableListOf(1, 2, 3)

val result = numbers
    .also { println("Original list: $it") } // Side effect (Logging)
    .add(4)
```

---

## 4. `run` – Setup & Compute Result

- **Context Object:** Referred to as `this`
- **Returns:** Result of the lambda expression

`run` is a combination of `let` and `apply`. It exposes `this` for easy field access, but returns the calculation result instead of the object.

```kotlin
val result = Person().run {
    name = "Gary"
    age = 25
    "User $name is $age years old" // Returns String
}
```

---

## 5. `with` – Grouping Function Calls

- **Context Object:** Referred to as `this`
- **Returns:** Result of the lambda expression
- **Note:** `with` is NOT an extension function (it takes the object as an argument: `with(obj) { ... }`).

```kotlin
val person = Person().apply { name = "Gary"; age = 25 }

with(person) {
    println("Name: $name")
    println("Age: $age")
}
```

---

## 💡 How to choose the right scope function?

- **Configuring object properties?** 👉 Use `apply`
- **Executing a null-check safe block?** 👉 Use `let`
- **Adding logging / print statements in a call chain?** 👉 Use `also`
- **Calculating a value using an object's properties?** 👉 Use `run`
- **Calling multiple methods on an existing object?** 👉 Use `with`
