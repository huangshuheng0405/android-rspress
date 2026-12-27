# Local Storage

| Option                | Best for                                    | Characteristics                                  |
| --------------------- | ------------------------------------------- | ------------------------------------------------ |
| **DataStore**         | settings, switches, small key-value data    | coroutines/Flow, async, transaction-safe; replaces SharedPreferences |
| **Room**              | structured, relational data (lists, cache, offline data) | SQLite wrapper, compile-time SQL checks, Flow support |
| **File storage**      | images, audio/video, JSON, downloads        | internal and external storage                    |
| **SharedPreferences** | legacy key-value data                       | no longer recommended for new projects           |
| **Android Keystore**  | encryption of sensitive data like keys/tokens | keys live in the system secure area, non-exportable |

## DataStore

`DataStore` is Jetpack's **asynchronous, transaction-safe small-data storage solution**, replacing `SharedPreferences`. It is based on **Kotlin coroutines + Flow** and stores data as a file in the app's private directory (`files/datastore`).

Good for:

- User settings (dark mode, language, font size)
- Login state flags, whether onboarding has been seen
- A small amount of cleanup data

**Not suitable for**: large data, data that needs querying/sorting/joins, high-frequency writes — use Room for those.

Two types:

|                     | Preferences DataStore | Proto DataStore                    |
| ------------------- | --------------------- | ---------------------------------- |
| Data form           | key-value pairs       | custom data class (strongly typed) |
| Schema needed       | no                    | yes (Protobuf or custom Serializer) |
| Type safety         | via Key type constraints | compile-time strong typing      |
| Best for            | scattered simple settings | a structured group of settings |
| Learning curve      | low                   | medium                             |

### Preferences DataStore

Most common.

#### Dependency

```kotlin
implementation("androidx.datastore:datastore-preferences:$datastore_version")
```

#### Creating the instance

Use a property delegate declared at file top level:

```kotlin
val Context.settingsDataStore: DataStore<Preferences> by preferencesDataStore(name = "settings")
```

`name = "settings"` creates the file `/data/data/<package>/files/datastore/settings.preferences_pb`.

> Important: **a file can only have one DataStore instance per process**, otherwise `IllegalStateException`. A top-level delegate or a DI singleton guarantees this.

#### Defining Keys

Keys are typed; different types use different factory functions:

```kotlin
object PrefKeys {
    val DARK_MODE = booleanPreferencesKey("dark_mode")
    val USERNAME = stringPreferencesKey("username")
    val LAUNCH_COUNT = intPreferencesKey("launch_count")
    val LAST_SYNC = longPreferencesKey("last_sync")
    val FONT_SCALE = floatPreferencesKey("font_scale")
    val TAGS = stringSetPreferencesKey("tags")
}
```

Supported types: `Int`, `Long`, `Float`, `Double`, `Boolean`, `String`, `Set<String>`. **Custom objects and Lists are not supported**; convert to a JSON string if needed, though Proto DataStore or Room is recommended for those cases.

#### Reading

`dataStore.data` is a `Flow<Preferences>` that re-emits on every data change:

```kotlin
val darkModeFlow: Flow<Boolean> = context.settingsDataStore.data
    .catch { e ->
        // on file read errors emit a default instead of crashing the Flow
        if (e is IOException) emit(emptyPreferences()) else throw e
    }
    .map { prefs -> prefs[PrefKeys.DARK_MODE] ?: false }
```

To read the current value once:

```kotlin
val current = context.settingsDataStore.data.first()[PrefKeys.DARK_MODE] ?: false
```

> Note: do not use `runBlocking` to read DataStore on the main thread; the first read loads a disk file and can jank or ANR.

#### Writing

`edit` is a suspend function that switches to an IO thread internally; **the whole change is an atomic transaction**:

```kotlin
suspend fun setDarkMode(enabled: Boolean) {
    context.settingsDataStore.edit { prefs ->
        prefs[PrefKeys.DARK_MODE] = enabled
    }
}

// change multiple values: all succeed or all fail
context.settingsDataStore.edit { prefs ->
    prefs[PrefKeys.USERNAME] = "Tom"
    prefs[PrefKeys.LAUNCH_COUNT] = (prefs[PrefKeys.LAUNCH_COUNT] ?: 0) + 1
}

// delete
context.settingsDataStore.edit { it.remove(PrefKeys.USERNAME) }
context.settingsDataStore.edit { it.clear() }
```

Inside `edit`, the lambda reads the latest value, so "read-modify-write" operations like counters are **thread-safe** — an advantage over SharedPreferences.

### Proto DataStore

