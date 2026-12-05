# Reified Type Parameters in Kotlin

Due to **Type Erasure** on the JVM, generic type information (`<T>`) is erased at compile time and is not available at runtime.

`reified` type parameters, combined with `inline` functions, allow you to access the actual type `T` at runtime!

---

## 1. The Problem: Type Erasure

Normally, you cannot check type `T` or perform reflection operations like `T::class` inside a generic function:

```kotlin
fun <T> checkType(item: Any) {
    // if (item is T) { } // ❌ Compiler Error: Cannot check for instance of erased type: T
    // println(T::class)  // ❌ Compiler Error: Cannot access T::class directly
}
```

In Java, the workaround was passing `Class<T>` explicitly:
```kotlin
fun <T> checkType(item: Any, clazz: Class<T>) {
    if (clazz.isInstance(item)) { ... }
}
```

---

## 2. The Solution: `inline` + `reified`

Marking a function as `inline` combined with a `reified` parameter preserves type information at runtime because the compiler inlines the function body directly into the call site!

```kotlin
// Mark function as inline, and parameter as reified T
inline fun <reified T> checkType(item: Any): Boolean {
    return item is T // ✅ Valid! Compiler knows exact type of T at call site
}

fun main() {
    println(checkType<String>("Hello")) // true
    println(checkType<Int>("Hello"))    // false
}
```

---

## 3. Real-World Android Example: Starting Activities

Without `reified`:
```kotlin
fun <T : Activity> Context.startActivity(clazz: Class<T>) {
    val intent = Intent(this, clazz)
    startActivity(intent)
}

// Usage:
context.startActivity(ProfileActivity::class.java)
```

With `reified`:
```kotlin
inline fun <reified T : Activity> Context.startActivity() {
    val intent = Intent(this, T::class.java)
    startActivity(intent)
}

// Clean Usage:
context.startActivity<ProfileActivity>()
```

---

## 4. Filtering Lists by Type with `filterIsInstance`

Kotlin's standard library uses `reified` for functions like `filterIsInstance`:

```kotlin
val mixedList: List<Any> = listOf("Kotlin", 10, "Android", 42, true)

val strings: List<String> = mixedList.filterIsInstance<String>()
// Result: ["Kotlin", "Android"]
```

---

## 💡 Summary

- JVM erases generic type parameters at runtime by default.
- `inline fun <reified T>` retains type `T` at runtime.
- Allows using `is T`, `as T`, and `T::class.java` without passing class references manually.
- Can only be used on `inline` functions!
