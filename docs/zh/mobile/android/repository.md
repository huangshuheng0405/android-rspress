# Repository

`Repository`（仓库）不是什么框架组件，它没有基类、没有注解，就是**一个普通的类**。它唯一的工作是：**把“数据从哪来”这件事藏起来，对上只暴露“要什么数据”。**

先记住一句话：**ViewModel 只跟 Repository 打交道，不直接碰 Retrofit，也不直接碰 Room。**

## 为什么需要它

假设做一个笔记 App，没有 Repository，代码通常会写成这样：

```kotlin
class NoteViewModel(
    private val api: NoteApi,
    private val dao: NoteDao
) : ViewModel() {

    fun load() {
        viewModelScope.launch {
            val cached = dao.getAll()          // 先查数据库
            if (cached.isEmpty()) {
                val remote = api.getNotes()    // 空了就请求网络
                dao.insertAll(remote)          // 再写回数据库
                _notes.value = remote
            } else {
                _notes.value = cached
            }
        }
    }
}
```

能跑，但问题全藏在里面：

- **ViewModel 知道得太多了**。它同时依赖网络和数据库，还得知道“先查库、空了再请求”这个缓存策略。
- **没法测试**。想测界面逻辑，得同时 mock 掉 `NoteApi` 和 `NoteDao`。
- **逻辑会重复**。另一个 `SearchViewModel` 也要“先本地再网络”，这套代码得再抄一遍。
- **改不动**。哪天要把 Retrofit 换成 Ktor、Room 换成 SQLDelight，所有 ViewModel 都得跟着改。

Repository 就是把上面那段“取数据的逻辑”抽出来，单独放一个类里。

## 加了 Repository 之后

```kotlin
class NoteRepository(
    private val api: NoteApi,
    private val dao: NoteDao
) {
    // 对上层只暴露这一句：你要的笔记流，我给你
    fun observeNotes(): Flow<List<NoteEntity>> = dao.observeAll()

    // 刷新：从网络拉最新数据，写进数据库
    suspend fun refresh() = runCatching {
        val remote = api.getNotes()
        dao.replaceAll(remote.map { it.toEntity() })
    }
}
```

ViewModel 变成：

```kotlin
class NoteViewModel(private val repo: NoteRepository) : ViewModel() {

    val notes = repo.observeNotes()
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())

    fun refresh() {
        viewModelScope.launch { repo.refresh() }
    }
}
```

对比一下：ViewModel 现在**不知道**数据来自网络还是数据库，也不知道有没有缓存——它只负责“把数据变成界面状态”。

## 它在架构里的位置

```
Compose UI          只负责画界面、把事件往上报
    ↓ 状态 / 事件
ViewModel           持有界面状态，处理交互，调用 Repository
    ↓ 要数据
Repository          决定数据从哪来：网络？数据库？内存？要不要缓存？
    ↓
Remote（Retrofit）  ←→  Local（Room / DataStore）
```

每一层只认识它下面那一层：

- UI 不认识 Repository，只认识 ViewModel 暴露的状态。
- ViewModel 不认识 Retrofit / Room，只认识 Repository。
- Repository 是唯一同时认识网络和数据库的地方。

这样任何一层内部换实现，上层都不用动。

## 它该做什么、不该做什么

**该做的：**

| 职责         | 说明                                       |
| ------------ | ------------------------------------------ |
| 选择数据源   | 先读缓存还是先请求网络，由它决定           |
| 实现缓存策略 | 请求成功后写库、判断缓存是否过期           |
| 合并多个来源 | 把本地数据和网络数据拼起来（`combine`）    |
| 模型转换     | 网络 DTO、数据库 Entity 转成界面要用的模型 |
| 统一错误处理 | 把异常转成 `Result` 或自定义错误类型       |

**不该做的：**

| 反例                                  | 原因                                                               |
| ------------------------------------- | ------------------------------------------------------------------ |
| 持有 `StateFlow<UiState>`、`LiveData` | 界面状态是 ViewModel 的事，Repository 不该知道 UI 长什么样         |
| 处理点击事件                          | 它不认识“点击”，只认识“刷新”“删除”这种数据操作                     |
| 持有 `Activity` / `Fragment` / `View` | 会内存泄漏。需要 Context 时只传 `applicationContext`               |
| 持有 ViewModel 的引用                 | 同上，而且方向反了                                                 |
| 什么都往里塞，变成一个几千行的类      | 按业务拆：`NoteRepository`、`UserRepository`、`SettingsRepository` |

判断标准很简单：**这个类能不能在没有 Android 界面的情况下跑？** 能，才像个 Repository。

## 缓存策略

这是 Repository 存在的最大理由，也是面试常问的地方。常见三种：

| 策略     | 行为                         | 适合                               |
| -------- | ---------------------------- | ---------------------------------- |
| 网络优先 | 先请求，失败时回落到本地缓存 | 数据时效性强、不怕慢（新闻、价格） |
| 本地优先 | 先显示本地，后台静默刷新     | 大多数列表页（笔记、消息、商品）   |
| 只读本地 | 网络只负责写库，UI 只读库    | 离线优先 App，Google 官方推荐      |