When you have a structured group of settings, it is cleaner than scattered Keys. Protobuf is officially supported, but you can also use **Kotlin Serialization (JSON)** with a custom `Serializer`, avoiding `.proto` and staying lightweight.

#### Dependency

```kotlin
implementation("androidx.datastore:datastore:$datastore_version")
implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:$serialization_version")
// and enable the kotlin-serialization plugin
```

#### Defining the data class and Serializer

```kotlin
@Serializable
data class UserSettings(
    val darkMode: Boolean = false,
    val language: String = "zh",
    val fontScale: Float = 1f,
    val favoriteIds: List<Int> = emptyList()    // supports List, impossible with Preferences
)

object UserSettingsSerializer : Serializer<UserSettings> {

    override val defaultValue: UserSettings = UserSettings()

    override suspend fun readFrom(input: InputStream): UserSettings =
        try {
            Json.decodeFromString(
                UserSettings.serializer(),
                input.readBytes().decodeToString()
            )
        } catch (e: SerializationException) {
            throw CorruptionException("Failed to read UserSettings", e)
        }

    override suspend fun writeTo(t: UserSettings, output: OutputStream) {
        output.write(
            Json.encodeToString(UserSettings.serializer(), t).encodeToByteArray()
        )
    }
}
```

Throwing `CorruptionException` on read errors lets a `corruptionHandler` reset to defaults.

#### Creation and usage

```kotlin
val Context.userSettingsStore: DataStore<UserSettings> by dataStore(
    fileName = "user_settings.json",
    serializer = UserSettingsSerializer
)
```

```kotlin
// read: data is already UserSettings
val settingsFlow: Flow<UserSettings> = context.userSettingsStore.data

// write: updateData; use copy for immutable objects
suspend fun setDarkMode(enabled: Boolean) {
    context.userSettingsStore.updateData { it.copy(darkMode = enabled) }
}
```

## Room

| Feature            | DataStore                         | Room                           |
| ------------------ | --------------------------------- | ------------------------------ |
| Data types         | key-value (simple types + JSON string) | relational (tables, rows, columns) |
| Querying           | read by Key only                  | SQL queries, sorting, filtering |
| Data volume        | small (settings, tokens)          | large (chat history, article lists) |
| Complex relations  | not supported                     | multi-table joins              |
| Learning cost      | low                               | medium (SQL + annotations)     |
| Typical scenarios  | user info, search history         | chat history, article lists, offline cache |

`Room` is Jetpack's **ORM (object-relational mapping)** layer on top of SQLite: describe table structures as annotated Kotlin classes, and Room generates implementations and validates SQL **at compile time**. Wrong field names or SQL syntax fail the build instead of crashing at runtime.

Good for structured data that needs querying/sorting/filtering, table joins and large volumes: chat history, article lists, offline cache, playback history.

### Add dependencies

```kotlin
plugins {
    id("com.google.devtools.ksp") version "2.0.21-1.0.28"
}

dependencies {
    implementation("androidx.room:room-runtime:$room_version")
    ksp("androidx.room:room-compiler:$room_version")
}
```

Two notes:

- The `ksp` version must match the Kotlin version (format `<Kotlin version>-<KSP version>`); mismatch fails the build.
- On 2.6.x and earlier you also needed `androidx.room:room-ktx` for coroutines and Flow; **since 2.7.0 ktx is merged into `room-runtime`**, no need to add it.

### The triad

#### Entity: table structure

```kotlin
@Entity(tableName = "notes")
data class NoteEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val title: String,
    val content: String,
    @ColumnInfo(name = "created_at") val createdAt: Long = System.currentTimeMillis()
)
```

- The class name is the table name by default; `tableName` overrides it.
- For auto-increment primary keys give `id` a default `0`; the real id is generated by Room on insert.
- When fields are camelCase and columns snake_case, map with `@ColumnInfo(name = ...)`.
- Field types are limited (primitives, `String`, `ByteArray`, etc.); other types need a `TypeConverter`.

#### Dao: data access

```kotlin
@Dao
interface NoteDao {

    // Returns Flow: whenever table data changes, the Flow re-emits automatically
    @Query("SELECT * FROM notes ORDER BY created_at DESC")
    fun observeAll(): Flow<List<NoteEntity>>

    @Query("SELECT * FROM notes WHERE id = :id")
    suspend fun findById(id: Long): NoteEntity?

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(note: NoteEntity): Long      // returns the new rowId

    @Update
    suspend fun update(note: NoteEntity)

    @Delete
    suspend fun delete(note: NoteEntity)

    @Query("DELETE FROM notes WHERE id = :id")
    suspend fun deleteById(id: Long)
}
```

