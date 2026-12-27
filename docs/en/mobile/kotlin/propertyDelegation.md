# Property Delegation

Property delegation means: **handing the property's getter / setter logic over to another object**.

```kotlin
class Example {
    var name: String by Delegate()
}
```

The object after `by` is called the **delegate**. Reading `name` calls its `getValue`, and assigning calls its `setValue`.

## By hand

The delegate only needs `getValue` (for `val` properties); a `var` property also needs `setValue`.

```kotlin
import kotlin.reflect.KProperty

class LogDelegate {
    private var value: String = ""

    operator fun getValue(thisRef: Any?, property: KProperty<*>): String {
        println("reading ${property.name}")
        return value
    }

    operator fun setValue(thisRef: Any?, property: KProperty<*>, newValue: String) {
        println("setting ${property.name} = $newValue")
        value = newValue
    }
}

class User {
    var name: String by LogDelegate()
}

fun main() {
    val u = User()
    u.name = "Tom"      // setting name = Tom
    println(u.name)     // reading name, then prints Tom
}
```

Parameters:

- `thisRef`: the object owning the property (here the `User` instance)
- `property`: metadata of the property, gives access to its name etc.
- `newValue`: the assigned value

## lazy

Lazy initialization:

```kotlin
val config: String by lazy {
    println("initializing...")
    "loaded"
}

println(config)  // the lambda runs on first access, printing "initializing..." and "loaded"
println(config)  // afterwards returns the cached value directly
```

Characteristics:

- Only works with `val`
- **Thread-safe** by default

## observable

Observe changes:

```kotlin
import kotlin.properties.Delegates

var age: Int by Delegates.observable(0) { property, oldValue, newValue ->
    println("${property.name}: $oldValue -> $newValue")
}

age = 18   // age: 0 -> 18
age = 20   // age: 18 -> 20
```

## by in Compose

The `State` object provides `getValue` / `setValue` extensions, so it can be delegated with `by`, making it look like a regular variable:

```kotlin
var count by remember { mutableStateOf(0) }
count++   // instead of count.value++
```

The `State` object provides `getValue` / `setValue` extensions, which is why `by` works.

Without `by`:

```kotlin
val count = remember { mutableStateOf(0) }
count.value++
```
