# CoroutineScope

A `CoroutineScope` decides "who owns" a coroutine: it tracks all coroutines started within it and cancels them together when the scope ends.

Starting a coroutine requires a Scope; `launch` and `async` are themselves extension functions on Scope:

```kotlin
scope.launch { ... }
scope.async { ... }
```

## Why

Suppose there were no Scope and coroutines could be started anywhere:

```kotlin
fun loadData() {
    // suppose we could freely start an unmanaged coroutine
    launchSomewhere {
        val data = api.fetch()      // takes 10 seconds
        textView.text = data        // the user has long left the screen, yet we still update the UI
    }
}
```

Problems:

- The page is closed but the task keeps running in the background, **wasting resources**.
- When the task finishes it tries to touch a destroyed UI, **crashing or leaking memory**.
- Nobody knows how many coroutines are running, so they **cannot be cancelled together**.

With a Scope: attach coroutines to an object with a lifecycle; when the object is destroyed, call `scope.cancel()`, and all its coroutines are cancelled too.

## Internals

A Scope essentially contains one thing: a **`CoroutineContext`**, whose most important element is `Job`.

```kotlin
public interface CoroutineScope {
    public val coroutineContext: CoroutineContext
}
```

- **`Job`**: represents the lifecycle; cancelling the Scope cancels this Job, and child coroutine Jobs hang under it.
- **`Dispatcher`**: which thread coroutines run on by default.
- Other elements (name, exception handler, etc.).

So creating your own Scope is simple:

```kotlin
val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main)
scope.launch { ... }
scope.cancel()          // cancel all child coroutines
```

Child coroutines inherit the parent Scope's context and can override it locally:

```kotlin
viewModelScope.launch {                  // inherits Main
    withContext(Dispatchers.IO) { ... }  // switch to IO locally
}
```

## Common Scopes in Android

| Scope                               | Bound to                          | Cancelled when                     | Default dispatcher |
| ----------------------------------- | --------------------------------- | ---------------------------------- | ------------------ |
| `viewModelScope`                    | ViewModel                         | `onCleared()`                      | `Main.immediate`   |
| `lifecycleScope`                    | Activity / Fragment Lifecycle     | Component destroyed (`DESTROYED`)  | `Main.immediate`   |
| `viewLifecycleOwner.lifecycleScope` | Fragment's View                   | `onDestroyView()`                  | `Main.immediate`   |
| `rememberCoroutineScope()`          | Composition position in Compose   | Leaves composition                 | Compose's Main     |
| `LaunchedEffect`                    | Compose side effect               | Key changes or leaves composition  | Same as above      |
| `GlobalScope`                       | Whole application process         | Never auto-cancelled               | `Default`          |

How to choose:

- Business logic, data loading → `viewModelScope` (most common). ViewModel survives configuration changes like screen rotation, so requests are not interrupted.
- UI-related work that should stop when the UI is destroyed → `lifecycleScope`.
- In Compose, responding to events such as clicks (showing a Snackbar, scrolling a list) → `rememberCoroutineScope()`.
- In Compose, "run automatically on entering a screen / when a value changes" → `LaunchedEffect(key)`.
- Work that must finish regardless of the page (uploads, sync) → an application-level Scope or WorkManager.

```kotlin
// ViewModel
class MyViewModel : ViewModel() {
    fun load() = viewModelScope.launch { ... }
}

// Compose: triggered by an event
val scope = rememberCoroutineScope()
Button(onClick = { scope.launch { listState.animateScrollToItem(0) } }) { Text("Back to top") }

// Compose: runs on enter
LaunchedEffect(userId) { vm.load(userId) }
```