- `@Insert` / `@Update` / `@Delete` are convenience annotations; for conditional batch operations write SQL with `@Query`.
- **Write operations always use `suspend`**; Room switches to its own thread pool internally, no need to wrap with `withContext(Dispatchers.IO)`.
- Queries returning `Flow<T>` are cold: no query without a subscriber; with a subscriber they run and push new results when tables change.

#### Database: entry point

```kotlin
@Database(entities = [NoteEntity::class], version = 1, exportSchema = true)
abstract class AppDatabase : RoomDatabase() {
    abstract fun noteDao(): NoteDao

    companion object {
        @Volatile private var INSTANCE: AppDatabase? = null

        fun get(context: Context): AppDatabase =
            INSTANCE ?: synchronized(this) {
                INSTANCE ?: Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "app.db"
                ).build().also { INSTANCE = it }
            }
    }
}
```

`exportSchema = true` exports the schema as JSON for writing migrations and tests. The database instance must be a **singleton**; opening the same file multiple times is expensive. With Hilt, just provide it with `@Provides @Singleton` instead of hand-writing a singleton.

### Wiring into Repository / ViewModel

```kotlin
class NoteRepository(private val dao: NoteDao) {
    val notes: Flow<List<NoteEntity>> = dao.observeAll()

    suspend fun add(title: String, content: String) =
        dao.insert(NoteEntity(title = title, content = content))
}
```

```kotlin
class NoteViewModel(private val repo: NoteRepository) : ViewModel() {
    val notes = repo.notes.stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000),
        initialValue = emptyList()
    )
}
```

`stateIn` converts a cold flow into a `StateFlow`; `WhileSubscribed(5_000)` stops collecting 5 seconds after the UI is invisible, avoiding DB queries in the background.

### Table relations

One-to-many with foreign keys + `@Relation`:

```kotlin
@Entity
data class Author(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val name: String
)

@Entity(
    foreignKeys = [
        ForeignKey(
            entity = Author::class,
            parentColumns = ["id"],
            childColumns = ["authorId"],
            onDelete = ForeignKey.CASCADE
        )
    ],
    indices = [Index("authorId")]      // always index foreign key columns
)
data class Book(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val authorId: Long,
    val title: String
)

data class AuthorWithBooks(
    @Embedded val author: Author,
    @Relation(parentColumn = "id", entityColumn = "authorId")
    val books: List<Book>
)
```

Queries returning this combined object must have `@Transaction` so both tables are read at the same point in time:

```kotlin
@Transaction
@Query("SELECT * FROM Author")
fun observeAuthorsWithBooks(): Flow<List<AuthorWithBooks>>
```

### TypeConverter

Types Room does not understand — `Date`, `List<String>`, enums — must be converted to storable types:

```kotlin
class Converters {
    @TypeConverter
    fun fromStringList(value: List<String>): String = value.joinToString("|")

    @TypeConverter
    fun toStringList(value: String): List<String> =
        if (value.isEmpty()) emptyList() else value.split("|")
}
```

Attach to the Database to apply globally:

```kotlin
@Database(entities = [NoteEntity::class], version = 1)
@TypeConverters(Converters::class)
abstract class AppDatabase : RoomDatabase()
```

You can also serialize whole objects to JSON with `kotlinx.serialization`, good for many fields or frequently changing structures.

### Migrations

Changing the schema requires bumping `version` and providing a migration, otherwise runtime throws `IllegalStateException`.

```kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE notes ADD COLUMN pinned INTEGER NOT NULL DEFAULT 0")
    }
}

Room.databaseBuilder(context, AppDatabase::class.java, "app.db")
    .addMigrations(MIGRATION_1_2)
    .build()
```

`fallbackToDestructiveMigration()` is convenient but **drops and recreates the database**; use only during development and remove before release.

### Common pitfalls

**1. Querying on the main thread crashes**

Non-`suspend`, non-`Flow` Dao methods run synchronously on the calling thread; calling them on the main thread throws. Use `suspend` or `Flow` uniformly.

**2. Thinking you need to switch to IO yourself**

`suspend` Dao methods already run on Room's query thread pool; wrapping in `withContext(Dispatchers.IO)` is redundant.

**3. Returning a `Flow` without subscribing**

`Flow` is cold: `observeAll()` only creates a stream object; without `collect` / `stateIn` no query runs.

**4. Putting types Room doesn't know in entities**

Compile error `Cannot figure out how to save this field`; add a `TypeConverter`.

**5. Forgetting to index foreign key columns**

