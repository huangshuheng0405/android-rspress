# ViewModel

`ViewModel` is an Android Jetpack architecture component for **storing and managing UI-related data** and **retaining it across configuration changes (rotation, language change, dark mode toggle)**.

It mainly solves two problems:

1. **Data loss on configuration change**: an Activity is destroyed and recreated on rotation, so member variables in it are lost.
2. **Mixed responsibilities**: stuffing network requests, data processing and UI logic into Activity/Fragment makes code bloated and hard to test.

## Lifecycle

The ViewModel's lifecycle is longer than the Activity/Fragment's:

```
Activity.onCreate()  ──► ViewModel created
   │
   │  Screen rotates → Activity destroyed and recreated
   │  ViewModel survives (same instance)
   ▼
Activity.finish() / user really leaves
   │
   ▼
ViewModel.onCleared()  ──► ViewModel destroyed
```

Key point: `onCleared()` is only called when the ViewModel's scope (`ViewModelStoreOwner`) ends; you can release resources there.

> Note: **ViewModels are also lost when the process is killed by the system**; use `SavedStateHandle` or persistent storage for that case.

## Usage

Define a ViewModel (with StateFlow):

```kotlin
class CounterViewModel : ViewModel() {

    private val _count = MutableStateFlow(0)         // read-write
    val count: StateFlow<Int> = _count.asStateFlow() // read-only; UI cannot modify

    fun increment() {
        _count.value += 1
    }
}
```

Obtain it in an Activity/Fragment:

```kotlin
class MainActivity : AppCompatActivity() {

    // androidx.activity delegate
    private val viewModel: CounterViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.count.collect { value ->
                    textView.text = value.toString()
                }
            }
        }

        button.setOnClickListener { viewModel.increment() }
    }
}
```

In Jetpack Compose:

```kotlin
@Composable
fun CounterScreen(viewModel: CounterViewModel = viewModel()) {
    val count by viewModel.count.collectAsStateWithLifecycle() // UI subscription

    Button(onClick = { viewModel.increment() }) {
        Text("Count: $count")
    }
}
```

### ViewModels with constructor parameters

When the constructor takes parameters, you need a `ViewModelProvider.Factory`:

```kotlin
class UserViewModel(private val repo: UserRepository) : ViewModel() { ... }

class UserViewModelFactory(private val repo: UserRepository)
    : ViewModelProvider.Factory {
    override fun <T : ViewModel> create(modelClass: Class<T>): T {
        return UserViewModel(repo) as T
    }
}

// usage
val viewModel: UserViewModel by viewModels { UserViewModelFactory(repo) }
```

Real projects more often use Hilt to simplify:

```kotlin
@HiltViewModel
class UserViewModel @Inject constructor(
    private val repo: UserRepository
) : ViewModel()

// Add @AndroidEntryPoint to the Activity/Fragment
private val viewModel: UserViewModel by viewModels()
```

### viewModelScope

ViewModel comes with `viewModelScope`, which cancels coroutines automatically when the ViewModel is cleared, avoiding memory leaks.

```kotlin
class NewsViewModel(private val repo: NewsRepository) : ViewModel() {

    private val _uiState = MutableStateFlow<UiState>(UiState.Loading)
    val uiState: StateFlow<UiState> = _uiState

    init { loadNews() }

    private fun loadNews() {
        viewModelScope.launch {
            _uiState.value = try {
                UiState.Success(repo.getNews())
            } catch (e: Exception) {
                UiState.Error(e.message)
            }
        }
    }
}

sealed interface UiState {
    object Loading : UiState
    data class Success(val data: List<News>) : UiState
    data class Error(val msg: String?) : UiState
}
```

### Data holders

|                   | LiveData            | StateFlow                                                 |
| ----------------- | ------------------- | --------------------------------------------------------- |
| Source            | Jetpack             | Kotlin coroutines                                         |
| Lifecycle aware   | Built-in            | Needs `repeatOnLifecycle` / `collectAsStateWithLifecycle`  |
| Initial value     | Optional            | Required                                                  |
| Operators         | Fewer               | Rich (map, combine, debounce, etc.)                       |
| Recommendation    | Common in old projects | **Recommended for new projects**                       |

## SharedFlow

`SharedFlow` is a **hot flow**: data is produced inside the flow regardless of whether there are subscribers. It naturally supports **one-to-many broadcast**: one value can be delivered to multiple subscribers at once.

The biggest difference from `StateFlow` is that it expresses **"something happened"**, not **"what the current state is"**. So it has no initial value, does not deduplicate, and does not retain history by default.

### Differences from StateFlow

