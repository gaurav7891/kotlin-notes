# Control Flow in Kotlin

Control flow in Kotlin includes conditional branches (`if`, `when`) and loops (`for`, `while`). One of Kotlin's best features is that `if` and `when` can be used as **expressions** that return values, reducing boilerplate code.

---

## 1. `if` as an Expression

In traditional languages, `if` is a statement (it executes a block of code). In Kotlin, `if` can also be an **expression**, meaning it can return a result directly.

### Traditional `if-else` (Statement):
```kotlin
val a = 10
val b = 20
var max: Int

if (a > b) {
    max = a
} else {
    max = b
}
```

### Kotlin `if` as an Expression:
```kotlin
val a = 10
val b = 20

// The result of the if expression is directly assigned to max
val max = if (a > b) a else b
```

> **Note:** If an `if` block has multiple lines, the **last expression** in the block is returned as the value.

```kotlin
val max = if (a > b) {
    println("a is greater")
    a // Returned value
} else {
    println("b is greater")
    b // Returned value
}
```

---

## 2. `when` Expression (Kotlin's Supercharged `switch`)

The `when` construct replaces the traditional `switch` statement found in Java/C++. It is far more flexible and expressive.

### Basic Usage:
```kotlin
val statusCode = 200

when (statusCode) {
    200 -> println("Success")
    404 -> println("Not Found")
    500 -> println("Server Error")
    else -> println("Unknown Status") // Replaces Java's 'default'
}
```

### Using `when` as an Expression:
```kotlin
val message = when (statusCode) {
    200 -> "OK"
    404 -> "Resource not found"
    500 -> "Internal server error"
    else -> "Unexpected error"
}
```

### Combining Multiple Branch Conditions:
```kotlin
when (statusCode) {
    200, 201, 204 -> println("Success response")
    400, 401, 403, 404 -> println("Client error")
    else -> println("Other")
}
```

### Checking Types with `is`:
Kotlin automatically smart-casts the variable inside the branch!

```kotlin
fun describe(obj: Any): String = when (obj) {
    is Int -> "It's an Integer of value $obj"
    is String -> "It's a String with length ${obj.length}" // Smart cast to String!
    is Boolean -> "It's a Boolean: $obj"
    else -> "Unknown type"
}
```

### Checking Ranges with `in`:
```kotlin
val score = 85

val grade = when (score) {
    in 90..100 -> "A"
    in 80..89  -> "B"
    in 70..79  -> "C"
    else       -> "F"
}
```

### Using `when` Without an Argument:
When used without an argument, `when` acts as a clean replacement for a long `if-else if` chain:

```kotlin
val number = 15

when {
    number % 3 == 0 && number % 5 == 0 -> println("FizzBuzz")
    number % 3 == 0 -> println("Fizz")
    number % 5 == 0 -> println("Buzz")
    else -> println(number)
}
```

---

## 3. Loops in Kotlin

### A. `for` Loops & Ranges
Kotlin's `for` loop iterates over anything that provides an iterator (ranges, collections, arrays).

#### Iterating Over Ranges:
```kotlin
// 1 to 5 inclusive (1, 2, 3, 4, 5)
for (i in 1..5) {
    print("$i ")
}

// 1 to 4 exclusive of upper bound (1, 2, 3, 4)
for (i in 1 until 5) {
    print("$i ")
}

// Countdown from 5 to 1 (5, 4, 3, 2, 1)
for (i in 5 downTo 1) {
    print("$i ")
}

// Custom step size (1, 3, 5, 7, 9)
for (i in 1..10 step 2) {
    print("$i ")
}
```

#### Iterating Over Collections:
```kotlin
val items = listOf("Apple", "Banana", "Cherry")

// Element iteration
for (item in items) {
    println(item)
}

// Iterating with index
for ((index, value) in items.withIndex()) {
    println("Item at $index is $value")
}
```

### B. `while` and `do-while` Loops
Standard behavior similar to other programming languages:

```kotlin
var x = 5
while (x > 0) {
    println(x)
    x--
}

var y = 0
do {
    println("Runs at least once")
    y++
} while (y < 0)
```

---

## 💡 Quick Recap

- `if` and `when` can return values directly as **expressions**.
- When `when` is used as an expression, the `else` branch is **mandatory** (unless checking exhaustively over sealed classes/enums).
- Use `until` when working with array bounds (e.g. `0 until list.size`).
- `step` and `downTo` make range loops flexible without ugly manual math.