Without an index on `@ForeignKey`'s `childColumns`, join queries degrade to full table scans and get very slow with data growth.

**6. New `databaseBuilder` instance each time**

Multiple instances on the same database file cannot see each other's transactions and may crash. Guarantee a single instance via singleton or Hilt.

## Storage locations

### Overall layout

Android is based on Linux and is divided into several areas:

```
/data                          ← userdata partition (user data area)
 ├─ /data/data/<package>/      ← app private directory (internal storage)
 ├─ /data/user/0/<package>/    ← same as above (actual path; /data/data is a link to it)
 └─ /data/media/0/             ← real location of shared storage

/storage/emulated/0/           ← the "phone storage" users see (shared storage)
/sdcard                        ← shortcut pointing to the above
```

### App private directory

Path: `/data/data/<package>/` (`/data/user/<userId>/<package>/` for multi-user)

```
/data/data/com.example.app/
 ├─ files/            ← context.filesDir
 ├─ cache/            ← context.cacheDir
 ├─ databases/        ← Room / SQLite database files
 │    ├─ app.db
 │    ├─ app.db-wal   ← write-ahead log
 │    └─ app.db-shm
 ├─ shared_prefs/     ← SharedPreferences XML files
 │    └─ old_prefs.xml
 └─ datastore/        ← DataStore files
      └─ settings.preferences_pb
```

Mapping:

| Solution                | Actual file                                                                 |
| ----------------------- | --------------------------------------------------------------------------- |
| Room                    | `databases/xxx.db` (SQLite file)                                            |
| DataStore (Preferences) | `files/datastore/xxx.preferences_pb` (Protobuf binary). Note it is under `files/` |
| DataStore (Proto)       | the filename you specify under `files/datastore/`                           |
| SharedPreferences       | `shared_prefs/xxx.xml`                                                      |
| `filesDir` / `cacheDir` | `files/`, `cache/`                                                          |

Key points:

- Each app has an independent Linux user ID (UID); the directory is owned by that UID, so other apps **cannot read it**. That is "sandbox isolation".
- Uninstalling the app or tapping "Clear data" deletes the whole directory.

### Shared storage

Path: `/storage/emulated/0/`, for example:

```
/storage/emulated/0/
 ├─ DCIM/          ← camera photos
 ├─ Pictures/      ← images
 ├─ Download/      ← downloads
 ├─ Documents/
 ├─ Music/
 └─ Android/data/  ← per-app external storage directories
```

Images and videos written via MediaStore land here. They **are not deleted** when the app is uninstalled.

## Case study

Here is a Todo example.

```kotlin title="TodoPreference.kt"
// Step 1: add @Serializable to TodoItem
@Serializable
data class TodoItem(
    val id: String = java.util.UUID.randomUUID().toString(),
    val text: String,
    val isDone: Boolean = false
)

// Step 2: create the DataStore helper class
class TodoPreferences(context: Context) {
    private val dataStore = context.dataStore

    // JSON parser
    private val json = Json { ignoreUnknownKeys = true }

    // Key definition: stores a JSON string
    private val TODO_KEY = stringPreferencesKey("todo_list")

    /** Save todos → serialize to JSON → store in DataStore */
    suspend fun saveTodos(todos: List<TodoItem>) {
        val jsonStr = json.encodeToString(ListSerializer(TodoItem.serializer()), todos)
        dataStore.edit { it[TODO_KEY] = jsonStr }
    }

    /** Read JSON from DataStore → deserialize to List<TodoItem> */
    suspend fun loadTodos(): List<TodoItem> {
        return dataStore.data.map { prefs ->
            val jsonStr = prefs[TODO_KEY] ?: ""
            if (jsonStr.isEmpty()) emptyList()
            else json.decodeFromString(ListSerializer(TodoItem.serializer()), jsonStr)
        }.first()
    }
}
```

- `@Serializable` → makes TodoItem support JSON serialization
- `json.encodeToString(ListSerializer(TodoItem.serializer()), todos)` → converts the list to a JSON string such as `[{"id":"1","text":"Buy groceries","isDone":false}]`
- `json.decodeFromString(ListSerializer(TodoItem.serializer()), jsonStr)` → converts the JSON string back to `List<TodoItem>`
- `stringPreferencesKey("todo_list")` → creates a string-typed Key, like a Map key
- `dataStore.edit { it[TODO_KEY] = jsonStr }` → modifies data; `it` is an editable Preferences object
- `dataStore.data` → returns `Flow<Preferences>`, notified automatically on changes
- `.first()` → takes the first value of the Flow (suspend function; call inside a coroutine)

