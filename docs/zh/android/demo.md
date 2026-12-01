# Demo：Todo App

把前面学的串起来，做一个真实的待办 App：**数据来自你本地的 Node 后端**，本地 Room 做缓存，MVVM 分层，**不用 Hilt**——依赖全部手动组装，看得见每一根线是怎么接上的。

## 你会做出什么

- 列表页从 `http://10.0.2.2:3001/api/todos` 拉数据
- 新增、勾选完成、删除，都会同步到后端
- 断网时还能看到上次缓存的数据
- 点条目进详情页改标题
- 杀掉进程重开，先显示缓存、再静默刷新

## 整体结构

```
Compose UI
   │  观察 StateFlow，上报事件
   ▼
TodoViewModel        （ViewModel + 手动 Factory）
   │
   ▼
TodoRepository       （网络 + 本地，唯一数据出口）
   │
   ├──► TodoApi      （Retrofit，真正的网络）
   └──► TodoDao      （Room，本地缓存）
```

`AppContainer` 负责把这条链一次性地 new 出来，存在 `Application` 里，ViewModel 用 Factory 从里面取。

**数据流只有一个方向**：网络拿到的数据写进 Room，UI 只观察 Room。所以断网不会白屏，写操作成功后界面自动刷新。

## 阶段 0：先把后端跑起来

后端在 `C:\code\todo-end`，Node + Express + SQLite，端口 3001。

```bash
cd C:/code/todo-end
pnpm install
pnpm start
```

看到 `Todo API 已启动: http://localhost:3001` 就成功了。

先用浏览器或 curl 验证接口（**这一步一定要做**，后端不通，后面所有报错都是白费功夫）：

```bash
curl http://localhost:3001/api/todos
```

应该返回：

```json
{ "code": 200, "msg": "success", "data": [] }
```

接口清单（后面写代码要用到的全部）：

| 方法   | 路径              | 请求体                     | 说明                               |
| ------ | ----------------- | -------------------------- | ---------------------------------- |
| GET    | `/api/todos`      | —                          | 列表，支持 `?completed=true/false` |
| GET    | `/api/todos/{id}` | —                          | 详情                               |
| POST   | `/api/todos`      | `{"title": "..."}`         | 新增                               |
| PUT    | `/api/todos/{id}` | `{"title"?, "completed"?}` | 改标题或勾选                       |
| DELETE | `/api/todos/{id}` | —                          | 删除                               |

返回统一是 `{ code, msg, data }`，`data` 里的 todo 长这样：

```json
{
  "id": 1,
  "title": "买牛奶",
  "completed": false,
  "created_time": "2026-12-01T06:20:00.000Z",
  "updated_time": "2026-12-01T06:20:00.000Z"
}
```

注意字段是 `created_time` 这种蛇形命名，后面 DTO 要用 `@SerialName` 映射。

## 阶段 1：新建 Android 项目

Android Studio → **File → New → New Project** → **Empty Activity**。

| 项                           | 值                 |
| ---------------------------- | ------------------ |
| Name                         | `Todo`             |
| Package name                 | `com.example.todo` |
| Language                     | Kotlin             |
| Minimum SDK                  | API 24             |
| Build configuration language | Kotlin DSL         |

跑一次，看到 "Hello Android!" 再往下。

## 阶段 2：加依赖

根目录 `build.gradle.kts`：

```kotlin
plugins {
    id("com.google.devtools.ksp") version "2.0.21-1.0.28" apply false
    id("org.jetbrains.kotlin.plugin.serialization") version "2.0.21" apply false
}
```

`app/build.gradle.kts`：

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.compose")
    id("com.google.devtools.ksp")                      // 新增
    id("org.jetbrains.kotlin.plugin.serialization")     // 新增
}

dependencies {
    // ...模板自带的 Compose 依赖保留

    // 网络
    implementation("com.squareup.retrofit2:retrofit:2.11.0")
    implementation("com.squareup.retrofit2:converter-kotlinx-serialization:2.11.0")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3")

    // 本地缓存
    implementation("androidx.room:room-runtime:2.6.1")
    implementation("androidx.room:room-ktx:2.6.1")
    ksp("androidx.room:room-compiler:2.6.1")

    // 导航
    implementation("androidx.navigation:navigation-compose:2.8.4")

    // collectAsStateWithLifecycle
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.8.7")
}
```

**没有 Hilt 的任何依赖**，这次全靠手写。

**验证**：Sync Now，没有红色报错。

## 阶段 3：骨架

### 3.1 Application 与容器

`TodoApp.kt`：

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

`AppContainer` 先留空，下一阶段再填：

```kotlin
package com.example.todo

import android.content.Context

