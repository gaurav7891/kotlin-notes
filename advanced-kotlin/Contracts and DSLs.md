# Kotlin Contracts & Type-Safe Builders (DSLs)

Kotlin provides advanced capabilities to customize how the compiler interprets code: **Contracts** inform the compiler about function behavior, while **DSLs (Domain Specific Languages)** allow creating clean, declarative builder syntaxes (like Jetpack Compose or HTML builders).

---

## 1. Kotlin Contracts

### What Problem Do Contracts Solve?
Consider a custom extension function checking if a String is null or blank:

```kotlin
fun String?.isNotNullOrBlank(): Boolean {
    return this != null && this.isNotBlank()
}

fun process(text: String?) {
    if (text.isNotNullOrBlank()) {
        // println(text.length) 
        // ❌ Compiler Error: Smart cast to String impossible because compiler doesn't know what isNotNullOrBlank() guaranteed!
    }
}
```

### Adding a Contract:
Contracts allow a function to tell the compiler: *"If I return true, you can guarantee that `this` is not null!"*

```kotlin
import kotlin.contracts.*

@OptIn(ExperimentalContracts::class)
fun String?.isNotNullOrBlank(): Boolean {
    contract {
        returns(true) implies (this@isNotNullOrBlank != null)
    }
    return this != null && this.isNotBlank()
}

fun process(text: String?) {
    if (text.isNotNullOrBlank()) {
        println(text.length) // ✅ Smart-casted safely to String!
    }
}
```

---

## 2. Type-Safe Builders (DSLs)

A Domain-Specific Language (DSL) in Kotlin lets you write code that looks like configuration blocks or markup (similar to HTML or JSON).

DSLs are built using **Lambdas with Receivers** (`TargetClass.() -> Unit`).

### Example: Building an HTML DSL

```kotlin
class HTML {
    private val children = mutableListOf<String>()

    fun body(block: Body.() -> Unit) {
        val bodyObj = Body()
        bodyObj.block()
        children.add(bodyObj.toString())
    }

    override fun toString(): String = "<html>${children.joinToString("")}</html>"
}

class Body {
    private val tags = mutableListOf<String>()

    fun p(text: String) {
        tags.add("<p>$text</p>")
    }

    override fun toString(): String = "<body>${tags.joinToString("")}</body>"
}

// Entry Point Function
fun html(block: HTML.() -> Unit): HTML {
    val htmlObj = HTML()
    htmlObj.block()
    return htmlObj
}
```

### Using our custom DSL:
```kotlin
val page = html {
    body {
        p("Hello Kotlin DSL!")
        p("This is clean and readable code.")
    }
}

println(page)
// Output: <html><body><p>Hello Kotlin DSL!</p><p>This is clean and readable code.</p></body></html>
```

---

## 💡 Summary

- **Contracts** give hints to the Kotlin compiler to enable smart casts and verify execution guarantees.
- **DSLs** use function receivers (`T.() -> Unit`) to create declarative APIs (like HTML builders, Gradle Kotlin scripts, or Jetpack Compose UI).
