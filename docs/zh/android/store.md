# 本地存储

| 方案                  | 适合存什么                                 | 特点                                             |
| --------------------- | ------------------------------------------ | ------------------------------------------------ |
| **DataStore**         | 设置项、开关、少量键值数据                 | 协程/Flow、异步、事务安全,替代 SharedPreferences |
| **Room**              | 结构化、有关系的数据(列表、缓存、离线数据) | SQLite 封装,编译期检查 SQL,支持 Flow             |
| **文件存储**          | 图片、音视频、JSON、下载文件               | 分内部存储和外部存储                             |
| **SharedPreferences** | 老项目的键值数据                           | 已不推荐新项目使用                               |
| **Android Keystore**  | 密钥、令牌等敏感数据的加密                 | 密钥存放在系统安全区,不可导出                    |

## DataStore

`DataStore`是Jetpack提供的**异步、事务安全的小数据存储方案**，用来代替`SharedPreferences`。它基于**Kotlin协程+Flow**，数据以文件形式保存在应用私有目录（`files/datastore`）

适合存放：

- 用户设置（深色模式、语言、字体大小）
- 登录状态标志、引导页是否已看过
- 少量清理数据

**不合适**存放：大量数据、需要查询/排序/关联的数据、高频写入的数据，这些用Room

两种类型

|                  | Preferences DataStore | Proto DataStore                    |
| ---------------- | --------------------- | ---------------------------------- |
| 数据形式         | 键值对                | 自定义数据类(强类型)               |
| 是否需要定义结构 | 不需要                | 需要(Protobuf 或自定义 Serializer) |
| 类型安全         | 靠 Key 的类型约束     | 编译期强类型                       |
| 适合             | 零散的简单设置        | 结构化的一组设置对象               |
| 上手难度         | 低                    | 中                                 |

### Preferences DataStore

比较常用

#### 依赖

```kotlin
implementation("androidx.datastore:datastore-preferences:$datastore_version")
```

#### 创建实例

用属性委托，声明在文件顶层：

```kotlin
val Context.settingsDataStore: DataStore<Preferences> by preferencesDataStore(name = "settings")
```

`name = "settings"` 会生成文件 `/data/data/<包名>/files/datastore/settings.preferences_pb`。

> 重点:**同一个文件在同一进程里只能有一个 DataStore 实例**,否则会抛 `IllegalStateException`。用顶层委托或依赖注入单例就能保证这点。

#### 定义Key

Key是带类型的，不同类型用不同工厂函数：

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

支持的类型:`Int`、`Long`、`Float`、`Double`、`Boolean`、`String`、`Set<String>`。**不支持自定义对象和 List**,需要的话要自己转成 JSON 字符串存,不过这种情况更推荐用 Proto DataStore 或 Room。

#### 读取

`dataStore.data`是一个`Flow<Preferences>`，每次数据变化都会重新发射：

```kotlin
val darkModeFlow: Flow<Boolean> = context.settingsDataStore.data
    .catch { e ->
        // 读文件出错时给默认值,而不是让 Flow 崩溃
        if (e is IOException) emit(emptyPreferences()) else throw e
    }
    .map { prefs -> prefs[PrefKeys.DARK_MODE] ?: false }
```

只想读一次当前值：

```kotlin
val current = context.settingsDataStore.data.first()[PrefKeys.DARK_MODE] ?: false
```

> 注意:不要用 `runBlocking` 在主线程里读 DataStore,首次读取要加载磁盘文件,会卡顿甚至 ANR。

#### 写入

`edit`是挂起函数，在内部自动切换到IO线程，**整个修改是原子事务**

```kotlin
suspend fun setDarkMode(enabled: Boolean) {
    context.settingsDataStore.edit { prefs ->
        prefs[PrefKeys.DARK_MODE] = enabled
    }
}

// 同时改多个值,要么全成功要么全失败
context.settingsDataStore.edit { prefs ->
    prefs[PrefKeys.USERNAME] = "Tom"
    prefs[PrefKeys.LAUNCH_COUNT] = (prefs[PrefKeys.LAUNCH_COUNT] ?: 0) + 1
}

// 删除
context.settingsDataStore.edit { it.remove(PrefKeys.USERNAME) }
context.settingsDataStore.edit { it.clear() }
```