class AppContainer(context: Context)
```

`AndroidManifest.xml` 里给 `<application>` 加两样东西：

```xml
<application
    android:name=".TodoApp"
    android:usesCleartextTraffic="true"
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:theme="@style/Theme.Todo">
```

`usesCleartextTraffic="true"` 是为了让 App 能访问 `http://` 的本地后端。**Android 9 之后默认禁止明文 HTTP**，不配这一项，请求会直接抛 `Cleartext HTTP traffic not permitted`。正式项目请改用 `network_security_config` 只放行调试域名，上线时关掉。

### 3.2 建包结构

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

**验证**：运行能看到 "Todo"（先把 MainActivity 里的 `Text` 写上）。

## 阶段 4：网络层

### 4.1 响应信封

`data/remote/dto/ApiResponse.kt`：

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

字段名就是后端返回的那三个，别改成 `message`——后端的字段叫 `msg`。

### 4.2 DTO

`data/remote/dto/TodoDto.kt`：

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

`UpdateTodoRequest` 两个字段都可空：后端规定「title 和 completed 至少传一个」，不传的字段会被 JSON 序列化省略吗？——**不会**，kotlinx 默认会把 `null` 也写进去。

所以 `Json` 要配 `explicitNulls = false`，null 字段才不会出现在请求体里：

```kotlin
val json = Json {
    ignoreUnknownKeys = true    // 服务端多返回字段不崩
    explicitNulls = false       // 值为 null 的字段不参与序列化
}
```

这一步漏了，`PUT` 请求会带上 `"completed": null`，后端校验直接返回 400。

### 4.3 接口

`data/remote/TodoApi.kt`：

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

### 4.4 填 AppContainer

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
        // 模拟器访问电脑本机用 10.0.2.2，它指向宿主机的 127.0.0.1
        // 真机调试改成电脑的局域网 IP，例如 http://192.168.1.8:3001/
        const val BASE_URL = "http://10.0.2.2:3001/"
    }
}
```

两个关键点：

- **`10.0.2.2` 是模拟器专用的宿主机地址**。写 `localhost` 会指向模拟器自己，必然连不上。
- **`baseUrl` 必须以 `/` 结尾**，否则路径拼接会丢层级。

真机调试查本机 IP：Windows 命令行 `ipconfig`，找 IPv4 地址，把 `BASE_URL` 换成 `http://192.168.x.x:3001/`，手机和电脑要在同一个 Wi-Fi 下。

**验证**：先别往下写，这个阶段 `AppDatabase` 和 `DefaultTodoRepository` 还不存在，编译会报错。直接进下一阶段。

## 阶段 5：本地缓存层

### 5.1 Entity

`data/local/TodoEntity.kt`：

```kotlin
package com.example.todo.data.local

import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "todos")
data class TodoEntity(
    @PrimaryKey val id: Long,      // 直接用服务器返回的 id，不自增
    val title: String,
    val completed: Boolean,
    val createdTime: String
)
```

注意主键**没有** `autoGenerate`——id 由服务器分配，本地只做副本。

### 5.2 Dao

`data/local/TodoDao.kt`：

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

排序用 `id DESC`，和后端一致。

### 5.3 Database

`data/local/AppDatabase.kt`：

```kotlin
package com.example.todo.data.local

import androidx.room.Database
import androidx.room.RoomDatabase

@Database(entities = [TodoEntity::class], version = 1, exportSchema = false)
abstract class AppDatabase : RoomDatabase() {
    abstract fun todoDao(): TodoDao
}
```

## 阶段 6：Repository

`data/Todo.kt`（领域模型 + 转换）：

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

`data/TodoRepository.kt`：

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

    /** 拉全量，覆盖本地缓存 */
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
        val dto = checkNotNull(resp.data) { "服务端没有返回数据" }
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

这里的模式是**「网络成功才改本地」**：

- 写操作先请求后端，成功拿到最新数据，再写进 Room。
- Room 一变化，`observeAll()` 的 Flow 就推送新列表，界面自动刷新，不用手动通知。
- 失败时 `runCatching` 把异常包成 `Result.failure`，本地不动，界面数据保持原样。

`db.withTransaction { }` 保证「清空 + 批量插入」是一个原子操作，中途失败不会留下半张表。

## 阶段 7：ViewModel