|                | StateFlow                    | SharedFlow                              |
| -------------- | ---------------------------- | --------------------------------------- |
| Initial value  | Required                     | No such concept                         |
| Sticky (replay)| Yes, equivalent to `replay = 1` | Default `replay = 0`; new subscribers do not get old values |
| Deduplication  | Automatic `distinctUntilChanged` | None; equal values are emitted again |
| Current value  | Has `.value`                 | No `.value`                             |
| Typical use    | UI state (loading, list data) | One-off events (Toast, navigation, dialogs) |

### Basic usage

```kotlin
class LoginViewModel : ViewModel() {

    // replay = 0: new subscribers do not receive previously emitted events
    private val _events = MutableSharedFlow<LoginEvent>()
    val events: SharedFlow<LoginEvent> = _events.asSharedFlow() // read-only outside

    fun login(name: String) {
        viewModelScope.launch {
            _events.emit(LoginEvent.Loading)
            runCatching { repo.login(name) }
                .onSuccess { _events.emit(LoginEvent.Success(it.token)) }
                .onFailure { _events.emit(LoginEvent.Error(it.message)) }
        }
    }
}

sealed interface LoginEvent {
    data object Loading : LoginEvent
    data class Success(val token: String) : LoginEvent
    data class Error(val msg: String?) : LoginEvent
}
```

Collecting in the UI layer:

```kotlin
// Activity / Fragment
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.events.collect { event ->
            when (event) {
                is LoginEvent.Success -> navigateToHome()
                is LoginEvent.Error -> toast(event.msg)
                LoginEvent.Loading -> showLoading()
            }
        }
    }
}

// Compose
LaunchedEffect(Unit) {
    viewModel.events.collect { event -> /* handle event */ }
}
```

### Constructor parameters

`MutableSharedFlow<T>(replay, extraBufferCapacity, onBufferOverflow)`

| Parameter             | Default                  | Effect                                  |
| --------------------- | ------------------------ | --------------------------------------- |
| `replay`              | `0`                      | Replay the latest n values to new subscribers |
| `extraBufferCapacity` | `0`                      | Extra buffer slots beyond replay        |
| `onBufferOverflow`    | `BufferOverflow.SUSPEND` | Strategy when full: suspend / drop oldest / drop latest |

Practical effects of the three parameters:

- `replay = 0` + `extraBufferCapacity = 0` (default): `emit` suspends until all subscribers finish processing. There is **no buffering**, and events emitted with no subscribers are lost.
- To make `emit` non-blocking and use `tryEmit`: you must give it buffer, i.e. `replay + extraBufferCapacity > 0`; otherwise `tryEmit` mostly returns `false` and events are silently dropped.
- `onBufferOverflow` only takes effect when buffer capacity > 0; otherwise constructing `MutableSharedFlow` throws `IllegalArgumentException`.

### Pitfalls with one-off events

When using `SharedFlow` for Toast, Snackbar or navigation events, `replay` must stay `0`. Once set to `1` or more, after rotation or back-stack recreation new subscribers **receive old events again**, causing weird issues like "the Toast pops again after rotating" or "navigating to details again when going back".

Conversely, `replay = 0` has a cost: **events emitted with no subscribers are lost forever**. For example, emitting an error in `ViewModel.init` before the UI has started collecting loses the event.

If events must be guaranteed delivered (and consumed only once), `Channel` is a better fit:

|          | Channel                        | SharedFlow                       |
| -------- | ------------------------------ | -------------------------------- |
| Model    | One-to-one; consumed once      | One-to-many broadcast; each subscriber gets a copy |
| Lifecycle | Needs `close()`               | Follows its scope; no close concept |
| Use case | Strict one-off events (navigation, dialog) | Events multiple observers should see |

Common `Channel` pattern:

```kotlin
private val _events = Channel<LoginEvent>(Channel.BUFFERED)
val events = _events.receiveAsFlow()

// send
_events.send(LoginEvent.Error("Wrong account or password"))
```

> Rule of thumb: **state → StateFlow, broadcast → SharedFlow, one-off events → prefer Channel**.

## collectAsStateWithLifecycle

Difference from `collectAsState`:

`collectAsState` is platform-agnostic (in `compose-runtime`) and **is not lifecycle-aware**. Even when your Composable goes to the background and is not visible, it keeps collecting from the `Flow`. This wastes background resources and hurts performance.

`collectAsStateWithLifecycle` is designed for Android (in `lifecycle-runtime-compose`) and follows the host Activity/Fragment lifecycle. When the UI leaves the active state (background, rotation, navigating away), **collection pauses automatically**; when it returns to the foreground, collection resumes. This saves resources and avoids potential memory leaks.
