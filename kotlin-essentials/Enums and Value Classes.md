# Enums & Value Classes in Kotlin

Kotlin provides specialized types to represent finite sets of constants (`enum class`) and light-weight wrappers around single primitive types without memory overhead (`value class`).

---

## 1. Enum Classes (`enum class`)

An `enum class` is used to represent a fixed set of named constants or states.

### Basic Enum:
```kotlin
enum class Direction {
    NORTH, SOUTH, EAST, WEST
}

val dir = Direction.NORTH
```

### Enums with Properties & Methods:
Enum constants can hold custom properties and methods, just like full classes:

```kotlin
enum class CreditCardType(val minLength: Int, val maxLength: Int) {
    VISA(13, 16),
    MASTERCARD(16, 16),
    AMEX(15, 15); // Note: Semicolon required if defining functions/properties below

    fun isLengthValid(number: String): Boolean {
        return number.length in minLength..maxLength
    }
}

// Usage:
val card = CreditCardType.AMEX
println(card.minLength) // 15
println(card.isLengthValid("123456789012345")) // true
```

### Exhaustive `when` Checks with Enums:
When using `when` with an enum, the compiler ensures all enum cases are handled:

```kotlin
fun getSymbol(dir: Direction): String = when (dir) {
    Direction.NORTH -> "⬆️"
    Direction.SOUTH -> "⬇️"
    Direction.EAST  -> "➡️"
    Direction.WEST  -> "⬅️"
    // No 'else' branch needed because all possibilities are covered!
}
```

---

## 2. Value Classes / Inline Classes (`value class`)

### What Problem Do Value Classes Solve?
Imagine you are building a system dealing with monetary amounts or user IDs:

```kotlin
fun processPayment(userId: Int, amountInCents: Int) { ... }

val userId = 101
val amount = 500

processPayment(amount, userId) // 🐛 Bug! Swapped parameters, but Kotlin compiler allows it because both are Int!
```

To fix this, we could wrap `userId` and `amount` in custom classes: `class UserId(val id: Int)`. But creating thousands of wrapper object instances creates unnecessary **garbage collection and memory overhead**.

`value class` solves this! It gives you **type safety at compile-time** with **zero runtime overhead** (it compiles down to primitive types).

---

## 3. Defining a `value class`

Use the `@JvmInline` annotation (on JVM target) along with the `value class` modifier:

```kotlin
@JvmInline
value class UserId(val id: Int)

@JvmInline
value class AmountInCents(val cents: Int)
```

Now updated function signature:
```kotlin
fun processPayment(userId: UserId, amount: AmountInCents) { ... }

val user = UserId(101)
val amount = AmountInCents(500)

// processPayment(amount, user) 
// ❌ Compiler Error! Prevents accidental parameter swapping!

processPayment(user, amount) // ✅ Type-safe!
```

### How it works under the hood:
At compile-time, Kotlin treats `UserId` as a distinct type. At runtime on the JVM, Kotlin unboxes `UserId` directly into a raw primitive `int`. No extra objects are allocated on the heap!

---

## 4. Enum Class vs Value Class vs Sealed Class

| Feature | `enum class` | `value class` | `sealed class` |
| :--- | :--- | :--- | :--- |
| **Purpose** | Represent a fixed list of predefined constant choices | Wrap a single value for type safety without performance loss | Represent restricted class hierarchy where subtypes hold unique data |
| **Instances** | Singletons created at startup | Inlined to underlying primitive at runtime | Subclasses instantiated as needed |
| **Data Payload** | All enum values share the same property definitions | Exactly ONE property | Subclasses can have different properties |

---

## 💡 Summary

- Use `enum class` for fixed constant options (like `OrderStatus`, `UserRole`).
- Use `@JvmInline value class` to wrap single primitive values (like `UserId`, `Email`, `Meter`) for strict type safety without heap allocation cost.
