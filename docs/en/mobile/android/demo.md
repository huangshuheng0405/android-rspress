# Demo: Todo App

Put what you learned together into a real todo app: **data comes from your local Node backend**, local Room caching, MVVM layering, **no Hilt** — all dependencies are manually assembled so you can see how every wire connects.

## What you will build

- The list screen fetches from `http://10.0.2.2:3001/api/todos`
- Adding, checking off and deleting all sync to the backend
- Offline, you still see the last cached data
- Tap an item to edit its title on a detail screen
- Kill the process and reopen: cached data shows first, then a silent refresh

## Overall structure

```
Compose UI
   │  observes StateFlow, reports events
   ▼
TodoViewModel        (ViewModel + manual Factory)
   │
   ▼
TodoRepository       (network + local, single data source)
   │
   ├──► TodoApi      (Retrofit, actual network)
   └──► TodoDao      (Room, local cache)
```

`AppContainer` creates this chain once and stores it in `Application`; the ViewModel gets it through a Factory.

**Data flows in one direction**: data from the network is written into Room, and the UI only observes Room. So offline never shows a blank screen, and the UI refreshes automatically after successful writes.

## Stage 0: start the backend

The backend is at `C:\code\todo-end`, Node + Express + SQLite, port 3001.

```bash
cd C:/code/todo-end
pnpm install
pnpm start
```

Seeing `Todo API started: http://localhost:3001` means success.

First verify the API with a browser or curl (**definitely do this step**; if the backend is not reachable, every later error is wasted effort):

```bash
curl http://localhost:3001/api/todos
```

It should return:

```json
{ "code": 200, "msg": "success", "data": [] }
```

API list (everything used later):

| Method | Path              | Request body               | Description                        |
| ------ | ----------------- | -------------------------- | ---------------------------------- |
| GET    | `/api/todos`      | —                          | List; supports `?completed=true/false` |
| GET    | `/api/todos/{id}` | —                          | Detail                             |
| POST   | `/api/todos`      | `{"title": "..."}`         | Create                             |
| PUT    | `/api/todos/{id}` | `{"title"?, "completed"?}` | Update title or completed          |
| DELETE | `/api/todos/{id}` | —                          | Delete                             |

Responses are always `{ code, msg, data }`; a todo in `data` looks like:

```json
{
  "id": 1,
  "title": "Buy milk",
  "completed": false,
  "created_time": "2026-12-01T06:20:00.000Z",
  "updated_time": "2026-12-01T06:20:00.000Z"
}
```

Note the snake_case fields like `created_time`; the DTO needs `@SerialName` mapping.

## Stage 1: create the Android project

Android Studio → **File → New → New Project** → **Empty Activity**.

| Item                         | Value              |
| ---------------------------- | ------------------ |
| Name                         | `Todo`             |
| Package name                 | `com.example.todo` |
| Language                     | Kotlin             |
| Minimum SDK                  | API 24             |
| Build configuration language | Kotlin DSL         |

Run once; once you see "Hello Android!", continue.

## Stage 2: add dependencies

Root `build.gradle.kts`:

```kotlin
plugins {
    id("com.google.devtools.ksp") version "2.0.21-1.0.28" apply false
    id("org.jetbrains.kotlin.plugin.serialization") version "2.0.21" apply false
}
```

`app/build.gradle.kts`:

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.compose")
    id("com.google.devtools.ksp")                      // added
    id("org.jetbrains.kotlin.plugin.serialization")     // added
}

dependencies {
    // ... keep the template's Compose dependencies

    // network
    implementation("com.squareup.retrofit2:retrofit:2.11.0")
    implementation("com.squareup.retrofit2:converter-kotlinx-serialization:2.11.0")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3")

    // local cache
    implementation("androidx.room:room-runtime:2.6.1")
    implementation("androidx.room:room-ktx:2.6.1")
    ksp("androidx.room:room-compiler:2.6.1")

    // navigation
    implementation("androidx.navigation:navigation-compose:2.8.4")

    // collectAsStateWithLifecycle
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.8.7")
}
```

**No Hilt dependency at all**; this time everything is hand-written.

**Verify**: Sync Now, no red errors.

## Stage 3: skeleton

### 3.1 Application and container

`TodoApp.kt`:

```kotlin
package com.example.todo