`edit` 的 lambda 里读到的是当前最新值,所以"读取-修改-写入"这类计数操作是**线程安全**的,这是比 SharedPreferences 好的地方。

### Proto DataStore

当你有一组结构化设置时,用它比散落的 Key 更清晰。官方原生支持 Protobuf,但也可以用 **Kotlin Serialization(JSON)** 自定义 `Serializer`,不用学 `.proto`,更轻量。

#### 依赖

```kotlin
implementation("androidx.datastore:datastore:$datastore_version")
implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:$serialization_version")
// 并启用 kotlin-serialization 插件
```

#### 定义数据类和Serialize

```kotlin
@Serializable
data class UserSettings(
    val darkMode: Boolean = false,
    val language: String = "zh",
    val fontScale: Float = 1f,
    val favoriteIds: List<Int> = emptyList()    // 支持 List,Preferences 版做不到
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
            throw CorruptionException("无法读取 UserSettings", e)
        }

    override suspend fun writeTo(t: UserSettings, output: OutputStream) {
        output.write(
            Json.encodeToString(UserSettings.serializer(), t).encodeToByteArray()
        )
    }
}
```

读取出错时抛 `CorruptionException`,配合 `corruptionHandler` 可以重置回默认值。

#### 创建与使用

```kotlin
val Context.userSettingsStore: DataStore<UserSettings> by dataStore(
    fileName = "user_settings.json",
    serializer = UserSettingsSerializer
)
```

```kotlin
// 读:data 直接就是 UserSettings
val settingsFlow: Flow<UserSettings> = context.userSettingsStore.data

// 写:updateData,不可变对象用 copy
suspend fun setDarkMode(enabled: Boolean) {
    context.userSettingsStore.updateData { it.copy(darkMode = enabled) }
}
```

## Room

| 特性     | DataStore                        | Room                           |
| -------- | -------------------------------- | ------------------------------ |
| 数据类型 | 键值对（简单类型 + JSON 字符串） | 关系型（表、行、列）           |
| 查询能力 | 只能按 Key 读取                  | 支持 SQL 查询、排序、条件过滤  |
| 数据量   | 少量数据（配置、Token）          | 大量数据（聊天记录、文章列表） |
| 复杂关系 | 不支持                           | 支持多表关联                   |
| 学习成本 | 低                               | 中等（需学 SQL + 注解）        |
| 典型场景 | 用户信息、搜索历史               | 聊天记录、文章列表、离线缓存   |

`Room` 是 Jetpack 在 SQLite 之上的 **ORM（对象关系映射）** 层：把表结构写成带注解的 Kotlin 类，Room 在**编译期**生成实现并校验 SQL。字段名写错、SQL 语法错，编译就报错，而不是等到运行时崩溃。

适合存结构化、需要查询/排序/过滤、有表关联、数据量大的数据：聊天记录、文章列表、离线缓存、播放历史。

### 添加依赖

```kotlin
plugins {
    id("com.google.devtools.ksp") version "2.0.21-1.0.28"
}

dependencies {
    implementation("androidx.room:room-runtime:$room_version")
    ksp("androidx.room:room-compiler:$room_version")
}
```

两点要注意：

- `ksp` 的版本必须和 Kotlin 版本对应（格式是 `<Kotlin 版本>-<KSP 版本>`），对不上直接编译失败。
- 2.6.x 及以前还要额外加 `androidx.room:room-ktx` 才有协程和 Flow 支持；**2.7.0 起 ktx 已经合并进 `room-runtime`**，不用再加。

### 三件套

#### Entity：表结构

```kotlin
@Entity(tableName = "notes")
data class NoteEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val title: String,
    val content: String,
    @ColumnInfo(name = "created_at") val createdAt: Long = System.currentTimeMillis()
)
```

