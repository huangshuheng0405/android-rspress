# Coroutine

A **coroutine** is Kotlin's **lightweight asynchronous programming solution**: it lets you write asynchronous, long-running operations (network requests, database reads/writes, file I/O) in **sequential, synchronous-looking code** without blocking the main thread.

The problem it solves: Android requires the main thread not to do long-running work (which causes jank or ANR), yet the results of long-running work must come back to the main thread to update the UI.

Traditional callback style:

```kotlin
// callback hell
api.getUser(id, object : Callback<User> {
    override fun onSuccess(user: User) {
        api.getOrders(user.id, object : Callback<List<Order>> {
            override fun onSuccess(orders: List<Order>) {
                runOnUiThread { show(orders) }
            }
            override fun onError(e: Throwable) { ... }
        })
    }
    override fun onError(e: Throwable) { ... }
})
```

Coroutine style:

```kotlin
viewModelScope.launch {
    try {
        val user = api.getUser(id)            // suspends, does not block the main thread
        val orders = api.getOrders(user.id)   // continues after the previous step completes
        show(orders)                          // back on the main thread
    } catch (e: Exception) {
        showError(e)
    }
}
```

It looks like synchronous code but runs asynchronously; exceptions are handled with `try/catch` just like normal code.

## Coroutines vs threads

|                | Thread                          | Coroutine                                   |
| -------------- | ------------------------------- | ------------------------------------------- |
| Scheduler      | Operating system                | Kotlin runtime (scheduled on top of threads) |
| Creation cost  | High (each thread has a stack)  | Very low; can run thousands at once          |
| When blocked   | Thread is occupied, can do nothing | Suspends; thread is released to do other work |
| Switch cost    | Relatively high (kernel mode)   | Very small                                   |
| Cancellation   | Difficult                       | Built-in structured cancellation             |

Key point: **coroutines do not replace threads; they run on top of threads.** One thread can run many coroutines in turn; when a coroutine suspends, it yields the thread.

## suspend

A suspend function:

```kotlin
suspend fun fetchUser(id: Int): User {
    delay(1000)                 // suspend for 1 second; the thread can do other work meanwhile
    return api.getUser(id)
}
```

- A function marked `suspend` **can suspend**: it pauses at a long-running point and resumes from there when the result is ready.
- **Suspending ≠ blocking.** `Thread.sleep(1000)` freezes the thread; `delay(1000)` only pauses the current coroutine, and the thread can run other coroutines.
- A `suspend` function can only be called from a **coroutine** or **another suspend function**.
- By itself it does not switch threads; `suspend` only means "can suspend". Which thread it runs on depends on the coroutine context that calls it.

## Launching coroutines

```kotlin
// launch: starts a coroutine, does not care about a return value, returns Job
val job = scope.launch {
    doWork()
}

// async: starts a coroutine that returns a value, returns Deferred<T>; use await() to get the result
val deferred = scope.async {
    computeValue()
}
val result = deferred.await()

// runBlocking: blocks the current thread until done; mainly for tests and main functions, do not use in Android business code
runBlocking { ... }
```

## Dispatchers

A dispatcher decides which thread a coroutine runs on:

| Dispatcher               | Thread                                  | Use                                        |
| ------------------------ | --------------------------------------- | ------------------------------------------ |
| `Dispatchers.Main`       | Main thread                             | UI updates, lightweight work               |
| `Dispatchers.IO`         | Shared I/O thread pool                  | Network, files, database                   |
| `Dispatchers.Default`    | Pool sized to CPU cores                 | CPU-intensive work (sorting, parsing, image processing) |
| `Dispatchers.Unconfined` | Unconstrained                           | Special cases; rarely used                 |

### withContext

Switch threads:

```kotlin
suspend fun loadData(): List<Item> = withContext(Dispatchers.IO) {
    // runs on an IO thread
    dao.getAll()
}

viewModelScope.launch {                 // Main by default
    val items = loadData()              // switches to IO inside; returns to Main automatically when done
    _uiState.value = items              // back on the main thread to update
}
```

`withContext` suspends the current coroutine, runs the block on the specified dispatcher, and switches back to the original dispatcher when finished. This is the standard way to switch threads in coroutines.

### Main-safety convention

**Suspend functions should be "main-safe"**: callers can call them directly from the main thread, and the function itself is responsible for switching threads.

```kotlin
class UserRepository(private val api: Api, private val io: CoroutineDispatcher = Dispatchers.IO) {
    // callers do not need to care about threads
    suspend fun getUser(id: Int): User = withContext(io) { api.getUser(id) }
}
```

Inject the `Dispatcher` as a constructor parameter so tests can replace it with a test dispatcher.

> Tip: Retrofit and Room `suspend` methods are already main-safe; no need to wrap them in `withContext(Dispatchers.IO)` again.

## Scope

See [CoroutineScope](/mobile/kotlin/coroutineScope)