import android.app.Application

class TodoApp : Application() {

    lateinit var container: AppContainer
        private set

    override fun onCreate() {
        super.onCreate()
        container = AppContainer(this)
    }
}
```

Leave `AppContainer` empty for now; fill it in the next stage:

```kotlin
package com.example.todo

import android.content.Context

class AppContainer(context: Context)
```

Add two things to `<application>` in `AndroidManifest.xml`:

```xml
<application
    android:name=".TodoApp"
    android:usesCleartextTraffic="true"
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:theme="@style/Theme.Todo">
```

`usesCleartextTraffic="true"` lets the app reach the local `http://` backend. **Android 9+ blocks cleartext HTTP by default**; without this, requests throw `Cleartext HTTP traffic not permitted`. In production, use `network_security_config` to allow only debug domains and turn it off for release.

### 3.2 Package structure

```
com.example.todo
├── AppContainer.kt
├── TodoApp.kt
├── data
│   ├── local
│   └── remote
│       └── dto
├── ui
│   ├── list
│   ├── detail
│   └── theme
└── nav
```

**Verify**: running shows "Todo" (put a `Text` in MainActivity first).

## Stage 4: network layer

### 4.1 Response envelope

`data/remote/dto/ApiResponse.kt`:

```kotlin
package com.example.todo.data.remote.dto

import kotlinx.serialization.Serializable

@Serializable
data class ApiResponse<T>(
    val code: Int = 200,
    val msg: String = "",
    val data: T? = null
)
```

Field names are exactly the three the backend returns; do not rename to `message` — the backend calls it `msg`.

### 4.2 DTOs

`data/remote/dto/TodoDto.kt`:

```kotlin
package com.example.todo.data.remote.dto

import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable

@Serializable
data class TodoDto(
    val id: Long,
    val title: String,
    val completed: Boolean = false,
    @SerialName("created_time") val createdTime: String = "",
    @SerialName("updated_time") val updatedTime: String = ""
)

@Serializable
data class CreateTodoRequest(val title: String)

@Serializable
data class UpdateTodoRequest(
    val title: String? = null,
    val completed: Boolean? = null
)
```

Both fields of `UpdateTodoRequest` are nullable: the backend says "send at least one of title and completed". Will omitted fields be skipped by JSON serialization? — **No**, kotlinx writes `null` by default.

So configure `Json` with `explicitNulls = false` so null fields do not appear in the request body:

```kotlin
val json = Json {
    ignoreUnknownKeys = true    // extra server fields don't crash
    explicitNulls = false       // fields with null value are not serialized
}
```

Miss this and the `PUT` request carries `"completed": null`, and backend validation returns 400.

### 4.3 API interface

`data/remote/TodoApi.kt`:

```kotlin
package com.example.todo.data.remote

import com.example.todo.data.remote.dto.ApiResponse
import com.example.todo.data.remote.dto.CreateTodoRequest
import com.example.todo.data.remote.dto.TodoDto
import com.example.todo.data.remote.dto.UpdateTodoRequest
import retrofit2.http.Body
import retrofit2.http.DELETE
import retrofit2.http.GET
import retrofit2.http.POST
import retrofit2.http.PUT
import retrofit2.http.Path
import retrofit2.http.Query

interface TodoApi {

    @GET("api/todos")
    suspend fun list(@Query("completed") completed: Boolean? = null): ApiResponse<List<TodoDto>>

    @GET("api/todos/{id}")
    suspend fun detail(@Path("id") id: Long): ApiResponse<TodoDto>

    @POST("api/todos")
    suspend fun create(@Body body: CreateTodoRequest): ApiResponse<TodoDto>

    @PUT("api/todos/{id}")
    suspend fun update(@Path("id") id: Long, @Body body: UpdateTodoRequest): ApiResponse<TodoDto>

    @DELETE("api/todos/{id}")
    suspend fun delete(@Path("id") id: Long): ApiResponse<Unit>
}
```