`ui/list/TodoViewModel.kt`：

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

    // 一次性提示（错误、已删除之类），用 SharedFlow 而不是 StateFlow
    private val _messages = MutableSharedFlow<String>()
    val messages = _messages.asSharedFlow()

    init {
        refresh()
    }

    fun refresh() {
        viewModelScope.launch {
            _loading.value = true
            repo.refresh().onFailure { _messages.emit("刷新失败：${it.message}") }
            _loading.value = false
        }
    }

    fun add(title: String) {
        val trimmed = title.trim()
        if (trimmed.isEmpty()) return
        viewModelScope.launch {
            repo.add(trimmed).onFailure { _messages.emit("添加失败：${it.message}") }
        }
    }

    fun toggle(todo: Todo) {
        viewModelScope.launch {
            repo.setCompleted(todo.id, !todo.completed)
                .onFailure { _messages.emit("更新失败：${it.message}") }
        }
    }

    fun delete(todo: Todo) {
        viewModelScope.launch {
            repo.delete(todo.id).onFailure { _messages.emit("删除失败：${it.message}") }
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

**不用 Hilt 怎么创建 ViewModel？** 就是这段 `Factory`：

- `viewModelFactory { initializer { ... } }` 是官方给的写法。
- `this[APPLICATION_KEY]` 能拿到 Application，从里面取出 `container`，再取 Repository。
- 界面侧只需要 `viewModel(factory = TodoViewModel.Factory)`，不需要自己 new。

`_messages` 用 `MutableSharedFlow` 而不是 `MutableStateFlow`：错误提示是「一次性事件」，用 StateFlow 会导致转屏后重新弹一次。这正是 [SharedFlow](./viewModel.md) 那一节的场景。

## 阶段 8：列表界面

`ui/list/TodoScreen.kt`：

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
                title = { Text("待办") },
                actions = {
                    IconButton(onClick = { viewModel.refresh() }) {
                        Icon(Icons.Default.Refresh, contentDescription = "刷新")
                    }
                }
            )
        },
        snackbarHost = { SnackbarHost(snackbarHostState) },
        floatingActionButton = {
            FloatingActionButton(onClick = { showAddDialog = true }) {
                Icon(Icons.Default.Add, contentDescription = "新增")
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
                Icon(Icons.Default.Delete, contentDescription = "删除")
            }
        }
    )
}
```

几个要点：

- `contentPadding = innerPadding` 必须写，否则第一条被顶栏挡住。
- `messages` 用 `LaunchedEffect(Unit)` 收集一次，配合 SharedFlow 不会重复弹。
- `loading` 只在刷新时显示进度条，新增/删除不打断列表。

**这一步先别运行**：`TodoScreen` 里引用了下一阶段的 `AddTodoDialog`，现在编译会报错。把对话框补完再一起跑。

## 阶段 9：新增对话框

`ui/list/AddTodoDialog.kt`：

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
        title = { Text("新建待办") },
        text = {
            OutlinedTextField(
                value = text,
                onValueChange = { text = it },
                label = { Text("要做什么？") },
                singleLine = true,
                modifier = Modifier.fillMaxWidth()
            )
        },
        confirmButton = {
            TextButton(
                onClick = { onConfirm(text) },
                enabled = text.isNotBlank()
            ) { Text("添加") }
        },
        dismissButton = {
            TextButton(onClick = onDismiss) { Text("取消") }
        }
    )
}
```

**验证**：把 `MainActivity` 里的临时内容换成：

```kotlin
setContent {
    TodoTheme {
        TodoScreen(onOpenDetail = {})
    }
}
```

后端开着的话，应该能看到服务器里的数据。没有数据就用 curl 造一条：

```bash
curl -X POST http://localhost:3001/api/todos -H "Content-Type: application/json" -d "{\"title\":\"买牛奶\"}"
```

点右上角刷新按钮，条目应该出现；勾选、删除也应该同步到后端（用 `curl http://localhost:3001/api/todos` 确认）。

## 阶段 10：详情页与导航

### 10.1 详情 ViewModel

`ui/detail/TodoDetailViewModel.kt`：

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
                .onFailure { _messages.emit("保存失败：${it.message}") }
        }
    }

    companion object {
        val Factory: ViewModelProvider.Factory = viewModelFactory {
            initializer {
                val app = this[ViewModelProvider.AndroidViewModelFactory.APPLICATION_KEY] as TodoApp
                val handle = createSavedStateHandle()
                val id = checkNotNull(handle.get<Long>("id")) { "缺少路由参数 id" }
                TodoDetailViewModel(app.container.todoRepository, id)
            }
        }
    }
}
```

注意这里没有把 `SavedStateHandle` 塞给 ViewModel 的构造函数，而是**在 Factory 里取出来、转成 `todoId`** 再传进去。不用 Hilt 就没有自动注入，`createSavedStateHandle()` 要在 `initializer` 里调用。

### 10.2 详情页

`ui/detail/TodoDetailScreen.kt`：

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
                title = { Text("详情") },
                navigationIcon = {
                    IconButton(onClick = onBack) {
                        Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "返回")
                    }
                }
            )
        }
    ) { innerPadding ->
        Column(Modifier.padding(innerPadding).padding(16.dp)) {
            OutlinedTextField(
                value = title,
                onValueChange = { title = it },
                label = { Text("标题") },
                singleLine = true,
                modifier = Modifier.fillMaxWidth()
            )
            Button(
                onClick = { viewModel.rename(title) { onBack() } },
                enabled = title.isNotBlank(),
                modifier = Modifier.padding(top = 16.dp)
            ) { Text("保存") }
        }
    }
}
```

