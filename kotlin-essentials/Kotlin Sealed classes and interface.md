# :red_circle: Sealed classes and Interfaces in Kotlin


#### What is sealed class?

  > A sealed class is a class that restricts the ability of other classes to inherit from it. This means that we explicitly define which classes are allowed to be subclasses of the sealed class.

In Kotlin Sealed classes are a powerful way to represent restricted class hierarchies, often used for representing different state machine or different outcomes of an operation.

#### Why do we need sealed class and interface? Normal class and interface are not enough?

- Classes and interface are used to represent a set of operations or data, we can use classes and interface to represent hierarchies through polymorphism.
```kotlin
interface Result
class Success(val data: String) : Result
class Failure(val exception: Throwable) : Result
```
- In the above example, suppose for a network request, __Success__ and __Failure__ are the two possible outcome, which we have shown using the plain OOPs polymorphism concept.
- Now these results can be used like

```kotlin
val result: Result = getSomeData()
when (result) {
    is Success -> handleSuccess(result.data)
    is Failure -> handleFailure(result.exception)
}
```
- Now the issue with this approach is, there is no guarantee that its defined subclasses are possible subtypes of this interface or abstract class. Someone might define another class and make it implement Result.
- So here to restrict the extension of the class and interface which we dont want anyone can extend we use __sealed__ modifier before class or an interface.

```kotlin
sealed interface Result
class Success(val data: String) : Result
class Failure(val exception: Throwable) : Result

// or

sealed class Result
class Success(val data: String) : Result()
class Failure(val exception: Throwable) : Result()

```

- There are few requirement that all sealed class or interface children must meet.
   - _they need to be defined in the same package and module where the sealed class or interface._
   - _they can't be local or defined using object experession._


#### What is the difference between Sealed and enum?

- >Enum classes are used to represent a selt of values. Sealed classes or interface represent a set of subtypes that can be made with classes or object declarations.
- A class is more than a value. It can have may instances and can be data holder. e.g if __Response__ is enum class, it couldn't hold value or error. 
- Sealed subclasses can each store different data, whereas an enum is just a set of values.

> Use a sealed class when:
> 1. You need to represent a set of related types where each type can have its own unique data and behavior.
> 2. You need restricted hierarchy
> 3. Leverage the power of exhaustive patter matching to handle all possible subtypes.

> Use an Enum when:
> 1. You need to represent a fixed, small set of named constants.
> 2. The values don't need a significant associated data or behaviour beyonf their indentity.
> 3. Simple and type-safe way to represent a limited number of choices or states.

- Using Sealed class:
```kotlin
sealed class Result {
    data class Success(val data: String) : Result()
    data class Error(val message: String) : Result()
    object Loading : Result()
}

fun process(): Result {
    // ... some processing ...
    return Result.Success("Operation successful")
}

fun handleResult(result: Result) {
    when (result) {
        is Result.Success -> println("Success: ${result.data}")
        is Result.Error -> println("Error: ${result.message}")
        Result.Loading -> println("Loading...")
    }
}
```

- Using Enum:
```kotlin
enum class OperationStatus {
    SUCCESS, ERROR, LOADING
}

data class OperationResult(val status: OperationStatus, val data: String? = null, val message: String? = null)

fun process(): OperationResult {
    // ... some processing ...
    return OperationResult(OperationStatus.SUCCESS, "Operation successful")
}

fun handleResult(result: OperationResult) {
    when (result.status) {
        OperationStatus.SUCCESS -> println("Success: ${result.data}")
        OperationStatus.ERROR -> println("Error: ${result.message}")
        OperationStatus.LOADING -> println("Loading...")
    }
}
```
- While we can use an enum here, we need a separate data class to hold the associated data, making the sealed class more approach more concise and type-safe for representing distinct outcomes with associated information.