### 4.4 Filling AppContainer

```kotlin
package com.example.todo

import android.content.Context
import androidx.room.Room
import com.example.todo.data.DefaultTodoRepository
import com.example.todo.data.TodoRepository
import com.example.todo.data.local.AppDatabase
import com.example.todo.data.remote.TodoApi
import kotlinx.serialization.json.Json
import okhttp3.MediaType.Companion.toMediaType
import okhttp3.OkHttpClient
import okhttp3.logging.HttpLoggingInterceptor
import retrofit2.Retrofit
import retrofit2.converter.kotlinx.serialization.asConverterFactory
import java.util.concurrent.TimeUnit

class AppContainer(context: Context) {

    private val json = Json {
        ignoreUnknownKeys = true
        explicitNulls = false
    }

    private val okHttp = OkHttpClient.Builder()
        .connectTimeout(15, TimeUnit.SECONDS)
        .readTimeout(30, TimeUnit.SECONDS)
        .addInterceptor(HttpLoggingInterceptor().apply {
            level = if (BuildConfig.DEBUG) HttpLoggingInterceptor.Level.BODY
                    else HttpLoggingInterceptor.Level.NONE
        })
        .build()

    private val retrofit = Retrofit.Builder()
        .baseUrl(BASE_URL)
        .client(okHttp)
        .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
        .build()

    private val todoApi: TodoApi = retrofit.create(TodoApi::class.java)

    private val database = Room.databaseBuilder(
        context.applicationContext,
        AppDatabase::class.java,
        "todo.db"
    ).build()

    val todoRepository: TodoRepository = DefaultTodoRepository(
        api = todoApi,
        dao = database.todoDao(),
        db = database
    )

    companion object {
        // The emulator uses 10.0.2.2 to reach the host machine; it points to the host's 127.0.0.1
        // On a physical device change it to your computer's LAN IP, e.g. http://192.168.1.8:3001/
        const val BASE_URL = "http://10.0.2.2:3001/"
    }
}
```

Two key points:

- **`10.0.2.2` is the emulator-only host address**. `localhost` points to the emulator itself and will never connect.
- **`baseUrl` must end with `/`**, otherwise path joining loses a segment.

To find your computer's IP for a physical device: run `ipconfig` on Windows and look for the IPv4 address, then set `BASE_URL` to `http://192.168.x.x:3001/`; the phone and computer must be on the same Wi-Fi.

**Verify**: don't write further yet; at this stage `AppDatabase` and `DefaultTodoRepository` do not exist, so compilation fails. Go to the next stage.

## Stage 5: local cache layer

### 5.1 Entity

`data/local/TodoEntity.kt`:

```kotlin
package com.example.todo.data.local

import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "todos")
data class TodoEntity(
    @PrimaryKey val id: Long,      // use the server-assigned id directly, no autoGenerate
    val title: String,
    val completed: Boolean,
    val createdTime: String
)
```

Note the primary key has **no** `autoGenerate` — ids are assigned by the server; locally it is only a copy.

### 5.2 Dao

`data/local/TodoDao.kt`:

```kotlin
package com.example.todo.data.local

import androidx.room.Dao
import androidx.room.Insert
import androidx.room.OnConflictStrategy
import androidx.room.Query
import kotlinx.coroutines.flow.Flow

@Dao
interface TodoDao {

    @Query("SELECT * FROM todos ORDER BY id DESC")
    fun observeAll(): Flow<List<TodoEntity>>

    @Query("SELECT * FROM todos WHERE id = :id")
    fun observeById(id: Long): Flow<TodoEntity?>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun upsertAll(items: List<TodoEntity>)

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun upsert(item: TodoEntity)

    @Query("DELETE FROM todos")
    suspend fun clear()

    @Query("DELETE FROM todos WHERE id = :id")
    suspend fun deleteById(id: Long)
}
```

Sort by `id DESC`, matching the backend.

### 5.3 Database

`data/local/AppDatabase.kt`:

