# Coroutine Dispatchers & Exception Handling

Managing which thread executes a coroutine (`Dispatchers`) and properly handling crashes (`Exception Handling`) are essential for building responsive applications.

---

## 1. Coroutine Dispatchers

Dispatchers determine which thread or thread pool the coroutine will run on.

| Dispatcher | Thread Pool | Best Used For |
| :--- | :--- | :--- |
| `Dispatchers.Main` | Main / UI Thread | UI interactions, Compose/View updates, light operations |
| `Dispatchers.IO` | Shared IO Thread Pool | Network calls (Retrofit), File IO, Database (Room) |
| `Dispatchers.Default` | CPU Core Pool | Heavy calculations, sorting lists, JSON parsing |
| `Dispatchers.Unconfined` | Starts on caller thread | Advanced unit testing or specialized frameworks |

---

## 2. Switching Threads with `withContext`

`withContext` is a suspending function used to temporarily switch dispatchers inside a coroutine:

```kotlin
suspend fun loadAndDisplayUser() {
    // 1. Currently on Main Thread
    
    val userData = withContext(Dispatchers.IO) {
        // 2. Switched to IO Thread for heavy network/DB work
        apiService.getUser()
    }
    
    // 3. Automatically returns to Main Thread!
    binding.userNameTextView.text = userData.name
}
```

---

## 3. Coroutine Exception Handling

When an unhandled exception occurs inside a coroutine, it propagates up to the parent scope and by default **cancels the parent and all sibling coroutines**.

### A. Using `try-catch` Block
The simplest way to catch exceptions in `suspend` functions:

```kotlin
viewModelScope.launch {
    try {
        val result = withContext(Dispatchers.IO) { api.fetchData() }
        println("Success: $result")
    } catch (e: IOException) {
        println("Network Error: ${e.message}")
    }
}
```

---

### B. `CoroutineExceptionHandler`
Used as a global catch-all handler for root coroutines launched with `launch`.

```kotlin
val handler = CoroutineExceptionHandler { _, exception ->
    println("Caught exception in Coroutine: ${exception.message}")
}

val scope = CoroutineScope(Dispatchers.Main + handler)

scope.launch {
    throw RuntimeException("Something failed!") // Caught by handler, app won't crash
}
```

---

### C. `SupervisorJob` vs Standard `Job`

- **Standard `Job`:** If one child coroutine fails, **all other child coroutines are canceled**.
- **`SupervisorJob`:** If one child coroutine fails, **other children continue running unaffected**.

```kotlin
val supervisorScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)

// Task 1 fails, but Task 2 keeps running!
supervisorScope.launch { throw Exception("Task 1 failed") }
supervisorScope.launch { println("Task 2 still works!") }
```

---

## 💡 Summary

- Use `withContext(Dispatchers.IO)` to move blocking network/disk operations off the main thread.
- Use `try-catch` inside suspending blocks to handle expected failures.
- Use `SupervisorJob` when you don't want a failure in one background child task to cancel sibling tasks.
