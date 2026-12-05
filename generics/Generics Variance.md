# Generics Variance in Kotlin (`out` vs `in`)

Variance explains how subtyping between complex types relates to subtyping between their component types.

For example: If `Dog` is a subtype of `Animal`, is `List<Dog>` a subtype of `List<Animal>`?

---

## 1. The Concept of Invariance

By default, Java and Kotlin generic classes are **invariant**.

```kotlin
open class Animal
class Dog : Animal()

class Box<T>(var item: T)

val dogBox: Box<Dog> = Box(Dog())
// val animalBox: Box<Animal> = dogBox 
// ❌ Compiler Error! Box<Dog> is NOT considered a subtype of Box<Animal>!
```

**Why does compiler block this?** Because if `animalBox` were allowed, someone could do `animalBox.item = Cat()`, which puts a `Cat` inside a `Box<Dog>` and causes crashes at runtime!

However, if an object only **produces** values (read-only) or only **consumes** values (write-only), we can safely allow subtype assignments using **Variance**.

---

## 2. Covariance (`out` Keyword) – Producer Only

Use `out` when the class only **produces/returns** type `T` (read-only) and never consumes it as input parameter.

- **Mnemonic:** `out` = Producer = Output only.

```kotlin
// Declaration-site covariance
class Producer<out T>(private val item: T) {
    fun get(): T { // Returns T (Output)
        return item
    }
    // fun set(newItem: T) // ❌ Compiler Error: T cannot be in 'in' position!
}

val dogProducer: Producer<Dog> = Producer(Dog())
val animalProducer: Producer<Animal> = dogProducer // ✅ Allowed thanks to 'out'!
```

> Real-World Example: Kotlin's `List<out E>` interface uses `out` because `List` is read-only! That's why `listOf<Dog>()` can be passed where `List<Animal>` is expected.

---

## 3. Contravariance (`in` Keyword) – Consumer Only

Use `in` when the class only **consumes/accepts** type `T` as an argument and never returns it.

- **Mnemonic:** `in` = Consumer = Input only.

```kotlin
// Declaration-site contravariance
class Consumer<in T> {
    fun process(item: T) { // Accepts T (Input)
        println("Processing $item")
    }
}

val animalConsumer: Consumer<Animal> = Consumer<Animal>()
val dogConsumer: Consumer<Dog> = animalConsumer // ✅ Allowed thanks to 'in'!
```

Why is `Consumer<Animal>` valid for `Consumer<Dog>`? Because anything that can handle *any* `Animal` can safely handle a `Dog`!

---

## 💡 PECS Rule (Producer-Extends, Consumer-Super)

| Keyword | Position | Action | Subtyping Relationship | Example |
| :--- | :--- | :--- | :--- | :--- |
| **`out`** | Output | Returns `T` (Read-only) | `Class<Dog>` is subtype of `Class<Animal>` | `List<out E>` |
| **`in`** | Input | Accepts `T` (Write-only) | `Class<Animal>` is subtype of `Class<Dog>` | `Comparable<in T>` |

> **Summary Rule:** If your generic type only **outputs** `T`, mark it `out`. If it only accepts `T` as **input**, mark it `in`.
