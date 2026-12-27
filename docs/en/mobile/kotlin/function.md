# Function

In Kotlin, functions can be assigned to variables, passed as arguments and returned as results, just like ordinary values.

```kotlin
val double: (Int) -> Int = { x -> x * 2 }     // assign a function to a variable
println(double(5))                             // 10

fun apply(x: Int, op: (Int) -> Int) = op(x)    // function as a parameter
apply(5, double)                               // 10
apply(5) { it + 1 }                            // 6
```

Function type syntax: `(parameter types) -> return type`

| Syntax                     | Meaning                                      |
| -------------------------- | -------------------------------------------- |
| `() -> Unit`               | No parameters, no return value (e.g. a click callback) |
| `(Int) -> Int`             | One Int in, one Int out                      |
| `(String, Int) -> Boolean` | Two parameters, returns Boolean              |
| `(Int) -> Unit`            | Callback that only cares about the result    |
| `suspend () -> Unit`       | Suspending function type                     |
| `((Int) -> Int)?`          | Nullable function type                       |

## Lambda

A lambda is an "anonymous function written in braces".

```kotlin
val sum = { a: Int, b: Int -> a + b }
```

Several simplification rules (very common):

1. A single parameter can be referred to as `it`:

   ```kotlin
   listOf(1, 2, 3).map { it * 2 }                 // same as { x -> x * 2 }
   ```

2. When a lambda is the last parameter, it can be written outside the parentheses (trailing lambda):

   ```kotlin
   list.filter({ it > 1 })                        // full form
   list.filter { it > 1 }                         // idiomatic form
   ```

3. When a function has only one lambda parameter, the parentheses can be omitted.

4. Unused parameters can be written as `_`, e.g. `map.forEach { (_, value) -> ... }`.

5. Function references use `::`.

## Higher-order functions

A function that **takes or returns a function** is a higher-order function.

```kotlin
fun <T> List<T>.myFilter(predicate: (T) -> Boolean): List<T> {
    val result = mutableListOf<T>()
    for (item in this) if (predicate(item)) result.add(item)
    return result
}

listOf(1, 2, 3, 4).myFilter { it % 2 == 0 }     // [2, 4]
```

The benefit: extract **the part that varies** into a parameter, and write the fixed workflow (iteration, retry, timing, locking) only once.

```kotlin
// A generic "timing" function
inline fun <T> measure(label: String, block: () -> T): T {
    val start = System.currentTimeMillis()
    val result = block()
    println("$label took ${System.currentTimeMillis() - start}ms")
    return result
}

val notes = measure("load notes") { repo.loadAll() }
```

## Collection operations

Transform and filter:

```kotlin
val notes = listOf(
    Note(1, "Buy groceries", pinned = false),
    Note(2, "Write code", pinned = true),
    Note(3, "Read a book", pinned = true)
)

notes.map { it.title }                          // transform: ["Buy groceries", "Write code", "Read a book"]
notes.filter { it.pinned }                      // filter
notes.filterNot { it.pinned }
notes.mapNotNull { it.summary }                 // transform and drop nulls
notes.flatMap { it.tags }                       // flatten nested collections into one
```

Search and check:

```kotlin
notes.first { it.pinned }                       // throws if not found
notes.firstOrNull { it.id == 2 }                // returns null if not found (safer)
notes.find { ... }                              // same as firstOrNull
notes.any { it.pinned }                         // is there any match
notes.all { it.title.isNotEmpty() }             // do all match
notes.none { it.pinned }
notes.count { it.pinned }
```

Sort:

```kotlin
notes.sortedBy { it.title }
notes.sortedByDescending { it.createdAt }
notes.sortedWith(compareBy({ !it.pinned }, { it.title }))   // multiple keys: pinned first, then title
```

Group and aggregate:

```kotlin
notes.groupBy { it.pinned }                     // Map<Boolean, List<Note>>
notes.associateBy { it.id }                     // Map<Long, Note> (index by id)
notes.partition { it.pinned }                   // split into two lists: (matching, non-matching)
notes.sumOf { it.wordCount }
notes.maxByOrNull { it.wordCount }
notes.fold(0) { acc, n -> acc + n.wordCount }   // accumulate with an initial value
notes.distinctBy { it.title }                   // deduplicate
notes.chunked(10)                               // chunk
notes.take(5) / drop(5)                         // take first 5 / skip first 5
notes.zip(others)                               // pair two lists position by position
```

An example:

```kotlin
val summary = notes
    .filter { it.pinned }
    .sortedByDescending { it.createdAt }
    .take(3)
    .joinToString(", ") { it.title }
```

In one sentence: filter pinned notes, sort newest first, take the first three, join into a string.

## Scope functions

`let`, `run`, `with`, `apply`, `also` — the differences are **how the object is referenced** (`it` or `this`) and **what is returned**.

| Function | Object reference | Return value       | Typical use                                        |
| -------- | ---------------- | ------------------ | -------------------------------------------------- |
| `let`    | `it`             | lambda result      | null-safe handling, transforming the result        |
| `run`    | `this`           | lambda result      | configure an object then compute a result          |
| `with`   | `this`           | lambda result      | call several methods on the same object (not an extension) |
| `apply`  | `this`           | **the object itself** | **initialize / configure an object**            |
| `also`   | `it`             | **the object itself** | extra side effects (logging, validation)        |

```kotlin
// let: safe handling of a nullable object
user?.let { println(it.name) }

// apply: configure an object, return the object itself
val intent = Intent(this, DetailActivity::class.java).apply {
    putExtra("id", 100)
    flags = Intent.FLAG_ACTIVITY_NEW_TASK
}

// also: add a side effect without breaking the chain
val list = mutableListOf<Int>().also { println("list created") }

// run: configure then compute a result
val length = "hello".run { trim().length }
```

**Rule of thumb**: want **the object itself back** (configuration, chaining) → `apply` / `also`; want **a computed result** → `let` / `run`; the object is **nullable** → `?.let`.