```kotlin
package com.example.todo.data.local

import androidx.room.Database
import androidx.room.RoomDatabase

@Database(entities = [TodoEntity::class], version = 1, exportSchema = false)
abstract class AppDatabase : RoomDatabase() {
    abstract fun todoDao(): TodoDao
}
```

## Stage 6: Repository

`data/Todo.kt` (domain model + conversions):

```kotlin
package com.example.todo.data

import com.example.todo.data.local.TodoEntity
import com.example.todo.data.remote.dto.TodoDto

data class Todo(
    val id: Long,
    val title: String,
    val completed: Boolean
)

fun TodoDto.toEntity() = TodoEntity(
    id = id,
    title = title,
    completed = completed,
    createdTime = createdTime
)

fun TodoEntity.toTodo() = Todo(
    id = id,
    title = title,
    completed = completed
)
```

`data/TodoRepository.kt`:

```kotlin
package com.example.todo.data

import androidx.room.withTransaction
import com.example.todo.data.local.AppDatabase
import com.example.todo.data.local.TodoDao
import com.example.todo.data.remote.TodoApi
import com.example.todo.data.remote.dto.CreateTodoRequest
import com.example.todo.data.remote.dto.UpdateTodoRequest
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.map

interface TodoRepository {
    fun observeTodos(): Flow<List<Todo>>
    fun observeTodo(id: Long): Flow<Todo?>
    suspend fun refresh(): Result<Unit>
    suspend fun add(title: String): Result<Unit>
    suspend fun setCompleted(id: Long, completed: Boolean): Result<Unit>
    suspend fun rename(id: Long, title: String): Result<Unit>
    suspend fun delete(id: Long): Result<Unit>
}

class DefaultTodoRepository(
    private val api: TodoApi,
    private val dao: TodoDao,
    private val db: AppDatabase
) : TodoRepository {

    override fun observeTodos(): Flow<List<Todo>> =
        dao.observeAll().map { list -> list.map { it.toTodo() } }

    override fun observeTodo(id: Long): Flow<Todo?> =
        dao.observeById(id).map { it?.toTodo() }

    /** Fetch everything and overwrite the local cache */
    override suspend fun refresh(): Result<Unit> = runCatching {
        val resp = api.list()
        check(resp.code == 200) { resp.msg }
        db.withTransaction {
            dao.clear()
            dao.upsertAll(resp.data.orEmpty().map { it.toEntity() })
        }
    }

    override suspend fun add(title: String): Result<Unit> = runCatching {
        val resp = api.create(CreateTodoRequest(title))
        check(resp.code == 200) { resp.msg }
        val dto = checkNotNull(resp.data) { "Server returned no data" }
        dao.upsert(dto.toEntity())
    }

    override suspend fun setCompleted(id: Long, completed: Boolean): Result<Unit> = runCatching {
        val resp = api.update(id, UpdateTodoRequest(completed = completed))
        check(resp.code == 200) { resp.msg }
        resp.data?.let { dao.upsert(it.toEntity()) }
    }

    override suspend fun rename(id: Long, title: String): Result<Unit> = runCatching {
        val resp = api.update(id, UpdateTodoRequest(title = title))
        check(resp.code == 200) { resp.msg }
        resp.data?.let { dao.upsert(it.toEntity()) }
    }

    override suspend fun delete(id: Long): Result<Unit> = runCatching {
        val resp = api.delete(id)
        check(resp.code == 200) { resp.msg }
        dao.deleteById(id)
    }
}
```

The pattern here is **"update local only after network success"**:

- Write operations request the backend first, and only after getting the latest data write it into Room.
- When Room changes, the `observeAll()` Flow emits the new list and the UI refreshes automatically, with no manual notification.
- On failure, `runCatching` wraps the exception as `Result.failure`, local data stays untouched and the UI keeps showing the previous data.

`db.withTransaction { }` ensures "clear + bulk insert" is atomic; a mid-way failure does not leave a half-empty table.

## Stage 7: ViewModel

`ui/list/TodoViewModel.kt`:

