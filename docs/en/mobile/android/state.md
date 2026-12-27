# State

"State" in Compose means **observable data that can trigger recomposition**. Changing an ordinary variable does not notify Compose; only changes to `State`-typed data tell Compose to re-execute the functions that read it.

## What State is

`State<T>` is a read-only interface with just a `.value`; `MutableState<T>` adds writability on top.

```kotlin
val count = mutableStateOf(0)   // MutableState<Int>

Text("${count.value}")          // read → subscribe: when count changes, the function containing this Text recomposes
count.value = 1                 // write → trigger recomposition
```

The key mechanism is **reading subscribes**: while executing a Composable, Compose records "who read which State"; when that State changes, only the parts that read it recompose.

Under the hood is the Snapshot system: multiple writes within one frame are merged and committed together, so reads within one recomposition see consistent data and never a half-updated value.

## Creating state

| API                         | Return type              | Description                                                              |
| --------------------------- | ------------------------ | ------------------------------------------------------------------------ |
| `mutableStateOf(0)`         | `MutableState<Int>`      | Generic form, boxes primitives                                           |
| `mutableIntStateOf(0)`      | `MutableIntState`        | Primitive-specific, avoids boxing; `Long`/`Float`/`Double`/`Boolean` have equivalents |
| `mutableStateListOf<T>()`   | `SnapshotStateList<T>`   | Observable list; additions/removals/changes trigger recomposition        |
| `mutableStateMapOf<K, V>()` | `SnapshotStateMap<K, V>` | Observable Map                                                           |

**Prefer the specialized versions** (`mutableIntStateOf` etc.) in new code to avoid boxing overhead.

## The remember family

State objects must survive across recompositions; otherwise each recomposition creates a new one and the value is lost.

### remember

```kotlin
var count by remember { mutableIntStateOf(0) }
```

Remembers only **across recompositions**. On rotation or Activity recreation, `remember` loses its value.

### remember(key)

Recomputes when the key changes; good for derived data:

```kotlin
val formatted = remember(user.id) { formatUser(user) }
```

If `user.id` does not change, no recomputation; when it changes, the old result is discarded and recomputed.

### rememberSaveable

For surviving configuration changes and even process recreation:

```kotlin
var keyword by rememberSaveable { mutableStateOf("") }
```

|                         | `remember`    | `rememberSaveable`                |
| ----------------------- | ------------- | --------------------------------- |
| Across recomposition    | ✅            | ✅                                |
| Across configuration changes (rotation) | ❌ | ✅                            |
| Across process recreation | ❌          | ✅ (saved into Bundle)            |
| Storage                 | Inside Compose | `SavedStateRegistry` / Bundle    |
| Best for                | Temporary UI state | Input text, switches, scroll position |

Only suitable for **small, serializable** data. When data grows or logic gets complex, move it into a ViewModel.

### rememberUpdatedState

To get the **latest** lambda inside a long-running Effect without restarting the Effect when it changes:

```kotlin
@Composable
fun Timer(onTimeout: () -> Unit) {
    val currentOnTimeout by rememberUpdatedState(onTimeout)

    LaunchedEffect(Unit) {          // starts only once
        delay(1000)
        currentOnTimeout()          // calls the latest onTimeout
    }
}
```

If you write `LaunchedEffect(onTimeout)` directly, the callback is a new object on every recomposition, so the Effect is repeatedly cancelled and restarted.

## State Hoisting

"Hoist" state out of a Composable to its caller, making the Composable stateless.

```kotlin
// ❌ Stateful: manages text itself; outside cannot access it, hard to preview and test
@Composable
fun SearchBar() {
    var text by remember { mutableStateOf("") }
    OutlinedTextField(value = text, onValueChange = { text = it })
}

// ✅ Stateless: state and events are passed in from outside
@Composable
fun SearchBar(
    query: String,                         // state flows down
    onQueryChange: (String) -> Unit,       // events flow up
    modifier: Modifier = Modifier
) {
    OutlinedTextField(value = query, onValueChange = onQueryChange, modifier = modifier)
}
```

The standard pattern is `value` + `onValueChange`; for boolean controls use `checked` + `onCheckedChange`.

**Why hoist:**

- **Single source of truth**: only one copy of state; parent and child cannot drift apart.
- **Reusable**: `SearchBar` is no longer tied to specific state; it works for search history, filters, etc.
- **Testable and previewable**: pass arguments directly to render any case; `@Preview` needs no ViewModel.
- **Can move up to ViewModel**: one more step up becomes `StateFlow`, surviving configuration changes.

**How high to hoist:** to the **nearest common parent of all Composables that need to read it**. If used in one place, keep it local (hoisting is not always better); if shared across screens, move it to the ViewModel.

State flows down, events flow up: that is **unidirectional data flow**.

## State holders

Scattering several related states bloats function signatures. Bundle UI state in one data class:

```kotlin
data class UiState(
    val loading: Boolean = false,
    val items: List<Item> = emptyList(),
    val error: String? = null
)

@Composable
fun ListScreen(state: UiState, onRetry: () -> Unit) {
    when {
        state.loading -> Loading()
        state.error != null -> ErrorView(state.error, onRetry)
        else -> ItemList(state.items)
    }
}
```

Such a `UiState` is usually provided by a `StateFlow` in a ViewModel; see [ViewModel](./viewModel.md).

## derivedStateOf

When "a dependency changed but the computed result did not", `derivedStateOf` avoids unnecessary recomposition.

```kotlin
val listState = rememberLazyListState()

// recomposes only when the boolean flips, not on every scroll
val showButton by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 0 }
}

if (showButton) {
    ScrollToTopButton { scope.launch { listState.animateScrollToItem(0) } }
}
```

Without `derivedStateOf`, every change of `firstVisibleItemIndex` recomposes the places that read it.

## Common pitfalls

**1. Mutating a List in place does not trigger recomposition**

```kotlin
// ❌ list content changed, but the State object did not; Compose doesn't know
var items by remember { mutableStateOf(mutableListOf<String>()) }
items.add("new")

// ✅ either replace with a new list (data class / immutable collection style)
items = items + "new"

// ✅ or use an observable collection
val items = remember { mutableStateListOf<String>() }
items.add("new")
```

**2. Where you read state determines the recomposition scope**

```kotlin
// ❌ read at the parent level; scrolling recomposes the whole parent function
val offset = listState.firstVisibleItemScrollOffset
Box(Modifier.offset(y = (-offset).dp)) { LazyColumn(state = listState) { ... } }

// ✅ defer the read into a lambda, so only the layout phase needs it
Box(Modifier.offset { IntOffset(0, -listState.firstVisibleItemScrollOffset) }) {
    LazyColumn(state = listState) { ... }
}
```

**3. Do not write state in a Composable body**

```kotlin
// ❌ writes state during recomposition → infinite recomposition
@Composable
fun Bad() {
    var count by remember { mutableIntStateOf(0) }
    count++
}
```

State writes belong in event callbacks or Effects.

**4. `by` must be used with `var`**

```kotlin
var count by remember { mutableIntStateOf(0) }          // ✅
val count by remember { mutableIntStateOf(0) }          // ❌ compile error: val cannot delegate to a mutable property
```

**5. Keep objects immutable when passing them**

Use `val` fields in `data class`, and replace the whole object when changing state (`state.copy(x = 1)`). In-place mutation of mutable objects goes unnoticed by Compose.