### ViewModel

Wiring into a ViewModel:

```kotlin title="TodoViewModel.kt"
import androidx.lifecycle.AndroidViewModel
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.compose.viewModel

class TodoViewModel(application: Application) : AndroidViewModel(application) {
    // UI state: todo list (StateFlow)
    private val _todos = MutableStateFlow<List<TodoItem>>(emptyList())
    val todos = _todos.asStateFlow()

    // DataStore helper
    private val preferences = TodoPreferences(application)

    init {
        // Load the saved todos from DataStore when the app starts
        viewModelScope.launch {
            _todos.value = preferences.loadTodos()
        }
    }

    /** Save to DataStore */
    private fun saveToDataStore(todos: List<TodoItem>) {
        viewModelScope.launch {
            preferences.saveTodos(todos)
        }
    }

    /** Add a todo */
    fun addTodo(text: String) {
        val newTodo = TodoItem(text = text)
        val updated = _todos.value + newTodo
        _todos.value = updated
        saveToDataStore(updated)
    }

    /** Toggle done state */
    fun toggleTodo(id: String) {
        val updated = _todos.value.map {
            if (it.id == id) it.copy(isDone = !it.isDone) else it
        }
        _todos.value = updated
        saveToDataStore(updated)
    }

    /** Delete a todo */
    fun deleteTodo(id: String) {
        val updated = _todos.value.filter { it.id != id }
        _todos.value = updated
        saveToDataStore(updated)
    }
}
```

- `init { }` → runs automatically when the ViewModel is created; loads previously saved todos from DataStore
- After every add/update/delete it calls `saveToDataStore(updated)` → **persists immediately**, safe against crashes or restarts
- `_todos.value + newTodo` → list concatenation returning a new list (Kotlin lists are immutable; every operation returns a new list)
- `AndroidViewModel(application)` → needs Context to create TodoPreferences, hence AndroidViewModel instead of ViewModel

### UI

Static screen:

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun TodoScreen(viewModel: TodoViewModel = viewModel()) {
    val todos by viewModel.todos.collectAsState()  // ← get state from ViewModel
    var inputText by remember { mutableStateOf("") }

    Scaffold { padding ->
        Column(modifier = Modifier.fillMaxSize().padding(padding).padding(16.dp)) {
            Row(
                modifier = Modifier.fillMaxWidth(),
                verticalAlignment = Alignment.CenterVertically,
                horizontalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                OutlinedTextField(
                    value = inputText,
                    onValueChange = { inputText = it },
                    label = { Text("Enter a todo") },
                    singleLine = true,
                    modifier = Modifier.weight(1f)
                )
                Button(
                    onClick = {
                        if (inputText.isNotBlank()) {
                            viewModel.addTodo(inputText.trim())  // ← call ViewModel instead
                            inputText = ""
                        }
                    }
                ) { Text("Add") }
            }

            Spacer(modifier = Modifier.height(16.dp))

            LazyColumn(verticalArrangement = Arrangement.spacedBy(8.dp)) {
                items(todos, key = { it.id }) { todo ->
                    Card(
                        modifier = Modifier.fillMaxWidth(),
                        elevation = CardDefaults.cardElevation(defaultElevation = 1.dp)
                    ) {
                        Row(
                            modifier = Modifier.fillMaxWidth().padding(12.dp),
                            verticalAlignment = Alignment.CenterVertically
                        ) {
                            Checkbox(
                                checked = todo.isDone,
                                onCheckedChange = { viewModel.toggleTodo(todo.id) }  // ← ViewModel
                            )
                            Text(
                                text = todo.text,
                                modifier = Modifier.weight(1f),
                                textDecoration = if (todo.isDone)
                                    TextDecoration.LineThrough else TextDecoration.None,
                                color = if (todo.isDone) Color.Gray else Color.Black
                            )
                            IconButton(onClick = { viewModel.deleteTodo(todo.id) }) {  // ← ViewModel
                                Icon(Icons.Default.Close, contentDescription = "Delete")
                            }
                        }
                    }
                }
            }

            if (todos.isEmpty()) {
                Box(modifier = Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                    Text("No todos yet, add one!", color = Color.Gray)
                }
            }
        }
    }
}
```

- `val todos by viewModel.todos.collectAsState()` → get state from ViewModel instead of `remember`
- `viewModel.addTodo(...)` → call a ViewModel method instead of mutating `remember` state directly
- ViewModel persists to DataStore internally; UI does not care about storage details

Verify: add a few todos → close the app → reopen → the list is still there, proving data was persisted locally.