```kotlin
package com.example.todo.ui.list

import androidx.lifecycle.ViewModel
import androidx.lifecycle.ViewModelProvider
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.initializer
import androidx.lifecycle.viewmodel.viewModelFactory
import com.example.todo.TodoApp
import com.example.todo.data.Todo
import com.example.todo.data.TodoRepository
import kotlinx.coroutines.flow.MutableSharedFlow
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asSharedFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.launch

class TodoViewModel(
    private val repo: TodoRepository
) : ViewModel() {

    val todos: StateFlow<List<Todo>> = repo.observeTodos()
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())

    private val _loading = MutableStateFlow(false)
    val loading: StateFlow<Boolean> = _loading.asStateFlow()

    // One-off messages (errors, deleted, etc.); use SharedFlow rather than StateFlow
    private val _messages = MutableSharedFlow<String>()
    val messages = _messages.asSharedFlow()

    init {
        refresh()
    }

    fun refresh() {
        viewModelScope.launch {
            _loading.value = true
            repo.refresh().onFailure { _messages.emit("Refresh failed: ${it.message}") }
            _loading.value = false
        }
    }

    fun add(title: String) {
        val trimmed = title.trim()
        if (trimmed.isEmpty()) return
        viewModelScope.launch {
            repo.add(trimmed).onFailure { _messages.emit("Add failed: ${it.message}") }
        }
    }

    fun toggle(todo: Todo) {
        viewModelScope.launch {
            repo.setCompleted(todo.id, !todo.completed)
                .onFailure { _messages.emit("Update failed: ${it.message}") }
        }
    }

    fun delete(todo: Todo) {
        viewModelScope.launch {
            repo.delete(todo.id).onFailure { _messages.emit("Delete failed: ${it.message}") }
        }
    }

    companion object {
        val Factory: ViewModelProvider.Factory = viewModelFactory {
            initializer {
                val app = this[ViewModelProvider.AndroidViewModelFactory.APPLICATION_KEY] as TodoApp
                TodoViewModel(app.container.todoRepository)
            }
        }
    }
}
```

**How to create a ViewModel without Hilt?** With this `Factory`:

- `viewModelFactory { initializer { ... } }` is the official pattern.
- `this[APPLICATION_KEY]` gets the Application, from which you get `container`, then the Repository.
- The UI side only needs `viewModel(factory = TodoViewModel.Factory)`; no manual `new`.

`_messages` uses `MutableSharedFlow` instead of `MutableStateFlow`: error messages are "one-off events"; with StateFlow they would pop up again after rotation. That is exactly the [SharedFlow](./viewModel.md) scenario.

## Stage 8: list screen

`ui/list/TodoScreen.kt`:

