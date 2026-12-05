# Lambdas & Higher-Order Functions in Kotlin

In Kotlin, functions are **first-class citizens**. You can store functions in variables, pass them as arguments to other functions, and return them from functions.

---

## 1. What is a Lambda Expression?

A **lambda expression** (or simply "lambda") is an anonymous function—a block of code that is not bound to an identifier and can be treated as a value.

### Lambda Syntax:
```kotlin
{ parameter1: Type, parameter2: Type -> body }
```

### Examples:
```kotlin
// Simple lambda assigned to a variable
val sum = { a: Int, b: Int -> a + b }

// Calling the lambda:
val result = sum(5, 10) // Returns 15
```

---

## 2. Implicit Parameter Name: `it`

When a lambda expression has only **one parameter**, Kotlin allows you to omit declaring the parameter explicitly. Kotlin provides an implicit single parameter named `it`.

```kotlin
// Explicit parameter:
val double = { num: Int -> num * 2 }

// Using implicit 'it':
val numbers = listOf(1, 2, 3, 4)
val doubledNumbers = numbers.map { it * 2 } 
// Output: [2, 4, 6, 8]
```

---

## 3. Higher-Order Functions

A **Higher-Order Function** is simply a function that does at least one of the following:
1. Takes one or more functions as **parameters**.
2. **Returns** a function.

### Example 1: Function taking a Function as Parameter
```kotlin
// Higher-order function
fun calculateAndPrint(a: Int, b: Int, operation: (Int, Int) -> Int) {
    val result = operation(a, b)
    println("Result: $result")
}

// Usage:
calculateAndPrint(10, 5, { x, y -> x + y }) // Output: Result: 15
calculateAndPrint(10, 5, { x, y -> x * y }) // Output: Result: 50
```

---

## 4. Trailing Lambda Syntax

If the **last parameter** of a function is a function type (a lambda), Kotlin lets you move the lambda block **outside the function parentheses `()`**.

```kotlin
// Instead of this:
calculateAndPrint(10, 5, { x, y -> x - y })

// You can write this (Trailing Lambda Syntax):
calculateAndPrint(10, 5) { x, y ->
    x - y
}
```

If the function takes **only** a single lambda parameter, you can omit the parentheses `()` entirely!

```kotlin
fun runTask(task: () -> Unit) {
    task()
}

// Clean syntax without parentheses:
runTask {
    println("Task executed!")
}
```

---

## 5. Function Types

To specify that a variable or parameter holds a function, you write its **Function Type**:

- `() -> Unit` : Function with no parameters, returns nothing.
- `(Int, Int) -> Int` : Function taking two `Int`s, returning an `Int`.
- `(String) -> Boolean` : Function taking a `String`, returning a `Boolean`.
- `((Int) -> Unit)?` : A **nullable** function reference.

---

## 💡 Summary Cheat Sheet

- **Lambda**: `{ x, y -> x + y }`
- **`it`**: Implicit single parameter name for single-arg lambdas (`list.filter { it > 5 }`).
- **Trailing Lambda**: If the last parameter is a function, place `{ }` outside `()`.
- **Higher-Order Function**: A function that accepts or returns another function.
