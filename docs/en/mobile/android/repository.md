# Repository

A `Repository` is not a framework component — it has no base class and no annotations; it is just **an ordinary class**. Its only job is to **hide "where the data comes from" and expose only "what data is needed" upward**.

Remember one sentence: **ViewModel only talks to Repository, never directly to Retrofit or Room.**

## Why it exists

Suppose you are building a notes app. Without a Repository, the code usually looks like this:

```kotlin
class NoteViewModel(
    private val api: NoteApi,
    private val dao: NoteDao
) : ViewModel() {

    fun load() {
        viewModelScope.launch {
            val cached = dao.getAll()          // query database first
            if (cached.isEmpty()) {
                val remote = api.getNotes()    // request network if empty
                dao.insertAll(remote)          // write back to database
                _notes.value = remote
            } else {
                _notes.value = cached
            }
        }
    }
}
```

It works, but the problems are all hidden inside:

- **The ViewModel knows too much.** It depends on both network and database, and must know the caching policy "query DB first, request when empty".
- **Hard to test.** To test UI logic, you must mock both `NoteApi` and `NoteDao`.
- **Logic gets duplicated.** Another `SearchViewModel` also needs "local first, then network", so this code is copied again.
- **Hard to change.** If one day you swap Retrofit for Ktor or Room for SQLDelight, every ViewModel must change.

A Repository extracts that "data fetching logic" into a separate class.

## After adding Repository

```kotlin
class NoteRepository(
    private val api: NoteApi,
    private val dao: NoteDao
) {
    // expose only this to the upper layer: here is the note stream you asked for
    fun observeNotes(): Flow<List<NoteEntity>> = dao.observeAll()

    // refresh: pull latest data from network, write to database
    suspend fun refresh() = runCatching {
        val remote = api.getNotes()
        dao.replaceAll(remote.map { it.toEntity() })
    }
}
```

The ViewModel becomes:

```kotlin
class NoteViewModel(private val repo: NoteRepository) : ViewModel() {

    val notes = repo.observeNotes()
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())

    fun refresh() {
        viewModelScope.launch { repo.refresh() }
    }
}
```

By comparison: the ViewModel now **does not know** whether data comes from network or database, nor whether there is a cache — it only turns data into UI state.

## Its place in the architecture

```
Compose UI          only draws the UI and reports events upward
    ↓ state / events
ViewModel           holds UI state, handles interaction, calls Repository
    ↓ needs data
Repository          decides where data comes from: network? database? memory? cache?
    ↓
Remote（Retrofit）  ←→  Local（Room / DataStore）
```

Each layer only knows the layer directly below it:

- UI does not know Repository; it only knows the state exposed by ViewModel.
- ViewModel does not know Retrofit / Room; it only knows Repository.
- Repository is the only place that knows both network and database.

So swapping implementations inside any layer requires no changes above.

## What it should and should not do

**Should do:**

| Responsibility       | Description                                                    |
| -------------------- | -------------------------------------------------------------- |
| Choose data sources  | Whether to read cache first or request network first           |
| Implement caching    | Write to DB after a successful request, decide cache expiry    |
| Merge sources        | Combine local and network data (`combine`)                     |
| Model mapping        | Convert network DTO and database Entity into models for the UI |
| Unified error handling | Convert exceptions into `Result` or custom error types       |

**Should not do:**

| Anti-pattern                            | Reason                                                          |
| --------------------------------------- | --------------------------------------------------------------- |
| Hold `StateFlow<UiState>` / `LiveData`  | UI state is the ViewModel's job; Repository should not know what the UI looks like |
| Handle click events                     | It does not know "clicks", only data operations like "refresh" / "delete" |
| Hold `Activity` / `Fragment` / `View`   | Causes memory leaks. When Context is needed, pass only `applicationContext` |
| Hold a reference to ViewModel           | Same as above, and the direction is reversed                    |
| Stuff everything in, becoming thousands of lines | Split by business: `NoteRepository`, `UserRepository`, `SettingsRepository` |

A simple test: **can this class run without an Android UI?** If yes, it looks like a Repository.

## Caching strategies

This is the biggest reason Repository exists, and a common interview topic. Three common strategies:

| Strategy          | Behavior                                        | Suitable                                     |
| ----------------- | ----------------------------------------------- | -------------------------------------------- |
| Network first     | Request first; fall back to local cache on failure | Time-sensitive data where latency is acceptable (news, prices) |
| Local first       | Show local immediately, refresh silently in background | Most list screens (notes, messages, products) |
| Local only        | Network only writes to DB; UI only reads DB     | Offline-first apps; Google's official recommendation |

### Offline-first pattern

Idea: **the database is the single source of truth; the network only writes into the database.**

```kotlin
class NoteRepository(
    private val api: NoteApi,
    private val dao: NoteDao
) {
    // UI only observes this stream; DB changes push automatically
    fun observeNotes(): Flow<List<NoteEntity>> = dao.observeAll()

    // network success → write DB → Room notifies the Flow above automatically
    suspend fun refresh(): Result<Unit> = runCatching {
        val remote = api.getNotes()
        dao.replaceAll(remote.map { it.toEntity() })
    }
}
```

Benefits:

- Works offline; the UI never goes blank.
- No need to manually "merge" network and local results in the UI; there is only one copy of data.
- Network failure does not affect displaying existing data; errors only indicate "refresh failed".