### 离线优先的写法

思路：**数据库是唯一的数据来源，网络只负责往数据库里写。**

```kotlin
class NoteRepository(
    private val api: NoteApi,
    private val dao: NoteDao
) {
    // UI 只看这条流，数据库一变就自动推送
    fun observeNotes(): Flow<List<NoteEntity>> = dao.observeAll()

    // 网络请求成功 → 写库 → Room 自动通知上面的 Flow
    suspend fun refresh(): Result<Unit> = runCatching {
        val remote = api.getNotes()
        dao.replaceAll(remote.map { it.toEntity() })
    }
}
```

好处：

- 断网时照样能看，界面不会白屏。
- 不需要在 UI 层手动“合并”网络结果和本地结果，数据只有一份。
- 网络失败也不影响已有数据展示，错误只用来提示“刷新失败”。

ViewModel 里只需要：

```kotlin
init { refresh() }   // 进页面拉一次

fun refresh() = viewModelScope.launch {
    val result = repo.refresh()
    if (result.isFailure) {
        _toast.emit("刷新失败，请检查网络")
    }
}
```

### 两个来源合并

有些场景确实需要“网络 + 本地”同时用，比如本地有收藏标记、网络有最新标题：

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

能用上面的“只读数据库”方案解决时，就别用 `combine`——合并逻辑越多，越容易出 bug。

## 模型转换

三个地方的数据长不一样，转换放在 Repository 里：

```kotlin
// 网络层：后端字段是蛇形命名，时间戳是字符串
data class NoteDto(
    val id: Long,
    val title: String,
    @SerialName("updated_at") val updatedAt: String
)

// 数据库层：列名和下划线，时间存 Long
@Entity(tableName = "notes")
data class NoteEntity(
    @PrimaryKey val id: Long,
    val title: String,
    val updatedAt: Long
)

// 界面层：只关心要显示什么
data class Note(val id: Long, val title: String, val updatedAt: Long)
```

转换函数写成扩展函数：

```kotlin
fun NoteDto.toEntity() = NoteEntity(
    id = id,
    title = title,
    updatedAt = Instant.parse(updatedAt).toEpochMilli()
)

fun NoteEntity.toNote() = Note(id = id, title = title, updatedAt = updatedAt)
```

小项目里 `Note` 这一层（domain model）可以省掉，直接把 `NoteEntity` 交给 UI。省了代码，代价是数据库结构一变，界面代码就要跟着改。

## 接口 + 实现

小项目可以直接写 `class NoteRepository`。项目一大，更推荐先写接口：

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

好处是测试时可以塞一个假实现，不用真的起网络和数据库：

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

## 用 Hilt 提供

Repository 一般做成**单例**（它本身无状态，只持有 api 和 dao）。用 Hilt 的话：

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

ViewModel 里直接注入，不用自己 new：

```kotlin
@HiltViewModel
class NoteViewModel @Inject constructor(
    private val repo: NoteRepository
) : ViewModel()
```

不用 Hilt 就手动组装一次，别在每个 ViewModel 里各 new 一个。

## 常见坑

**1. 让 Repository 返回 `UiState`**

```kotlin
// ❌ 它在描述界面，不是在描述数据
suspend fun load(): UiState<List<Note>>
```

Repository 返回**数据**，`UiState` 由 ViewModel 组装。否则换个界面（比如桌面小组件）就得再写一个 Repository。

**2. 网络异常直接往上抛**

`IOException`、`HttpException` 抛到 ViewModel，界面层要么崩，要么在每处 `try/catch`。统一在 Repository 转成 `Result`：

```kotlin
suspend fun refresh(): Result<Unit> = runCatching { ... }
```

**3. 传 `Context` 进去还存成字段**

```kotlin
// ❌ 传 Activity 会泄漏
class NoteRepository(private val context: Context)
```

确实需要 Context（比如打开 DataStore）时，只用 `applicationContext`，而且最好在构造 Repository 之前就把 DataStore 实例取好。

**4. Repository 里用 `viewModelScope`**

`viewModelScope` 是 ViewModel 的东西。Repository 的方法应该是 `suspend` 或返回 `Flow`，由调用方决定在哪个 scope 里跑。

**5. 一个 Repository 管所有业务**

`AppRepository` 里塞了用户、笔记、设置、支付……最后谁都改不动。按业务边界拆。

**6. 缓存策略写在 ViewModel**

“先看本地、空了再请求”这种逻辑散在多个 ViewModel 里，改一处漏一处。它属于 Repository。

## 小结

- Repository = **数据来源的抽象层**，一个普通类，没有特殊 API。
- 它的价值在于：**ViewModel 不用知道数据从网络还是数据库来**。
- 最常用的模式是**离线优先**：网络写库，UI 读库，数据只有一份。
- 判断放不放进 Repository 的标准：**它是不是在“取数据/存数据”**。是 → 放；在描述界面 → 不放。

相关页面：[ViewModel](./viewModel.md)、[本地存储](./store.md)、[Network](./network.md)
