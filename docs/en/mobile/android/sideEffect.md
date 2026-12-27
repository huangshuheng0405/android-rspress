# Side Effects

Composable functions are executed repeatedly and may be skipped or cancelled at any time, so **the function body should only describe the UI, not directly "do things"**. Making requests, writing to a database, showing a Toast or registering listeners are collectively called **side effects**; they must go through dedicated APIs so Compose knows when to run and when to clean them up.

A simple test: **would running this code twice cause a problem?** If yes, it belongs in an Effect.

## Execution timing overview

| API                      | Triggered when               | Can suspend | Auto cleanup                | Typical scenario                 |
| ------------------------ | ---------------------------- | ----------- | --------------------------- | -------------------------------- |
| `LaunchedEffect`         | Enters composition / key changes | Yes     | Cancelled on leaving or key change | Loading data, animations, delays |
| `rememberCoroutineScope` | When called manually         | Yes         | Cancelled when Composable leaves | Starting coroutines in click handlers |
| `DisposableEffect`       | Enters composition / key changes | No      | `onDispose` callback        | Register/unregister listeners, open/close resources |
| `SideEffect`             | After every successful recomposition | No   | None                        | Syncing state to non-Compose systems |
| `produceState`           | Enters composition / key changes | Yes     | Automatic                   | Converting callback APIs into State |
| `snapshotFlow`           | Observing state in a coroutine | —         | Follows its coroutine       | State → Flow for debounce/throttle |

## LaunchedEffect

Runs once when entering composition, and re-runs when the key changes.

```kotlin
@Composable
fun UserScreen(userId: String, viewModel: UserViewModel) {
    LaunchedEffect(userId) {
        viewModel.load(userId)   // reload when userId changes
    }
}
```

Its coroutine is tied to the Composable's lifecycle: **cancelled automatically when the Composable leaves composition**; when the key changes, the old coroutine is cancelled and a new one starts. So you can write `delay`, `await` and loops directly inside.

### Choosing keys

| Form                     | Behavior                         |
| ------------------------ | -------------------------------- |
| `LaunchedEffect(Unit)`   | Runs only once when entering composition |
| `LaunchedEffect(userId)` | Re-runs when `userId` changes    |
| `LaunchedEffect(a, b)`   | Re-runs when either key changes  |

Key point: **external parameters used inside the Effect must appear in the key**, otherwise changes will not re-run it.

```kotlin
// ❌ userId changes, but this does not reload
LaunchedEffect(Unit) { viewModel.load(userId) }

// ✅
LaunchedEffect(userId) { viewModel.load(userId) }
```

### Do not use it for click events

`LaunchedEffect` means "run on enter", while a click means "run when the user triggers it". Use `rememberCoroutineScope` for click logic.

## rememberCoroutineScope

Gets a coroutine scope with the **same lifecycle as the current Composable**, for starting coroutines manually in event callbacks.

```kotlin
val scope = rememberCoroutineScope()

Button(onClick = {
    scope.launch { /* coroutine triggered by click */ }
}) { Text("Load") }
```

- It does not run automatically; only when you call `launch`.
- When the Composable leaves composition, the scope is cancelled and unfinished coroutines end with it, no leaks.
- Division of labor with `LaunchedEffect`: **do on enter → LaunchedEffect, do on event → rememberCoroutineScope**.

## DisposableEffect

For side effects that must be paired: register → unregister, open → close.

```kotlin
DisposableEffect(lifecycleOwner) {
    val observer = LifecycleEventObserver { _, event -> ... }
    lifecycleOwner.lifecycle.addObserver(observer)

    onDispose {
        lifecycleOwner.lifecycle.removeObserver(observer)
    }
}
```

- `onDispose` **must be implemented**; it is the only guaranteed cleanup point.
- When the key changes, the old `onDispose` runs first, then the new Effect.
- Typical scenarios: `addObserver` / `removeObserver`, `registerReceiver` / `unregisterReceiver`, `MediaPlayer.release()`, camera `open` / `close`.

## SideEffect

Runs synchronously **after every successful recomposition**.

```kotlin
SideEffect {
    // Called after each successful recomposition; good for syncing Compose state to non-Compose systems
}
```

Use it when "the UI has been drawn according to the latest state; now tell the outside the same information", e.g. analytics, syncing to a third-party SDK, updating an external cache.

It cannot suspend, and should not modify state (which would trigger recomposition). In most cases you actually need `LaunchedEffect`; `SideEffect` is rarely used.

## produceState

Converts a callback-based, asynchronous data source into a `State`; internally it is a wrapped `LaunchedEffect`.

```kotlin
@Composable
fun userState(userId: String): State<User?> = produceState<User?>(initialValue = null, userId) {
    value = repo.loadUser(userId)     // suspend code can be written directly
}
```

- `initialValue` decides what is shown on the first frame.
- The following parameters (`userId` here) are keys; it re-runs when they change.
- Use `awaitDispose { }` when you need to unsubscribe during cleanup.

## snapshotFlow

Turns a `State` into a `Flow`, so you can use `debounce`, `distinctUntilChanged`, `map` and other operators in a coroutine to do "state changes → trigger a side effect once".

```kotlin
LaunchedEffect(listState) {
    snapshotFlow { listState.firstVisibleItemIndex }
        .distinctUntilChanged()
        .collect { index -> analytics.track("visible_index", index) }
}
```

It emits only when **the read State value actually changes**, much cleaner than polling inside `LaunchedEffect`.

## Common pitfalls

**1. Using `Unit` as key while depending on an external parameter**

```kotlin
// ❌ does not re-run when the parameter changes
LaunchedEffect(Unit) { viewModel.load(userId) }

// ✅
LaunchedEffect(userId) { viewModel.load(userId) }
```

**2. Using a stale lambda in a long-running Effect**

An Effect restarts only when its key changes, while the lambda is a new object on every recomposition. To get the latest callback without restarting, use `rememberUpdatedState` (see [State](./state.md)).

**3. Blocking IO without switching threads**

```kotlin
LaunchedEffect(id) {
    val data = withContext(Dispatchers.IO) { readFromDisk() }  // don't read files on the main thread
    ...
}
```

`LaunchedEffect` runs on `AndroidUiDispatcher.Main`, i.e. the main thread, by default.

**4. Forgetting `onDispose` causing listener leaks**

Registration in `DisposableEffect` must have a matching unregistration, otherwise callbacks keep firing after the page exits — minor errors or serious memory leaks.

**5. Calling `launch` directly in a Composable body**

```kotlin
// ❌ starts a new coroutine on every recomposition
val scope = rememberCoroutineScope()
scope.launch { ... }
```

`rememberCoroutineScope()` may be in the function body, but `launch` must happen in an event callback or Effect.

## How to choose

- Load on entering the page / redo when parameters change → `LaunchedEffect`
- Triggered by user click or scroll → `rememberCoroutineScope`
- Register and unregister must pair → `DisposableEffect`
- Sync to external systems after each recomposition → `SideEffect`
- Callback API → observable state → `produceState`
- Watch state changes then do something → `snapshotFlow`

> One sentence: **one-off "doing things" → Effect, event-triggered → scope, paired operations → DisposableEffect.**