```kotlin
package com.example.todo.ui.list

import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Add
import androidx.compose.material.icons.filled.Delete
import androidx.compose.material.icons.filled.Refresh
import androidx.compose.material3.Checkbox
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.FloatingActionButton
import androidx.compose.material3.HorizontalDivider
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.LinearProgressIndicator
import androidx.compose.material3.ListItem
import androidx.compose.material3.Scaffold
import androidx.compose.material3.SnackbarHost
import androidx.compose.material3.SnackbarHostState
import androidx.compose.material3.Text
import androidx.compose.material3.TopAppBar
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.style.TextDecoration
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.lifecycle.viewmodel.compose.viewModel
import com.example.todo.data.Todo

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun TodoScreen(
    onOpenDetail: (Long) -> Unit,
    viewModel: TodoViewModel = viewModel(factory = TodoViewModel.Factory)
) {
    val todos by viewModel.todos.collectAsStateWithLifecycle()
    val loading by viewModel.loading.collectAsStateWithLifecycle()
    var showAddDialog by rememberSaveable { mutableStateOf(false) }
    val snackbarHostState = remember { SnackbarHostState() }

    LaunchedEffect(Unit) {
        viewModel.messages.collect { snackbarHostState.showSnackbar(it) }
    }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Todos") },
                actions = {
                    IconButton(onClick = { viewModel.refresh() }) {
                        Icon(Icons.Default.Refresh, contentDescription = "Refresh")
                    }
                }
            )
        },
        snackbarHost = { SnackbarHost(snackbarHostState) },
        floatingActionButton = {
            FloatingActionButton(onClick = { showAddDialog = true }) {
                Icon(Icons.Default.Add, contentDescription = "Add")
            }
        }
    ) { innerPadding ->
        Column(
            modifier = Modifier
                .padding(innerPadding)
                .fillMaxSize()
        ) {
            if (loading) {
                LinearProgressIndicator(Modifier.fillMaxWidth())
            }
            LazyColumn(Modifier.fillMaxSize()) {
                items(todos, key = { it.id }) { todo ->
                    TodoRow(
                        todo = todo,
                        onToggle = { viewModel.toggle(todo) },
                        onDelete = { viewModel.delete(todo) },
                        onClick = { onOpenDetail(todo.id) }
                    )
                    HorizontalDivider()
                }
            }
        }
    }

    if (showAddDialog) {
        AddTodoDialog(
            onDismiss = { showAddDialog = false },
            onConfirm = { title ->
                viewModel.add(title)
                showAddDialog = false
            }
        )
    }
}

@Composable
private fun TodoRow(
    todo: Todo,
    onToggle: () -> Unit,
    onDelete: () -> Unit,
    onClick: () -> Unit
) {
    ListItem(
        modifier = Modifier.clickable(onClick = onClick),
        headlineContent = {
            Text(
                text = todo.title,
                textDecoration = if (todo.completed) TextDecoration.LineThrough else null
            )
        },
        leadingContent = {
            Checkbox(checked = todo.completed, onCheckedChange = { onToggle() })
        },
        trailingContent = {
            IconButton(onClick = onDelete) {
                Icon(Icons.Default.Delete, contentDescription = "Delete")
            }
        }
    )
}
```

A few points:

- `contentPadding = innerPadding` must be used, otherwise the first item is covered by the top bar.
- `messages` is collected once with `LaunchedEffect(Unit)`; with SharedFlow it will not re-pop.
- `loading` shows the progress bar only on refresh; add/delete do not interrupt the list.

**Don't run yet**: `TodoScreen` references `AddTodoDialog` from the next stage; compilation fails now. Finish the dialog and run together.

## Stage 9: add dialog

`ui/list/AddTodoDialog.kt`:

```kotlin
package com.example.todo.ui.list

import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.material3.AlertDialog
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier

@Composable
fun AddTodoDialog(
    onDismiss: () -> Unit,
    onConfirm: (String) -> Unit
) {
    var text by rememberSaveable { mutableStateOf("") }

    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("New todo") },
        text = {
            OutlinedTextField(
                value = text,
                onValueChange = { text = it },
                label = { Text("What needs to be done?") },
                singleLine = true,
                modifier = Modifier.fillMaxWidth()
            )
        },
        confirmButton = {
            TextButton(
                onClick = { onConfirm(text) },
                enabled = text.isNotBlank()
            ) { Text("Add") }
        },
        dismissButton = {
            TextButton(onClick = onDismiss) { Text("Cancel") }
        }
    )
}
```

**Verify**: replace the temporary content in `MainActivity` with:

```kotlin
setContent {
    TodoTheme {
        TodoScreen(onOpenDetail = {})
    }
}
```

With the backend running, you should see the server's data. If empty, create one with curl:

```bash
curl -X POST http://localhost:3001/api/todos -H "Content-Type: application/json" -d "{\"title\":\"Buy milk\"}"
```

Tap refresh at the top right and the item should appear; checking and deleting should also sync to the backend (confirm with `curl http://localhost:3001/api/todos`).

## Stage 10: detail screen and navigation

### 10.1 Detail ViewModel

`ui/detail/TodoDetailViewModel.kt`:

