# Coroutines Basics in Kotlin (`suspend`, `launch`, `async`)

Coroutines are light-weight threads used to perform asynchronous and non-blocking tasks. Unlike traditional threads, thousands of coroutines can run concurrently on a single thread without blocking it or consuming large amounts of memory.

---

## 1. What is a `suspend` Function?

A `suspend` function is a function that can be paused and resumed later without blocking the thread it is executing on.

```kotlin
suspend fun fetchUserData(): String {
    delay(2000) // Non-blocking delay (pauses coroutine for 2 seconds)
    return "User Profile Loaded"
}
```

> **Rule:** `suspend` functions can **only** be called from inside another `suspend` function or from within a coroutine scope.

---

## 2. Coroutine Builders: `launch` vs `async`

To start a coroutine from non-suspending code, you use a **Coroutine Builder**.

### A. `launch` – Fire and Forget
Used when you don't expect a result back from the coroutine (e.g., logging, updating UI, writing to DB).

- **Returns:** A `Job` object (used to cancel or wait for completion).

```kotlin
val job = scope.launch {
    fetchUserData()
    println("Done!")
}

// Cancel coroutine if needed:
// job.cancel()
```

---

### B. `async` – Perform Task and Return a Result
Used when you want to execute a task concurrently and **return a value**.

- **Returns:** A `Deferred<T>` object (a light-weight future/promise).
- Call `.await()` on the `Deferred` object to get the result when ready.

```kotlin
val deferredResult: Deferred<String> = scope.async {
    fetchUserData()
}

// Suspends until result is ready:
val result: String = deferredResult.await()
println("Fetched: $result")
```

---

## 3. Parallel Execution with `async`

If you have independent network requests, calling them inside separate `async` blocks allows them to execute **concurrently**:

```kotlin
suspend fun loadDashboard() = coroutineScope {
    val userDeferred = async { fetchUser() }     // Starts fetching user
    val postsDeferred = async { fetchPosts() }   // Starts fetching posts at the SAME time

    // Wait for both to finish:
    val user = userDeferred.await()
    val posts = postsDeferred.await()

    println("Loaded ${user.name} with ${posts.size} posts")
}
```

---

## 4. Structured Concurrency

Kotlin enforces **Structured Concurrency**: New coroutines can only be launched inside a specific `CoroutineScope`. 

This guarantees that:
- Child coroutines are tracked by their parent scope.
- When a parent scope is canceled (e.g. ViewModel cleared or Activity destroyed), all child coroutines launched inside it are automatically canceled.
- Prevents memory leaks and dangling background threads.

```kotlin
// Example Coroutine Scope in Android ViewModel:
class UserViewModel : ViewModel() {
    fun loadData() {
        viewModelScope.launch { // Coroutine bounded to ViewModel lifecycle
            val data = fetchUserData()
            // Update UI state...
        }
    }
}
```

---

## 💡 Summary Cheat Sheet

- **`suspend`**: Pauses execution without blocking the underlying thread.
- **`launch`**: Starts a coroutine that returns no result (`Job`).
- **`async`**: Starts a coroutine that returns a result (`Deferred<T>`).
- **`.await()`**: Waits for `async` result without blocking.
- **Structured Concurrency**: Ensures child coroutines are cleaned up automatically when parent scope cancels.
