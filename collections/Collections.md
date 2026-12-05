# Collections in Kotlin

Kotlin separates collections into **Read-Only (Immutable)** and **Mutable** interfaces. This separation prevents accidental modification of data and encourages safe, predictable code.

---

## 1. Read-Only vs Mutable Collections

| Collection Type | Read-Only (Immutable) | Mutable (Read/Write) |
| :--- | :--- | :--- |
| **List** (Ordered) | `listOf("A", "B")` | `mutableListOf("A", "B")` |
| **Set** (Unique items) | `setOf(1, 2, 3)` | `mutableSetOf(1, 2, 3)` |
| **Map** (Key-Value) | `mapOf("key" to "val")` | `mutableMapOf("key" to "val")` |

```kotlin
// Read-only list
val names = listOf("Gary", "Alex")
// names.add("John") // ❌ Compiler Error: No add method!

// Mutable list
val mutableNames = mutableListOf("Gary", "Alex")
mutableNames.add("John") // ✅ Allowed
```

---

## 2. Essential Collection Transformations

Kotlin provides a rich set of functional extension methods to operate on collections seamlessly.

### A. `map` – Transform elements
Applies a transformation function to every element and returns a new list of transformed items.

```kotlin
val numbers = listOf(1, 2, 3, 4)
val doubled = numbers.map { it * 2 } 
// Result: [2, 4, 6, 8]
```

### B. `filter` – Select matching elements
Returns only the elements that satisfy a given boolean condition.

```kotlin
val numbers = listOf(1, 2, 3, 4, 5, 6)
val evens = numbers.filter { it % 2 == 0 } 
// Result: [2, 4, 6]
```

### C. `flatMap` – Transform and Flatten
Transforms each element into a collection, then flattens all returned collections into a single single-level list.

```kotlin
val orders = listOf(
    listOf("Laptop", "Mouse"),
    listOf("Keyboard", "Monitor")
)

val allItems = orders.flatMap { it } 
// Result: ["Laptop", "Mouse", "Keyboard", "Monitor"]
```

### D. `groupBy` – Group elements by key
Groups elements into a `Map` based on a key derived from each element.

```kotlin
val names = listOf("Alice", "Bob", "Anna", "Charlie")
val grouped = names.groupBy { it.first() } 
// Result: { 'A': ["Alice", "Anna"], 'B': ["Bob"], 'C': ["Charlie"] }
```

### E. `associateBy` – Map elements by key
Creates a `Map` where each element becomes a value mapped to a specific key (useful for indexing data by ID).

```kotlin
data class User(val id: Int, val name: String)

val users = listOf(User(101, "Gary"), User(102, "Alex"))
val userMap = users.associateBy { it.id } 
// Result: { 101: User(101, "Gary"), 102: User(102, "Alex") }
```

---

## 3. Finding Elements

```kotlin
val numbers = listOf(10, 20, 30, 40)

val firstEven = numbers.firstOrNull { it % 2 == 0 } // Returns 10 (or null if none found)
val lastItem = numbers.last()                      // Returns 40

val exists = numbers.any { it > 25 }               // Returns true
val allBig = numbers.all { it > 5 }                // Returns true
```

---

## 💡 Summary

- Always prefer read-only collections (`listOf`, `mapOf`) unless you explicitly need to add/remove items.
- Use `map` to transform items, `filter` to pick matching items, `flatMap` to flatten nested lists.
- Use `associateBy` to index lists into maps (e.g., list of users -> `Map<Id, User>`).