### 10.3 导航图

`nav/AppNavHost.kt`：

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

路由参数 `id` 会自动写进这个页面的 `SavedStateHandle`，所以 `TodoDetailViewModel.Factory` 里的 `createSavedStateHandle().get<Long>("id")` 能拿到值，界面上不用手动传。

最后把 `MainActivity` 里的临时内容换成：

```kotlin
setContent {
    TodoTheme {
        AppNavHost()
    }
}
```

## 阶段 11：验收清单

| 检查项         | 预期                                                       |
| -------------- | ---------------------------------------------------------- |
| 冷启动         | 先看到缓存（如果有），随后刷新出新数据                     |
| 后端关闭时启动 | 显示缓存数据 + 一条「刷新失败」提示，不白屏                |
| 新增           | 弹窗输入后添加，列表出现，**刷新网页/curl 能看到后端也有** |
| 勾选           | 标题出现删除线，重启 App 状态还在                          |
| 删除           | 条目消失，后端也删了                                       |
| 详情           | 点进详情，标题正确                                         |
| 改标题         | 保存后返回，列表同步                                       |
| 转屏           | 输入框内容不丢                                             |
| 断网           | 提示失败，已有数据不消失                                   |

**验证数据真的存到后端了**，别只看界面：

```bash
curl http://localhost:3001/api/todos
```

## 排错手册

| 现象                                               | 原因                                                                                                    |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `Cleartext HTTP traffic to 10.0.2.2 not permitted` | Manifest 没加 `android:usesCleartextTraffic="true"`                                                     |
| `Failed to connect to /10.0.2.2:3001`              | 后端没启动；或后端只监听 127.0.0.1。用 `curl http://localhost:3001/api/todos` 确认，真机还要换局域网 IP |
| 返回 400 `title 不能为空`                          | 请求体字段名写错，或 `explicitNulls` 没关，导致 PUT 带上了 `"completed": null`                          |
| 解析报 `Unknown key 'created_time'`                | DTO 漏了 `@SerialName("created_time")`                                                                  |
| 解析报 `Expected start of the object`              | 接口返回类型漏了 `ApiResponse<...>` 外层，直接当成 `TodoDto` 解析了                                     |
| `DELETE` 报解析错误                                | 后端 `data` 是 `null`，把返回类型从 `ApiResponse<Unit>` 改成 `ApiResponse<JsonElement>`                 |
| 列表不刷新                                         | Room 没写进去：检查 Repository 里写操作成功后有没有 `dao.upsert(...)`                                   |
| `Cannot create an instance of class TodoViewModel` | 忘了传 `factory = TodoViewModel.Factory`，ViewModel 没有无参构造                                        |
| 详情页 `缺少路由参数 id`                           | 路由类里的字段名不是 `id`，或 `createSavedStateHandle()` 拿的 key 对不上                                |
| 真机连不上                                         | 用了 `10.0.2.2`（只对模拟器有效），改成电脑局域网 IP；手机和电脑同一 Wi-Fi                              |
| 杀进程后数据没了                                   | 后端没启动，且本地缓存被首次刷新清空了；先确认后端正常                                                  |

## 和第一篇 Demo 的差别

|                | 旧版              | 这一版                                   |
| -------------- | ----------------- | ---------------------------------------- |
| 依赖注入       | 框架注解自动注入  | 手写 `AppContainer` + `viewModelFactory` |
| 数据来源       | 只有 Room         | 网络（Retrofit）+ Room 缓存              |
| ViewModel 创建 | `hiltViewModel()` | `viewModel(factory = Factory)`           |
| 错误处理       | 无                | `Result` + SharedFlow + Snackbar         |
| 适合           | 只学本地存储      | 接近真实项目                             |

## 往下可以加什么

1. **下拉刷新**：`PullToRefreshBox` 包住 `LazyColumn`，接到 `viewModel.refresh()`。
2. **筛选**：`TodoApi.list(completed = false)` 已经支持，顶栏加个 Tab 切换。
3. **乐观更新**：点勾选时先改本地、再发请求，失败回滚（练 `Result` 与事务）。
4. **离线队列**：断网时的增删改先存本地表，联网后批量补发（练 WorkManager）。
5. **单元测试**：给 `DefaultTodoRepository` 传一个假的 `TodoApi`，用 `runTest` 验证写库逻辑。