- 类名默认就是表名，用 `tableName` 可以改。
- 主键自增时给 `id` 一个默认值 `0`，真实 id 由 Room 插入时生成。
- 字段用驼峰、列名用下划线时，用 `@ColumnInfo(name = ...)` 做映射。
- 字段类型有限（基本类型、`String`、`ByteArray` 等），其他类型要写 `TypeConverter`。

#### Dao：数据访问

```kotlin
@Dao
interface NoteDao {

    // 返回 Flow：表里数据一变，Flow 自动重新发射
    @Query("SELECT * FROM notes ORDER BY created_at DESC")
    fun observeAll(): Flow<List<NoteEntity>>

    @Query("SELECT * FROM notes WHERE id = :id")
    suspend fun findById(id: Long): NoteEntity?

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(note: NoteEntity): Long      // 返回新行的 rowId

    @Update
    suspend fun update(note: NoteEntity)

    @Delete
    suspend fun delete(note: NoteEntity)

    @Query("DELETE FROM notes WHERE id = :id")
    suspend fun deleteById(id: Long)
}
```

- `@Insert` / `@Update` / `@Delete` 是便捷注解，带条件的批量操作就用 `@Query` 自己写 SQL。
- **写操作一律用 `suspend`**，Room 内部会切到自己的线程池，不需要你再套 `withContext(Dispatchers.IO)`。
- 查询返回 `Flow<T>` 时是冷的：没人订阅就不查，有订阅才查，表变化后自动推送新结果。

#### Database：入口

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

`exportSchema = true` 会把表结构导出成 JSON，写 Migration 和测试时要对照它。数据库实例必须是**单例**，重复 open 同一个文件代价很高；用 Hilt 的话直接 `@Provides @Singleton` 提供，不用手写单例。

### 接进 Repository / ViewModel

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

`stateIn` 把冷流变成 `StateFlow`；`WhileSubscribed(5_000)` 表示 UI 不可见 5 秒后停止收集，避免退到后台还在查库。

### 表关系

一对多用外键 + `@Relation`：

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
    indices = [Index("authorId")]      // 外键列一定要建索引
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

查询这个组合对象时必须加 `@Transaction`，保证两张表读到的是同一时刻的数据：

```kotlin
@Transaction
@Query("SELECT * FROM Author")
fun observeAuthorsWithBooks(): Flow<List<AuthorWithBooks>>
```

### TypeConverter

`Date`、`List<String>`、枚举这类 Room 不认识的类型，要自己转成能存的类型：

```kotlin
class Converters {
    @TypeConverter
    fun fromStringList(value: List<String>): String = value.joinToString("|")

    @TypeConverter
    fun toStringList(value: String): List<String> =
        if (value.isEmpty()) emptyList() else value.split("|")
}
```

挂到 Database 上全局生效：

```kotlin
@Database(entities = [NoteEntity::class], version = 1)
@TypeConverters(Converters::class)
abstract class AppDatabase : RoomDatabase()
```

也可以用 `kotlinx.serialization` 把整个对象序列化成 JSON 存，适合字段多、结构经常变的场景。

### 迁移

改了表结构就要升 `version` 并提供迁移，否则运行时直接抛 `IllegalStateException`。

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

`fallbackToDestructiveMigration()` 很省事，但它会**删库重建**，只能在开发期用，上线前必须去掉。

### 常见坑

**1. 在主线程查询直接崩**

非 `suspend`、非 `Flow` 的 Dao 方法会在调用线程同步执行，主线程调用会抛异常。统一用 `suspend` 或 `Flow`。

**2. 以为要自己切 IO 线程**

`suspend` 的 Dao 方法已经跑在 Room 的查询线程池里，外面再包一层 `withContext(Dispatchers.IO)` 是多余的。

**3. 返回 `Flow` 却不订阅**

`Flow` 是冷的，`observeAll()` 只是创建了一个流对象，没有 `collect` / `stateIn` 就不会执行任何查询。

**4. 实体类里放了 Room 不认识的类型**

编译期会报 `Cannot figure out how to save this field`，加 `TypeConverter` 就能解决。

**5. 外键字段忘了建索引**

`@ForeignKey` 的 `childColumns` 不建索引，关联查询会退化成全表扫描，数据一多非常慢。

