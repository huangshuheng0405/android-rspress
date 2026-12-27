# Kotlin Flow

`Flow` is an **asynchronous data stream** provided by Kotlin's coroutine library (`kotlinx.coroutines`): it can **emit multiple values over time**.

Comparison:

|                | Values returned       | Asynchronous?      | Example                                |
| -------------- | --------------------- | ------------------ | -------------------------------------- |
| Regular function | 1                   | No (blocks)        | `fun getUser(): User`                  |
| `suspend` function | 1                 | Yes                | `suspend fun getUser(): User`          |
| `List`         | Many, all at once     | No                 | `fun getUsers(): List<User>`           |
| **Flow**       | **Many, delivered over time** | **Yes**    | `fun observeUsers(): Flow<List<User>>` |

Typical scenarios:

- Automatic notifications when database data changes (Room, DataStore)
- Countdowns, periodic polling
- Live results from a search box
- WebSocket messages, sensor data
- Pushing UI state from ViewModel to the screen

In Android, DataStore's `data`, Room's `observeAll()` and ViewModel's `StateFlow` are all essentially Flows.

## Basic usage

Create and collect:

```kotlin
fun countdown(): Flow<Int> = flow {
    for (i in 3 downTo 1) {
        delay(1000)       // suspend functions can be called directly inside flow
        emit(i)           // emit a value
    }
}

// collect (consume)
lifecycleScope.launch {
    countdown().collect { value ->
        println(value)    // prints 3, 2, 1 one per second
    }
}
```

Three roles:

- **Producer**: `flow { emit(x) }`, responsible for emitting values
- **Intermediate operators**: `map`, `filter`, etc., transform the data
- **Consumer**: `collect`, actually receives the data

Common ways to create a Flow:

```kotlin
flow { emit(1); emit(2) }          // custom, most flexible
flowOf(1, 2, 3)                    // a fixed set of values
listOf(1, 2, 3).asFlow()           // convert a collection to Flow
callbackFlow { ... }               // convert callback-based APIs into Flow
```

## Cold flow

A regular `Flow` is a **cold flow**:

- **Without `collect`, the code inside never runs.**
- **Each collector triggers an independent execution.**

```kotlin
val f = flow {
    println("start producing")
    emit(1)
}

f.collect { }   // prints "start producing" once
f.collect { }   // prints "start producing" again (re-executed)
```

Think of it as "video on demand": each viewer starts playback from the beginning. The opposite is a **hot flow** (like a live stream, emitting whether anyone watches or not); `StateFlow` / `SharedFlow` in the next section are hot flows.

## Common operators

```kotlin
flowOf(1, 2, 3, 4, 5)
    .filter { it % 2 == 1 }        // filter: 1, 3, 5
    .map { it * 10 }               // transform: 10, 30, 50
    .take(2)                       // take the first 2: 10, 30
    .collect { println(it) }
```

| Operator                   | Purpose                                         |
| -------------------------- | ----------------------------------------------- |
| `map` / `filter`           | Transform / filter                              |
| `take` / `drop`            | Take the first N / drop the first N             |
| `onEach`                   | Side effect for each value (e.g. logging) without changing it |
| `distinctUntilChanged`     | Emit consecutive equal values only once         |
| `debounce`                 | Debounce: emit only after a quiet period (common in search boxes) |
| `combine` / `zip`          | Combine multiple Flows                          |
| `flatMapLatest`            | Cancel the previous inner Flow when a new value arrives (common in search suggestions) |
| `catch`                    | Catch upstream exceptions                       |
| `onStart` / `onCompletion` | Callbacks before start / after completion       |
| `flowOn`                   | Switch the thread of upstream execution         |
| `stateIn` / `shareIn`      | Convert a cold flow into a hot flow             |

Example: a search box

```kotlin
val query = MutableStateFlow("")

val results: StateFlow<List<Item>> = query
    .debounce(300)                          // search 300ms after typing stops
    .distinctUntilChanged()                 // do not search again if unchanged
    .flatMapLatest { keyword ->             // new search cancels the old request
        repo.search(keyword)                // returns Flow<List<Item>>
    }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
```

A few lines give you debouncing, deduplication and cancellation of stale requests — a Flow strength.

## Hot flows

### StateFlow

State:

```kotlin
private val _count = MutableStateFlow(0)       // must have an initial value
val count: StateFlow<Int> = _count.asStateFlow()

_count.value += 1                               // update
```

Characteristics:

- **Always has a current value** (readable via `.value`).
- New subscribers immediately receive the latest value.
- Built-in `distinctUntilChanged`: setting the same value does not emit again.
- Good for representing **UI state**.

### SharedFlow

Events:

```kotlin
private val _events = MutableSharedFlow<Event>()
val events: SharedFlow<Event> = _events.asSharedFlow()

viewModelScope.launch { _events.emit(Event.ShowToast("Saved")) }
```

Characteristics:

- No concept of a "current value"; does not replay history by default (`replay = 0`).
- No deduplication: every `emit` notifies subscribers.
- Good for **one-off events** (Toast, navigation), but note that events emitted with no subscribers are lost; use `Channel` or configure buffering if needed.

Collecting Flow safely in Android:

```kotlin
@Composable
fun Screen(vm: MyViewModel = hiltViewModel()) {
    val state by vm.uiState.collectAsStateWithLifecycle()
    // use state
}
```

`collectAsStateWithLifecycle()` **automatically stops collecting** when the screen goes to the background (below `STARTED`) and resumes when it returns to the foreground, avoiding wasted resources.
