# Kotlin Flow (`Flow`, `StateFlow`, `SharedFlow`)

A **Flow** is an asynchronous data stream that sequentially emits multiple values over time. Think of it as a `suspend` function that can return multiple values over a period of time instead of just a single value.

---

## 1. What is a Cold Flow?

A standard `Flow` is **cold**. This means code inside a flow builder **does not run** until a collector starts listening to it (`collect`). Each collector gets its own independent stream of data.

### Creating and Collecting a Flow:
```kotlin
import kotlinx.coroutines.flow.*

// Producer (Flow Builder)
fun getCountStream(): Flow<Int> = flow {
    for (i in 1..3) {
        delay(1000) // Simulate work
        emit(i)     // Send value to collector
    }
}

// Consumer (Collector)
suspend fun main() {
    getCountStream().collect { value ->
        println("Received: $value")
    }
}
```

---

## 2. Flow Operators

Flows support functional operators similar to collection operations:

```kotlin
getCountStream()
    .filter { it % 2 != 0 } // Keeps odd numbers
    .map { "Number $it" }   // Transforms to String
    .collect { println(it) }
```

---

## 3. Hot Streams: `StateFlow` & `SharedFlow`

Unlike cold flows, **Hot Flows** emit data regardless of whether collectors are currently listening. Data is shared across all active collectors.

---

### A. `StateFlow` – For UI State Management
`StateFlow` is a hot flow designed to hold and emit **the current state** to observers.

- Holds a single current `value`.
- Requires an **initial value**.
- Re-emits the latest value immediately to any new collector (great for UI rotation/re-creation in Android).
- Equivalent to `LiveData`.

```kotlin
// In ViewModel:
private val _uiState = MutableStateFlow<String>("Loading")
val uiState: StateFlow<String> = _uiState.asStateFlow()

fun updateData() {
    _uiState.value = "Data Loaded Successfully"
}

// In Activity / Composable:
lifecycleScope.launch {
    viewModel.uiState.collect { state ->
        println("UI State updated: $state")
    }
}
```

---

### B. `SharedFlow` – For One-Time Events
`SharedFlow` is a hot flow designed to broadcast **one-time events** (like showing a Toast, Navigation events, or Snackbar triggers) to multiple listeners.

- Does **not** require an initial value.
- Values are emitted to active collectors and not cached for future subscribers (unless `replay` count is configured).

```kotlin
// In ViewModel:
private val _eventFlow = MutableSharedFlow<String>()
val eventFlow = _eventFlow.asSharedFlow()

fun triggerNavigation() {
    viewModelScope.launch {
        _eventFlow.emit("NavigateToHomeScreen")
    }
}
```

---

## 💡 Quick Comparison Table

| Feature | `Flow` (Cold) | `StateFlow` (Hot) | `SharedFlow` (Hot) |
| :--- | :--- | :--- | :--- |
| **Initial Value** | Not required | **Required** | Not required |
| **Stores Current Value?** | No | **Yes** (`.value`) | No (unless replay set) |
| **Use Case** | Data streams (DB/API stream) | State holding (UI State) | One-time events (Navigation/Toast) |
| **Collectors** | Runs separately per collector | Shares state across collectors | Broadcasts events to all collectors |