**6. 每次 `databaseBuilder` 都新建实例**

同一个数据库文件开多个实例会互相看不见对方的事务，也可能直接崩。用单例或 Hilt 保证唯一。

## 存储位置

### 整体结构

Android基于Linux，分为几个区域

```
/data                          ← userdata 分区(用户数据区)
 ├─ /data/data/<包名>/         ← 应用私有目录(内部存储)
 ├─ /data/user/0/<包名>/       ← 同上(实际路径,/data/data 是它的链接)
 └─ /data/media/0/             ← 共享存储的真实位置

/storage/emulated/0/           ← 用户看到的"手机存储"(共享存储)
/sdcard                        ← 指向上面的快捷方式
```

### 应用私有目录

路径:`/data/data/<包名>/`(多用户时为 `/data/user/<用户ID>/<包名>/`)

```
/data/data/com.example.app/
 ├─ files/            ← context.filesDir
 ├─ cache/            ← context.cacheDir
 ├─ databases/        ← Room / SQLite 数据库文件
 │    ├─ app.db
 │    ├─ app.db-wal   ← 预写日志
 │    └─ app.db-shm
 ├─ shared_prefs/     ← SharedPreferences 的 XML 文件
 │    └─ old_prefs.xml
 └─ datastore/        ← DataStore 文件
      └─ settings.preferences_pb
```

对于关系：

| 方案                    | 实际文件                                                                    |
| ----------------------- | --------------------------------------------------------------------------- |
| Room                    | `databases/xxx.db`(SQLite 文件)                                             |
| DataStore (Preferences) | `files/datastore/xxx.preferences_pb`(Protobuf 二进制)。注意是在 `files/` 下 |
| DataStore (Proto)       | `files/datastore/` 下你指定的文件名                                         |
| SharedPreferences       | `shared_prefs/xxx.xml`                                                      |
| `filesDir` / `cacheDir` | `files/`、`cache/`                                                          |

要点:

- 每个应用在系统里有独立的 Linux 用户 ID(UID),这个目录的权限只属于该 UID,所以别的应用**读不了**。这就是"沙箱隔离"。
- 卸载应用或用户点"清除数据"时,整个目录被删除。

### 共享存储

路径:`/storage/emulated/0/`,例如:

```
/storage/emulated/0/
 ├─ DCIM/          ← 相机照片
 ├─ Pictures/      ← 图片
 ├─ Download/      ← 下载
 ├─ Documents/
 ├─ Music/
 └─ Android/data/  ← 各应用的外部专属目录
```

MediaStore 写入的图片、视频就落在这里。卸载应用后**不会删除**。

## 案例

这里以Todo为例子

```kotlin title="TodoPreference.kt"
// 第1步：给 TodoItem 加 @Serializable 注解
@Serializable
data class TodoItem(
    val id: String = java.util.UUID.randomUUID().toString(),
    val text: String,
    val isDone: Boolean = false
)

// 第2步：创建 DataStore 操作类
class TodoPreferences(context: Context) {
    private val dataStore = context.dataStore

    // JSON 解析器（第8讲学的）
    private val json = Json { ignoreUnknownKeys = true }

    // 定义 Key：存 JSON 字符串
    private val TODO_KEY = stringPreferencesKey("todo_list")

    /** 保存待办列表 → 序列化成 JSON → 存入 DataStore */
    suspend fun saveTodos(todos: List<TodoItem>) {
        val jsonStr = json.encodeToString(ListSerializer(TodoItem.serializer()), todos)
        dataStore.edit { it[TODO_KEY] = jsonStr }
    }

    /** 从 DataStore 读取 JSON → 反序列化成 List<TodoItem> */
    suspend fun loadTodos(): List<TodoItem> {
        return dataStore.data.map { prefs ->
            val jsonStr = prefs[TODO_KEY] ?: ""
            if (jsonStr.isEmpty()) emptyList()
            else json.decodeFromString(ListSerializer(TodoItem.serializer()), jsonStr)
        }.first()
    }
}
```