In the ViewModel you only need:

```kotlin
init { refresh() }   // fetch once on entering the screen

fun refresh() = viewModelScope.launch {
    val result = repo.refresh()
    if (result.isFailure) {
        _toast.emit("Refresh failed, check your network")
    }
}
```

### Merging two sources

Some cases genuinely need "network + local" together, e.g. local favorite flags and the latest network titles:

```kotlin
fun observeNotes(): Flow<List<Note>> =
    combine(dao.observeAll(), api.observeRemote()) { local, remote ->
        local.map { entity ->
            val remoteItem = remote.find { it.id == entity.id }
            Note(
                id = entity.id,
                title = remoteItem?.title ?: entity.title,
                favorite = entity.favorite
            )
        }
    }
```

If the "read-only database" approach above works, do not use `combine` — more merge logic means more bugs.

## Model mapping

Data looks different in three places; put the conversions in Repository:

```kotlin
// network layer: backend uses snake_case fields, timestamp is a string
data class NoteDto(
    val id: Long,
    val title: String,
    @SerialName("updated_at") val updatedAt: String
)

// database layer: column names with underscores, time stored as Long
@Entity(tableName = "notes")
data class NoteEntity(
    @PrimaryKey val id: Long,
    val title: String,
    val updatedAt: Long
)

// UI layer: only cares about what to display
data class Note(val id: Long, val title: String, val updatedAt: Long)
```

Write conversion functions as extension functions:

```kotlin
fun NoteDto.toEntity() = NoteEntity(
    id = id,
    title = title,
    updatedAt = Instant.parse(updatedAt).toEpochMilli()
)

fun NoteEntity.toNote() = Note(id = id, title = title, updatedAt = updatedAt)
```

In small projects the `Note` domain model can be skipped, handing `NoteEntity` directly to the UI. That saves code at the cost of UI code changing whenever the DB schema changes.

## Interface + implementation

Small projects can just write `class NoteRepository`. As projects grow, an interface first is recommended:

```kotlin
interface NoteRepository {
    fun observeNotes(): Flow<List<Note>>
    suspend fun refresh(): Result<Unit>
    suspend fun add(title: String): Result<Unit>
}

class DefaultNoteRepository(
    private val api: NoteApi,
    private val dao: NoteDao
) : NoteRepository {
    override fun observeNotes() = dao.observeAll().map { list -> list.map { it.toNote() } }
    // ...
}
```

The benefit is that tests can plug in a fake implementation without real network or database:

```kotlin
class FakeNoteRepository : NoteRepository {
    private val notes = MutableStateFlow<List<Note>>(emptyList())
    override fun observeNotes() = notes
    override suspend fun refresh(): Result<Unit> = Result.success(Unit)
    override suspend fun add(title: String): Result<Unit> {
        notes.value = notes.value + Note(1, title, 0)
        return Result.success(Unit)
    }
}
```

## Providing with Hilt

Repositories are usually **singletons** (they are stateless, holding only api and dao). With Hilt:

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object DataModule {

    @Provides
    @Singleton
    fun provideNoteRepository(api: NoteApi, dao: NoteDao): NoteRepository =
        DefaultNoteRepository(api, dao)
}
```

Inject directly in ViewModel; no manual `new`:

```kotlin
@HiltViewModel
class NoteViewModel @Inject constructor(
    private val repo: NoteRepository
) : ViewModel()
```

Without Hilt, assemble it once manually; do not create a new one in every ViewModel.

## Common pitfalls

**1. Letting Repository return `UiState`**

```kotlin
// ❌ this describes the UI, not the data
suspend fun load(): UiState<List<Note>>
```

Repository returns **data**; `UiState` is assembled by the ViewModel. Otherwise a different UI (say a home-screen widget) would need another Repository.

**2. Letting network exceptions propagate**

`IOException` / `HttpException` thrown to the ViewModel force the UI layer either to crash or to `try/catch` everywhere. Convert to `Result` uniformly in Repository:

```kotlin
suspend fun refresh(): Result<Unit> = runCatching { ... }
```

**3. Passing `Context` in and storing it as a field**

```kotlin
// ❌ passing an Activity leaks it
class NoteRepository(private val context: Context)
```

When Context is really needed (e.g. opening DataStore), use only `applicationContext`, and preferably obtain the DataStore instance before constructing the Repository.

**4. Using `viewModelScope` in Repository**

`viewModelScope` belongs to the ViewModel. Repository methods should be `suspend` or return `Flow`, letting the caller decide which scope to run in.

**5. One Repository for all business**

An `AppRepository` containing users, notes, settings, payments... becomes unmaintainable. Split along business boundaries.

**6. Putting caching policy in the ViewModel**

Logic like "check local first, request when empty" scattered across ViewModels means changing one place misses another. It belongs in Repository.

## Summary

- Repository = **an abstraction layer over data sources**, an ordinary class with no special API.
- Its value: **ViewModel does not need to know whether data comes from network or database**.
- The most common pattern is **offline-first**: network writes to DB, UI reads DB, one copy of data.
- The test for whether something belongs in Repository: **is it "fetching/storing data"?** Yes → put it there; describing the UI → no.

Related pages: [ViewModel](./viewModel.md), [Local storage](./store.md), [Network](./network.md)
