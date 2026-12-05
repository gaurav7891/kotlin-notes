# Sequences in Kotlin (Lazy Evaluation)

In Kotlin, standard collection operations (like `map` and `filter`) execute **eagerly**. This means each step creates an intermediate collection in memory before moving to the next operation.

**Sequences (`Sequence<T>`)** introduce **lazy evaluation** to avoid intermediate list allocations.

---

## 1. Iterable vs Sequence: How standard lists work vs Sequences

### Standard Collection (Eager Evaluation):
```kotlin
val numbers = listOf(1, 2, 3, 4, 5)

val result = numbers
    .map { it * 2 }    // Step 1: Creates an intermediate list [2, 4, 6, 8, 10]
    .filter { it > 5 } // Step 2: Creates another list [6, 8, 10]
    .take(2)           // Step 3: Returns [6, 8]
```
*Problem:* Step 1 and Step 2 evaluate every single element and allocate temporary lists in memory, even though we only end up using the first 2 items!

---

### Sequence (Lazy Evaluation):
```kotlin
val numbers = listOf(1, 2, 3, 4, 5)

val result = numbers.asSequence()
    .map { it * 2 }
    .filter { it > 5 }
    .take(2)
    .toList() // Terminal Operation
```

*How it works:* 
- Operations are executed **element by element** (vertically).
- Element `1` is doubled to `2` -> fails filter (`>5`) -> discarded.
- Element `2` is doubled to `4` -> fails filter -> discarded.
- Element `3` is doubled to `6` -> passes filter -> kept (Count = 1).
- Element `4` is doubled to `8` -> passes filter -> kept (Count = 2).
- `take(2)` limit reached! Computation **stops immediately** without processing element `5` at all!

---

## 2. Intermediate vs Terminal Operations

Sequence operations fall into two categories:

1. **Intermediate Operations:** (e.g. `map`, `filter`, `take`, `drop`)
   - Lazy! They don't perform any actual computation. They just build an execution plan.
2. **Terminal Operations:** (e.g. `toList`, `first`, `count`, `sum`, `forEach`)
   - Triggers the actual execution of the sequence chain and produces a final result.

> ⚠️ A Sequence will do **nothing** until a terminal operation is called!

---

## 3. How to Create a Sequence

### A. From a Collection using `.asSequence()`
```kotlin
val seq = listOf(1, 2, 3).asSequence()
```

### B. Using `generateSequence()`
Useful for generating infinite or dynamically calculated sequences:

```kotlin
// Generates numbers starting from 1: 1, 2, 4, 8, 16...
val powersOfTwo = generateSequence(1) { it * 2 }

val firstTen = powersOfTwo.take(10).toList()
```

---

## 💡 When should you use Sequences?

- **Use `Sequence` when:**
  - Processing large amounts of data with multiple chained operations (`map`, `filter`, etc.).
  - Using operations like `first()` or `take()` on large data sets, where lazy evaluation avoids processing unnecessary items.
- **Stick to standard `List` when:**
  - Working with small collections (under a few hundred items), because the minor overhead of Sequence iterators outweighs the lazy benefits.