- `@Serializable` → 让 TodoItem 支持 JSON 序列化（第8讲学的）
- `json.encodeToString(ListSerializer(TodoItem.serializer()), todos)` → 把列表转成 JSON 字符串，如 `[{"id":"1","text":"买菜","isDone":false}]`
- `json.decodeFromString(ListSerializer(TodoItem.serializer()), jsonStr)` → 把 JSON 字符串转回 `List<TodoItem>`
- `stringPreferencesKey("todo_list")` → 创建字符串类型的 Key，类似 Map 的键
- `dataStore.edit { it[TODO_KEY] = jsonStr }` → 修改数据，`it` 是可编辑的 Preferences 对象
- `dataStore.data` → 返回 `Flow<Preferences>`，数据变化时自动通知
- `.first()` → 取 Flow 的第一个值（suspend 函数，需要在协程中调用）

### ViewModel

接入ViewModel

```kotlin title="TodoViewModel.kt"
import androidx.lifecycle.AndroidViewModel
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.compose.viewModel

class TodoViewModel(application: Application) : AndroidViewModel(application) {
    // UI 状态：待办列表（第7讲学的 StateFlow）
    private val _todos = MutableStateFlow<List<TodoItem>>(emptyList())
    val todos = _todos.asStateFlow()

    // DataStore 操作类
    private val preferences = TodoPreferences(application)

    init {
        // App 启动时从 DataStore 加载待办列表
        viewModelScope.launch {
            _todos.value = preferences.loadTodos()
        }
    }

    /** 保存到 DataStore */
    private fun saveToDataStore(todos: List<TodoItem>) {
        viewModelScope.launch {
            preferences.saveTodos(todos)
        }
    }

    /** 添加待办 */
    fun addTodo(text: String) {
        val newTodo = TodoItem(text = text)
        val updated = _todos.value + newTodo
        _todos.value = updated
        saveToDataStore(updated)
    }

    /** 切换完成状态 */
    fun toggleTodo(id: String) {
        val updated = _todos.value.map {
            if (it.id == id) it.copy(isDone = !it.isDone) else it
        }
        _todos.value = updated
        saveToDataStore(updated)
    }

    /** 删除待办 */
    fun deleteTodo(id: String) {
        val updated = _todos.value.filter { it.id != id }
        _todos.value = updated
        saveToDataStore(updated)
    }
}
```

- `init { }` → ViewModel 创建时自动执行，从 DataStore 加载之前保存的待办
- 每次增删改后都调用 `saveToDataStore(updated)` → **立即持久化**，不怕 App 崩溃或重启
- `_todos.value + newTodo` → 列表拼接，返回新列表（Kotlin 列表不可变，每次操作返回新列表）
- `AndroidViewModel(application)` → 需要 Context 来创建 TodoPreferences，所以用 AndroidViewModel 而非 ViewModel

### UI

静态页面

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun TodoScreen(viewModel: TodoViewModel = viewModel()) {
    val todos by viewModel.todos.collectAsState()  // ← 从 ViewModel 获取状态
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
                    label = { Text("输入待办事项") },
                    singleLine = true,
                    modifier = Modifier.weight(1f)
                )
                Button(
                    onClick = {
                        if (inputText.isNotBlank()) {
                            viewModel.addTodo(inputText.trim())  // ← 改为调 ViewModel
                            inputText = ""
                        }
                    }
                ) { Text("添加") }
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
                                Icon(Icons.Default.Close, contentDescription = "删除")
                            }
                        }
                    }
                }
            }

            if (todos.isEmpty()) {
                Box(modifier = Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                    Text("还没有待办，添加一个吧！", color = Color.Gray)
                }
            }
        }
    }
}
```

- `val todos by viewModel.todos.collectAsState()` → 从 ViewModel 获取状态，替代 `remember`
- `viewModel.addTodo(...)` → 调用 ViewModel 方法，替代直接修改 `remember` 状态
- ViewModel 内部自动持久化到 DataStore，UI 不用关心存储细节

验证：添加几个待办 -> 关闭App -> 重新打开 -> 待办列表还在，说明数据已经持久化到本地了
