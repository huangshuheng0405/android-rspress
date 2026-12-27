# Kotlin Basic Syntax

## Variables

```kotlin
val name = "Tom"        // immutable (like final in Java)
var age = 20            // mutable
val score: Int = 95     // explicit type
age = 21                // var can be reassigned
```

Kotlin supports **type inference**; prefer `val`.

## Basic types

```kotlin
val i: Int = 1
val l: Long = 100L
val d: Double = 3.14
val f: Float = 2.5f
val b: Boolean = true
val c: Char = 'A'
val s: String = "Hello"
```

String templates:

```kotlin
val name = "Kotlin"
println("Hello, $name")
println("Length is ${name.length}")
```

Multiline strings:

```kotlin
val text = """
    First line
    Second line
""".trimIndent()
```

## Functions

```kotlin
fun add(a: Int, b: Int): Int {
    return a + b
}

// Expression body
fun multiply(a: Int, b: Int) = a * b

// Default parameters + named arguments
fun greet(name: String, greeting: String = "Hello") {
    println("$greeting, $name")
}

greet("Tom")
greet(name = "Jerry", greeting = "Hi")
```

Functions without a return value return `Unit` (can be omitted).

## Null safety

```kotlin
var a: String = "abc"
// a = null            // compile error

var b: String? = "abc" // nullable type
b = null

b?.length              // safe call: null if b is null
b?.length ?: 0         // Elvis operator: provide a default
b!!.length             // non-null assertion: throws if null (use with care)

b?.let { println(it) } // execute only when non-null
```

## Conditionals

```kotlin
// if is an expression and can return a value
val max = if (a > b) a else b

// when replaces switch, with more power
when (x) {
    1 -> println("one")
    2, 3 -> println("two or three")
    in 4..10 -> println("4 to 10")
    is String -> println("is a string")
    else -> println("other")
}
```

## Loops

```kotlin
for (i in 1..5) { }          // 1 to 5 (inclusive)
for (i in 1 until 5) { }     // 1 to 4
for (i in 5 downTo 1) { }    // descending
for (i in 1..10 step 2) { }  // step 2

for (item in list) { }
for ((index, value) in list.withIndex()) { }

while (x > 0) { x-- }
```

## Classes and objects

```kotlin
class Person(val name: String, var age: Int) {
    fun introduce() {
        println("I am $name, $age years old")
    }
}

val p = Person("Tom", 20)   // no new keyword needed
p.introduce()
```

**Inheritance** (classes are `final` by default; need `open`)

```kotlin
open class Animal {
    open fun sound() = println("...")
}

class Dog : Animal() {
    override fun sound() = println("Woof")
}
```

**Data classes** (automatically generate `equals`, `hashCode`, `toString`, `copy`)

```kotlin
data class User(val id: Int, val name: String)

val u1 = User(1, "Tom")
val u2 = u1.copy(name = "Jerry")
```

**Singleton**

```kotlin
object Config {
    val version = "1.0"
}
```

**Companion object** (like `static` in Java)

```kotlin
class Util {
    companion object {
        fun hello() = println("hello")
    }
}
Util.hello()
```

## Collections

```kotlin
val list = listOf(1, 2, 3)               // immutable
val mutableList = mutableListOf(1, 2, 3) // mutable
val set = setOf(1, 2, 2)
val map = mapOf("a" to 1, "b" to 2)

mutableList.add(4)
println(map["a"])
```

Common functional operations:

```kotlin
val nums = listOf(1, 2, 3, 4, 5)

nums.filter { it % 2 == 0 }     // [2, 4]
nums.map { it * 2 }             // [2, 4, 6, 8, 10]
nums.sum()                      // 15
nums.any { it > 4 }             // true
nums.first { it > 2 }           // 3
```

## Lambda and higher-order functions

```kotlin
val square = { x: Int -> x * x }
println(square(5))  // 25

fun operate(a: Int, b: Int, op: (Int, Int) -> Int): Int {
    return op(a, b)
}

operate(3, 4) { x, y -> x + y }  // 7
```

## Extension functions

Add methods to existing classes without inheritance:

```kotlin
fun String.isEmail(): Boolean = this.contains("@")

println("a@b.com".isEmail())  // true
```