```kotlin
package com.example.todo.ui.detail

import androidx.lifecycle.ViewModel
import androidx.lifecycle.ViewModelProvider
import androidx.lifecycle.createSavedStateHandle
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.initializer
import androidx.lifecycle.viewmodel.viewModelFactory
import com.example.todo.TodoApp
import com.example.todo.data.Todo
import com.example.todo.data.TodoRepository
import kotlinx.coroutines.flow.MutableSharedFlow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asSharedFlow
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.launch

class TodoDetailViewModel(
    private val repo: TodoRepository,
    private val todoId: Long
) : ViewModel() {

    val todo: StateFlow<Todo?> = repo.observeTodo(todoId)
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), null)

    private val _messages = MutableSharedFlow<String>()
    val messages = _messages.asSharedFlow()

    fun rename(title: String, onDone: () -> Unit) {
        val trimmed = title.trim()
        if (trimmed.isEmpty()) return
        viewModelScope.launch {
            repo.rename(todoId, trimmed)
                .onSuccess { onDone() }
                .onFailure { _messages.emit("Save failed: ${it.message}") }
        }
    }

    companion object {
        val Factory: ViewModelProvider.Factory = viewModelFactory {
            initializer {
                val app = this[ViewModelProvider.AndroidViewModelFactory.APPLICATION_KEY] as TodoApp
                val handle = createSavedStateHandle()
                val id = checkNotNull(handle.get<Long>("id")) { "Missing route arg id" }
                TodoDetailViewModel(app.container.todoRepository, id)
            }
        }
    }
}
```

Note `SavedStateHandle` is not passed to the ViewModel constructor; instead it is **read in the Factory and converted to `todoId`** before passing. Without Hilt there is no auto-injection, so `createSavedStateHandle()` must be called inside `initializer`.

### 10.2 Detail screen

`ui/detail/TodoDetailScreen.kt`:

```kotlin
package com.example.todo.ui.detail

import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.filled.ArrowBack
import androidx.compose.material3.Button
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Scaffold
import androidx.compose.material3.SnackbarHost
import androidx.compose.material3.SnackbarHostState
import androidx.compose.material3.Text
import androidx.compose.material3.TopAppBar
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.lifecycle.viewmodel.compose.viewModel

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun TodoDetailScreen(
    onBack: () -> Unit,
    viewModel: TodoDetailViewModel = viewModel(factory = TodoDetailViewModel.Factory)
) {
    val todo by viewModel.todo.collectAsStateWithLifecycle()
    var title by rememberSaveable { mutableStateOf("") }
    val snackbarHostState = remember { SnackbarHostState() }

    LaunchedEffect(todo?.id) {
        todo?.let { title = it.title }
    }

    LaunchedEffect(Unit) {
        viewModel.messages.collect { snackbarHostState.showSnackbar(it) }
    }

    Scaffold(
        snackbarHost = { SnackbarHost(snackbarHostState) },
        topBar = {
            TopAppBar(
                title = { Text("Details") },
                navigationIcon = {
                    IconButton(onClick = onBack) {
                        Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "Back")
                    }
                }
            )
        }
    ) { innerPadding ->
        Column(Modifier.padding(innerPadding).padding(16.dp)) {
            OutlinedTextField(
                value = title,
                onValueChange = { title = it },
                label = { Text("Title") },
                singleLine = true,
                modifier = Modifier.fillMaxWidth()
            )
            Button(
                onClick = { viewModel.rename(title) { onBack() } },
                enabled = title.isNotBlank(),
                modifier = Modifier.padding(top = 16.dp)
            ) { Text("Save") }
        }
    }
}
```

### 10.3 Navigation graph

`nav/AppNavHost.kt`:

```kotlin
package com.example.todo.nav

import androidx.compose.runtime.Composable
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
import com.example.todo.ui.detail.TodoDetailScreen
import com.example.todo.ui.list.TodoScreen
import kotlinx.serialization.Serializable

@Serializable
object TodoListRoute

@Serializable
data class TodoDetailRoute(val id: Long)

@Composable
fun AppNavHost() {
    val navController = rememberNavController()

    NavHost(navController = navController, startDestination = TodoListRoute) {
        composable<TodoListRoute> {
            TodoScreen(
                onOpenDetail = { id -> navController.navigate(TodoDetailRoute(id)) }
            )
        }
        composable<TodoDetailRoute> {
            TodoDetailScreen(onBack = { navController.popBackStack() })
        }
    }
}
```

