# Variables & Null Safety in Kotlin

In Kotlin, variable declarations and null handling are designed to prevent the infamous `NullPointerException` (NPE) right at compile-time.

---

## 1. Variables: `val` vs `var`

### What is the difference?
- `val` (Value): **Read-only** variable. Once assigned, you cannot change its value. Think of it like `final` in Java or `const` in JavaScript.
- `var` (Variable): **Mutable** variable. You can reassign its value later.

```kotlin
val name = "Gary"
// name = "Alex" // ❌ Compiler Error: Val cannot be reassigned

var count = 1
count = 2 // ✅ Allowed
```

> **Rule of thumb:** Always prefer `val` by default. Only switch to `var` if you know the value needs to change later in your code. This makes your code safer and easier to reason about.

---

## 2. Type Inference

Kotlin is statically typed, but you don't always need to explicitly declare the type. The compiler figures it out from the assigned value.

```kotlin
val title = "Kotlin Notes" // Compiler knows this is a String
val age = 25              // Compiler knows this is an Int
val price: Double = 19.99 // Explicit type declaration (optional here)
```

---

## 3. Null Safety: Non-Nullable vs Nullable Types

In many languages (like Java), any variable can hold `null`, which often leads to crashes when calling methods on a `null` reference.

In Kotlin, **types are non-nullable by default**.

```kotlin
var user: String = "John"
// user = null // ❌ Compiler Error: Null can not be a value of a non-null type String
```

### Making a variable Nullable (`?`)
To allow a variable to hold `null`, add a question mark `?` after the type:

```kotlin
var user: String? = "John"
user = null // ✅ Allowed!
```

---

## 4. How to Safely Work with Nullable Variables

When a variable can be `null`, Kotlin forces you to handle that possibility safely before calling any methods on it.

### A. Safe Call Operator (`?.`)
Executes the call only if the variable is not `null`. If it is `null`, it simply returns `null` without crashing.

```kotlin
val name: String? = null

// Returns null instead of crashing with NullPointerException
val length = name?.length 
println(length) // Prints: null
```

You can chain safe calls together:
```kotlin
val streetName = user?.address?.street?.name
```

### B. Elvis Operator (`?:`)
Provides a fallback / default value when an expression evaluates to `null`.

Think of it as: *"If the value on the left is null, use the default value on the right."*

```kotlin
val name: String? = null

// If name is null, default to "Guest"
val displayName = name ?: "Guest"
println(displayName) // Prints: Guest
```

You can also use `return` or `throw` on the right side of Elvis:
```kotlin
fun printUsername(user: User?) {
    val username = user?.name ?: return // Exit function early if user or name is null
    println("Hello, $username")
}
```

### C. Safe Cast (`as?`)
Tries to cast an object to a specific type. If the cast fails, it returns `null` instead of throwing a `ClassCastException`.

```kotlin
val obj: Any = "Hello"
val str: String? = obj as? String  // Casts successfully to "Hello"
val num: Int? = obj as? Int        // Fails safely and returns null
```

### D. Non-Null Assertion Operator (`!!`)
Converts any value to a non-nullable type and tells the compiler: *"Trust me, this will never be null!"*

```kotlin
val name: String? = "Gary"
val length = name!!.length // Works, but risky!
```

> **Warning:** If `name` turns out to be `null` at runtime, `!!` will throw a `NullPointerException`. Avoid using `!!` unless you are 100% sure or in unit tests.

---

## 💡 Summary Cheat Sheet

| Operator | Name | Purpose | Example |
| :--- | :--- | :--- | :--- |
| `?` | Nullable Type | Allows variable to hold `null` | `val x: String?` |
| `?.` | Safe Call | Calls property/method only if not null | `x?.length` |
| `?:` | Elvis Operator | Fallback default value if null | `x ?: "Default"` |
| `as?` | Safe Cast | Casts or returns null if cast fails | `x as? Int` |
| `!!` | Non-null Assertion | Forces non-null (throws NPE if null) | `x!!.length` |
