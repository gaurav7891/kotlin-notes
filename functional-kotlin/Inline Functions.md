# Inline Functions in Kotlin (`inline`, `noinline`, `crossinline`)

In Kotlin, higher-order functions (functions that accept lambdas) are very useful. However, using lambdas imposes performance overhead at runtime on the JVM because every lambda is compiled into an anonymous class object behind the scenes.

`inline` functions fix this performance overhead!

---

## 1. What does `inline` do?

When you mark a function as `inline`, the Kotlin compiler copies the function's bytecode (and the bytecode of any passed lambda) directly to the site where the function is called, rather than allocating a new object instance for the lambda.

### Without `inline`:
```kotlin
fun repeatTask(times: Int, action: () -> Unit) {
    for (i in 1..times) {
        action()
    }
}
```
*Behind the scenes:* Every time `repeatTask` is called with a lambda, a new `Function0` object is created in memory heap.

### With `inline`:
```kotlin
inline fun repeatTask(times: Int, action: () -> Unit) {
    for (i in 1..times) {
        action()
    }
}
```
*Behind the scenes:* No `Function` objects are created. The loop and action code are pasted directly into the call site!

---

## 2. When to use `inline`?

- **DO use `inline`** on higher-order functions (functions taking lambdas as parameters).
- **DON'T use `inline`** on regular functions without lambda parameters (the compiler will warn you, as it offers no performance gain and increases code size).

---

## 3. `noinline` Modifier

If an `inline` function accepts **multiple lambdas** as arguments, but you don't want all of them to be inlined (e.g. you want to pass one lambda to another function or store it in a variable), mark that specific parameter with `noinline`:

```kotlin
inline fun executeTasks(
    inlineTask: () -> Unit,
    noinline deferredTask: () -> Unit // Will NOT be inlined
) {
    inlineTask()
    saveForLater(deferredTask) // Can be passed around like a normal object
}
```

---

## 4. `crossinline` Modifier

Normally, lambdas inside an `inline` function allow **non-local returns** (you can use `return` inside the lambda to exit the calling function).

However, if the lambda is executed inside an execution context (like an asynchronous callback, thread, or runnable), a non-local `return` is not allowed. Mark the parameter with `crossinline` to forbid non-local returns:

```kotlin
inline fun runOnThread(crossinline body: () -> Unit) {
    val thread = Thread {
        body() // Executed inside another object context
    }
    thread.start()
}
```

If someone tries to call `return` inside `runOnThread { return }`, the compiler will give an error, preventing unexpected runtime crashes.

---

## 💡 Summary

- `inline`: Replaces function and lambda calls directly with bytecode at the call site, avoiding memory allocations for lambda objects.
- `noinline`: Excludes a specific lambda parameter from being inlined when other lambdas are inlined.
- `crossinline`: Disallows non-local `return` statements inside a lambda when it is executed inside a nested context.
