# Object-Oriented Programming

## Classes and objects

```kotlin
class Person(val name: String, var age: Int) {     // primary constructor, also declares properties

    init {                                          // init block, runs when an object is created
        require(age >= 0) { "Age cannot be negative" }
    }

    fun introduce() = "I am $name, $age years old"   // method: object behavior
}

val p = Person("Tom", 18)     // create an object (no new needed in Kotlin)
println(p.introduce())
```

## Encapsulation

Hide internal details and expose only the necessary interface, so data can only be modified in controlled ways.

```kotlin
class BankAccount {
    var balance: Int = 0
        private set                      // readable from outside, not writable directly

    fun deposit(amount: Int) {
        require(amount > 0)
        balance += amount
    }

    fun withdraw(amount: Int): Boolean {
        if (amount > balance) return false
        balance -= amount
        return true
    }
}
```

Outside code cannot write `account.balance = -999`; it must go through `deposit` / `withdraw`, keeping the rule (balance cannot be negative) in one place.

## Inheritance

A subclass inherits the properties and methods of its superclass and can extend or override them.

```kotlin
open class Animal(val name: String) {              // open: allowed to be inherited
    open fun speak() = "..."                       // open: allowed to be overridden
}

class Dog(name: String) : Animal(name) {           // colon means inheritance
    override fun speak() = "Woof!"
}

class Cat(name: String) : Animal(name) {
    override fun speak() = "Meow~"
}
```

Classes and methods are `final` by default (cannot be inherited / overridden); you must explicitly write `open`.

- Kotlin only supports **single inheritance** (one superclass), but a class can implement **multiple interfaces**.
- To call the superclass implementation: `super.speak()`.

## Polymorphism

The same interface / supertype, different behavior per object. Callers depend only on the abstraction, not the concrete type.

```kotlin
val animals: List<Animal> = listOf(Dog("Rex"), Cat("Mimi"))
animals.forEach { println(it.speak()) }            // Woof! Meow~  same call, different behavior
```

## Abstraction

Extract the common part, ignore the details, focus on "what" rather than "how". Kotlin has two tools:

**Abstract class**: can have state and partial implementation; cannot be instantiated directly.

```kotlin
abstract class Shape {
    abstract fun area(): Double                    // subclasses must implement
    fun describe() = "Area is ${area()}"            // existing implementation
}

class Circle(private val r: Double) : Shape() {
    override fun area() = Math.PI * r * r
}
```

**Interface**: defines "what it can do".

```kotlin
interface Clickable {
    fun onClick()                                  // abstract method
    fun onLongClick() { println("long press") }    // can have a default implementation
}

class MyButton : Clickable {
    override fun onClick() { println("click") }
}
```

**Abstract class vs interface**:

|                                   | Abstract class         | Interface                                   |
| --------------------------------- | ---------------------- | ------------------------------------------- |
| Multiple inheritance              | Only one superclass    | Can implement multiple                      |
| Can hold state (properties with backing fields) | Yes      | No (properties can only be declared, without backing fields) |
| Constructors                      | Yes                    | No                                          |
| Relationship expressed            | "is-a"                 | "can-do"                                    |
| Preferred choice                  | When sharing state / implementation | **Prefer interfaces by default** |

## object

Singleton:

```kotlin
object Logger {
    fun log(msg: String) = println(msg)
}
Logger.log("hi")                                   // only one instance in the whole program
```

`companion object` is roughly Java's `static` members:

```kotlin
class User private constructor(val name: String) {
    companion object {
        fun create(name: String) = User(name.trim())
    }
}
val u = User.create(" Tom ")
```

## sealed class/interface

Restricted inheritance hierarchy:

```kotlin
sealed interface UiState {
    data object Loading : UiState
    data class Success(val notes: List<Note>) : UiState
    data class Error(val message: String) : UiState
}

fun render(state: UiState) = when (state) {        // the compiler knows there are only these three; no else needed
    is UiState.Loading -> "Loading"
    is UiState.Success -> "${state.notes.size} items"
    is UiState.Error -> state.message
}
```

All subtypes are known at compile time; forgetting one branch in `when` is a compile error. Used for UI state modeling, navigation routes and wrapping network results.

## enum class

```kotlin
enum class Priority(val level: Int) { LOW(1), MEDIUM(2), HIGH(3) }
```