The route argument `id` is written automatically into that screen's `SavedStateHandle`, so `createSavedStateHandle().get<Long>("id")` in `TodoDetailViewModel.Factory` gets the value; the UI does not pass it manually.

Finally replace the temporary content in `MainActivity`:

```kotlin
setContent {
    TodoTheme {
        AppNavHost()
    }
}
```

## Stage 11: acceptance checklist

| Check                  | Expected                                                        |
| ---------------------- | --------------------------------------------------------------- |
| Cold start             | Cached data shows first (if any), then refresh brings new data  |
| Start with backend off | Cached data + one "refresh failed" message; no blank screen     |
| Add                    | Enter in dialog, item appears; **web/curl shows it on backend too** |
| Check                  | Title gets strikethrough; state persists after app restart      |
| Delete                 | Item disappears; deleted on backend too                         |
| Detail                 | Opening detail shows the right title                            |
| Rename                 | Save and go back; list updates                                  |
| Rotation               | Input text is preserved                                         |
| Offline                | Failure message; existing data stays                            |

**Verify data really reached the backend**, don't just look at the UI:

```bash
curl http://localhost:3001/api/todos
```

## Troubleshooting guide

| Symptom                                            | Cause                                                                                                   |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `Cleartext HTTP traffic to 10.0.2.2 not permitted` | Manifest missing `android:usesCleartextTraffic="true"`                                                  |
| `Failed to connect to /10.0.2.2:3001`              | Backend not running; or listens only on 127.0.0.1. Confirm with `curl http://localhost:3001/api/todos`; on a real device switch to the LAN IP |
| 400 `title cannot be empty`                        | Request body field name wrong, or `explicitNulls` not off so PUT carries `"completed": null`            |
| Parse error `Unknown key 'created_time'`           | DTO missing `@SerialName("created_time")`                                                               |
| Parse error `Expected start of the object`         | Interface return type missing the outer `ApiResponse<...>`; parsed directly as `TodoDto`                |
| `DELETE` parse error                               | Backend `data` is `null`; change return type from `ApiResponse<Unit>` to `ApiResponse<JsonElement>`     |
| List does not refresh                              | Room was not written: check `dao.upsert(...)` after successful writes in Repository                     |
| `Cannot create an instance of class TodoViewModel` | Forgot `factory = TodoViewModel.Factory`; ViewModel has no no-arg constructor                           |
| Detail: `Missing route arg id`                     | Route class field is not named `id`, or the key in `createSavedStateHandle()` does not match            |
| Real device cannot connect                         | Used `10.0.2.2` (emulator only); change to the computer's LAN IP; phone and computer on the same Wi-Fi  |
| Data gone after killing the process                | Backend not running and local cache cleared on first refresh; make sure the backend works first          |

## Differences from the first demo

|                   | Old version              | This version                              |
| ----------------- | ------------------------ | ----------------------------------------- |
| Dependency injection | framework annotations auto-inject | hand-written `AppContainer` + `viewModelFactory` |
| Data source       | Room only                | network (Retrofit) + Room cache           |
| ViewModel creation | `hiltViewModel()`       | `viewModel(factory = Factory)`            |
| Error handling    | none                     | `Result` + SharedFlow + Snackbar          |
| Best for          | learning local storage   | close to a real project                   |

## What to add next

1. **Pull to refresh**: wrap `LazyColumn` with `PullToRefreshBox`, hooking to `viewModel.refresh()`.
2. **Filtering**: `TodoApi.list(completed = false)` is already supported; add a tab switch in the top bar.
3. **Optimistic updates**: on check, update local first then send the request, roll back on failure (practice `Result` and transactions).
4. **Offline queue**: store offline add/update/delete in a local table, replay in batch when online (practice WorkManager).
5. **Unit tests**: pass a fake `TodoApi` to `DefaultTodoRepository` and verify the write logic with `runTest`.
