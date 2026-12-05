# Functions in Kotlin

Functions in Kotlin are declared using the `fun` keyword. Kotlin treats functions as first-class citizens, meaning they can be stored in variables, passed as arguments, and returned from other functions.

---

## 1. Basic Function Structure

```kotlin
fun add(a: Int, b: Int): Int {
    return a + b
}
```

- `fun`: Keyword to declare a function.
- `a: Int, b: Int`: Parameters must explicitly state their types.
- `: Int`: The return type of the function (placed after parameters).

### Functions with No Return Value (`Unit`)
If a function doesn't return any useful value, its return type is `Unit`. You can omit specifying `: Unit` as it is implicit.

```kotlin
fun greet(name: String) { // Return type ': Unit' is optional
    println("Hello, $name!")
}
```

---

## 2. Single-Expression Functions

When a function returns a single expression, you can remove the curly braces `{}` and specify the body after an `=` symbol.

```kotlin
// Standard version:
fun multiply(a: Int, b: Int): Int {
    return a * b
}

// Single-expression version:
fun multiply(a: Int, b: Int) = a * b
```
*(Notice Kotlin infers the return type as `Int` automatically here!)*

---

## 3. Default Arguments

In Kotlin, you can set default values for function parameters. This eliminates the need for creating multiple overloaded functions like in Java.

```kotlin
fun displayMessage(message: String, prefix: String = "INFO", count: Int = 1) {
    for (i in 1..count) {
        println("[$prefix] $message")
    }
}
```

### Calling with defaults:
```kotlin
displayMessage("Server started")             // Uses prefix="INFO", count=1
displayMessage("Database error", "ERROR")   // Uses prefix="ERROR", count=1
```

---

## 4. Named Arguments

When calling a function, you can explicitly specify the parameter names. This makes code much more readable, especially when functions have many parameters of the same type.

```kotlin
displayMessage(
    message = "User logged in",
    count = 3,
    prefix = "LOG"
)
```

> **Benefit:** You can pass arguments in any order when using named arguments!

---

## 5. Variable Arguments (`vararg`)

If you want a function to accept a variable number of arguments of the same type, mark the parameter with `vararg`.

```kotlin
fun printAll(vararg messages: String) {
    for (msg in messages) {
        println(msg)
    }
}

// Usage:
printAll("One", "Two", "Three")
```

### The Spread Operator (`*`)
If you already have an array and want to pass its elements to a `vararg` parameter, use the spread operator (`*`):

```kotlin
val items = arrayOf("A", "B", "C")
printAll(*items) // Unpacks the array into individual arguments
```

---

## 6. Top-Level Functions

In Kotlin, functions don't need to be wrapped inside a `class`. You can declare them directly inside a `.kt` file. These are called **Top-Level Functions**.

```kotlin
// File: StringUtils.kt
package com.example.utils

fun removeSpaces(text: String): String {
    return text.replace(" ", "")
}
```

You can import and call `removeSpaces()` directly anywhere in your project without instantiating any class!

---

## 💡 Quick Summary

- Functions use the `fun` keyword.
- Default arguments (`param: Type = defaultValue`) reduce the need for method overloading.
- Named arguments (`paramName = value`) improve readability and allow passing parameters in any order.
- Single-expression functions (`fun foo() = expression`) keep code concise.
- Use `vararg` when accepting a flexible number of parameters of the same type.
