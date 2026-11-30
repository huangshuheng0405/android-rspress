# Hilt

Hilt 是 Google 的**依赖注入框架**（底层是 Dagger）。一句话概括：**你告诉它“我需要什么”和“怎么造”，它负责把对象组装好递给你**，不用再一层层手动 `new`。

## 它解决什么问题

先看没有 Hilt 时常见的写法：

```kotlin
class NoteViewModel : ViewModel() {
    private val repo = DefaultNoteRepository(
        api = RetrofitClient.noteApi,
        dao = AppDatabase.get(context).noteDao()
    )
}
```

问题一目了然：

- **ViewModel 知道得太多了**。它得知道 `NoteRepository` 怎么造，还得知道 Repository 需要 `NoteApi` 和 `NoteDao`。
- **依赖链一深就失控**。Repository 需要 Api，Api 需要 Retrofit，Retrofit 需要 OkHttp，OkHttp 需要拦截器，拦截器需要 TokenStore……每一层都要手动传。
- **测试没法替换**。想给 ViewModel 塞一个假的 Repository，只能改代码。
- **单例靠自觉**。`OkHttpClient` 该全局一个，但没人拦着你在三个地方各 new 一个。

Hilt 把这些“怎么造对象”的活接过去：你在构造函数上标 `@Inject`，Hilt 就知道怎么创建它；你在 Module 里写 `@Provides`，Hilt 就知道第三方类怎么造。要用的时候，一个 `@Inject` 字段就拿到了。

## 四个核心注解

| 注解                    | 写在哪                        | 作用                                |
| ----------------------- | ----------------------------- | ----------------------------------- |
| `@HiltAndroidApp`       | `Application` 类              | 生成依赖容器的根，整个 App 的起点   |
| `@AndroidEntryPoint`    | Activity / Fragment / Service | 标记这个类可以接收注入              |
| `@Inject`               | 构造函数、字段                | “我需要这个依赖” / “这样可以创建我” |
| `@Module` + `@Provides` | 普通类 / object               | “这个类型这样创建”                  |

记住这个分工：**自己写的类用 `@Inject constructor`，第三方的类（Retrofit、OkHttp、Room）用 `@Module` + `@Provides`。**

## 第一步：加依赖

```kotlin
plugins {
    id("com.google.dagger.hilt.android") version "2.51.1"
    id("com.google.devtools.ksp") version "2.0.21-1.0.28"
}

dependencies {
    implementation("com.google.dagger:hilt-android:2.51.1")
    ksp("com.google.dagger:hilt-compiler:2.51.1")

    // Compose 里用 hiltViewModel() 需要
    implementation("androidx.hilt:hilt-navigation-compose:1.2.0")
}
```

新项目用 **KSP**，不要用 KAPT——KAPT 慢很多，而且 Hilt 2.48 之后已经支持 KSP。

## 第二步：标记 Application

```kotlin
@HiltAndroidApp
class App : Application()
```

必须在 `AndroidManifest.xml` 里注册：

```xml
<application android:name=".App" ... />
```

漏了这一步，运行时会报 `Hilt Activity must be attached to an @HiltAndroidApp Application`。**这是新手遇到的第一个坑。**

## 第三步：标记能注入的类

```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {

    @Inject lateinit var analytics: AnalyticsService

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        analytics.track("open")
    }
}
```

规则：

- `@Inject` 的字段**不能是 `private`**，Hilt 需要在外部赋值。用 `lateinit var`（非空）或可空类型。
- Activity 里的注入发生在 `super.onCreate()` 之后，所以在 `onCreate` 之前用会崩。
- 只有标了 `@AndroidEntryPoint` 的类才能注入。Fragment 依赖的 Activity 也必须标了，否则运行时报错。

## 第四步：构造函数注入（最常用）

自己的类，直接在构造函数上加 `@Inject`：

```kotlin
class NoteRepository @Inject constructor(
    private val api: NoteApi,
    private val dao: NoteDao
)
```

就这么简单。之后任何地方 `@Inject` 它都能拿到，**不需要写 Module**。

前提是它的参数（`NoteApi`、`NoteDao`）也必须能被 Hilt 提供——要么它们也有 `@Inject constructor`，要么在 Module 里用 `@Provides` 声明过。少了一个，编译期就会报 `MissingBinding`。

## 第五步：Module + @Provides

第三方类没法改构造函数，只能告诉 Hilt 怎么造：

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    @Provides
    @Singleton
    fun provideOkHttp(): OkHttpClient = OkHttpClient.Builder()
        .connectTimeout(15, TimeUnit.SECONDS)
        .build()

    @Provides
    @Singleton
    fun provideRetrofit(client: OkHttpClient, json: Json): Retrofit =
        Retrofit.Builder()
            .baseUrl(BuildConfig.BASE_URL)
            .client(client)
            .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
            .build()

    @Provides
    @Singleton
    fun provideNoteApi(retrofit: Retrofit): NoteApi = retrofit.create(NoteApi::class.java)
}
```

几个要点：

- `@InstallIn(SingletonComponent::class)` 表示这些依赖挂在整个 App 的容器上，全局可用。
- `@Provides` 方法的**参数**由 Hilt 自动填，所以 `provideRetrofit(client, json)` 不用你操心怎么传。
- `@Singleton` 保证这个方法只执行一次，之后都复用同一个实例。

## @Binds：接口 → 实现

如果类有接口（比如 `NoteRepository` 是接口，`DefaultNoteRepository` 是实现），用 `@Binds`：

```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {

    @Binds
    @Singleton
    abstract fun bindNoteRepository(impl: DefaultNoteRepository): NoteRepository
}
```

`@Binds` 和 `@Provides` 的区别：

|        | `@Provides`            | `@Binds`                                   |
| ------ | ---------------------- | ------------------------------------------ |
| 所在类 | `object` 或普通类      | **必须是 `abstract class` 或 `interface`** |
| 方法体 | 有，自己 new 对象      | 没有，只是个抽象声明                       |
| 适合   | 第三方类、需要构造逻辑 | 接口指向唯一实现                           |

`@Binds` 的写法读起来像“把 `NoteRepository` 绑定到 `DefaultNoteRepository`”。`DefaultNoteRepository` 自己要有 `@Inject constructor`，否则还是 `MissingBinding`。

## 作用域：决定对象活多久

默认情况下，**每次注入都创建一个新对象**。要共享，就加作用域：

| 注解                      | 对象活多久               | 用在                                 |
| ------------------------- | ------------------------ | ------------------------------------ |
| 不加                      | 每次注入都是新的         | 无状态、便宜的类                     |
| `@Singleton`              | 整个 App                 | OkHttp、Retrofit、数据库、Repository |
| `@ActivityRetainedScoped` | 跨配置变更（转屏不重建） | 需要跟着 ViewModel 活的              |
| `@ViewModelScoped`        | 单个 ViewModel           | ViewModel 内部的共享状态             |
| `@ActivityScoped`         | 单个 Activity            | 只在 Activity 内共享的               |
| `@FragmentScoped`         | 单个 Fragment            | Fragment 内的                        |

**注意**：作用域注解必须和 `@InstallIn` 的组件匹配。在 `SingletonComponent` 的 Module 里写 `@ActivityScoped`，编译直接报错。

## @InstallIn 的组件

| 组件                        | 生命周期       | 能注入到                     |
| --------------------------- | -------------- | ---------------------------- |
| `SingletonComponent`        | Application    | 全局，绝大多数 Module 用这个 |
| `ActivityRetainedComponent` | 跨配置变更     | ViewModel 的父容器           |
| `ViewModelComponent`        | 单个 ViewModel | `@HiltViewModel` 内部        |
| `ActivityComponent`         | Activity       | Activity、它里面的 Fragment  |
| `FragmentComponent`         | Fragment       | Fragment                     |
| `ServiceComponent`          | Service        | Service                      |

九成场景 `SingletonComponent` 就够。只有在“这个依赖只该在某个 ViewModel 里共享”时才用 `ViewModelComponent`。

## @HiltViewModel

ViewModel 有专门的注解：

```kotlin
@HiltViewModel
class NoteViewModel @Inject constructor(
    private val repo: NoteRepository
) : ViewModel() {

    val notes = repo.observeNotes()
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
}
```

获取方式：

```kotlin
// Activity / Fragment
private val viewModel: NoteViewModel by viewModels()

// Compose
@Composable
fun NoteScreen(viewModel: NoteViewModel = hiltViewModel()) { ... }

// Compose + 导航参数（从 SavedStateHandle 取）
@Composable
fun NoteDetailScreen(viewModel: NoteDetailViewModel = hiltViewModel()) { ... }
```

`@HiltViewModel` 会自动把 `SavedStateHandle` 注入到构造函数，导航传参不用手写 Factory：

```kotlin
@HiltViewModel
class NoteDetailViewModel @Inject constructor(
    private val repo: NoteRepository,
    savedStateHandle: SavedStateHandle
) : ViewModel() {
    private val noteId: Long = checkNotNull(savedStateHandle["id"])
}
```

## @Qualifier：同类型多个实例

当两个依赖是同一个类型（两个 `Retrofit`、两个 `String`、两个 `CoroutineDispatcher`），Hilt 分不清该给哪个，需要打标签：

```kotlin
@Qualifier
@Retention(AnnotationRetention.BINARY)
annotation class MainRetrofit

@Qualifier
@Retention(AnnotationRetention.BINARY)
annotation class PayRetrofit
```

```kotlin
@Provides @Singleton @MainRetrofit
fun provideMainRetrofit(client: OkHttpClient): Retrofit = ...

@Provides @Singleton @PayRetrofit
fun providePayRetrofit(client: OkHttpClient): Retrofit = ...
```

用的时候：

```kotlin
class PayRepository @Inject constructor(
    @PayRetrofit private val retrofit: Retrofit
)
```

常见用途：多 BaseUrl、`Dispatchers.IO` 和 `Dispatchers.Default`（参数是 `CoroutineDispatcher`，类型一样）、`baseUrl` 和 `apiKey`（都是 `String`）。

## 上下文注入：Application Context

需要 Context 时，别注入 Activity 的：

```kotlin
class TokenStore @Inject constructor(
    @ApplicationContext private val context: Context
)
```

- `@ApplicationContext`：Application 的 Context，活到进程结束，安全。
- `@ActivityContext`：当前 Activity 的 Context，注入到长生命周期的对象里会内存泄漏。

只为了 `context.getString(...)`、`context.getSharedPreferences(...)` 这类操作，一律用 `@ApplicationContext`。

## 串起来：完整的一条链

```kotlin
// 1. 数据库（第三方，用 Module）
@Module @InstallIn(SingletonComponent::class)
object DatabaseModule {
    @Provides @Singleton
    fun provideDatabase(@ApplicationContext context: Context): AppDatabase =
        Room.databaseBuilder(context, AppDatabase::class.java, "app.db").build()

    @Provides
    fun provideNoteDao(db: AppDatabase): NoteDao = db.noteDao()
}

// 2. 接口实现自己的类（用 @Inject constructor）
class DefaultNoteRepository @Inject constructor(
    private val api: NoteApi,
    private val dao: NoteDao
) : NoteRepository { /* ... */ }

// 3. 接口 → 实现（用 @Binds）
@Module @InstallIn(SingletonComponent::class)
abstract class RepositoryModule {
    @Binds @Singleton
    abstract fun bindNoteRepository(impl: DefaultNoteRepository): NoteRepository
}

// 4. ViewModel 直接用
@HiltViewModel
class NoteViewModel @Inject constructor(
    private val repo: NoteRepository
) : ViewModel()
```

整条链上，**没有一个地方手动 new 过对象**，也没有任何地方把 `AppDatabase` 传来传去。

## 常见坑

**1. 忘了 `@HiltAndroidApp`**

运行时直接崩：`Hilt Activity must be attached to an @HiltAndroidApp Application`。检查 Application 类有没有注解、Manifest 有没有 `android:name`。

**2. 忘了 `@AndroidEntryPoint`**

`@Inject lateinit var` 一直是未初始化状态，一用就 `UninitializedPropertyAccessException`。

**3. `@Inject` 字段写成 `private`**

编译报错。Hilt 需要在类外部给字段赋值，`private` 访问不到。

**4. Module 漏了 `@InstallIn`**

报 `@Module is missing @InstallIn`，或者报找不到绑定。

**5. 接口忘了 `@Binds`**

报 `MissingBinding: NoteRepository cannot be provided without an @Provides-annotated method`。两种情况：接口没绑实现，或者实现类没写 `@Inject constructor`。

**6. 循环依赖**

`A` 依赖 `B`，`B` 又依赖 `A`，Hilt 会直接报循环依赖错误。解法通常是抽第三个类，或者把其中一个改成方法参数（用完就丢，不持有）。

**7. 在 Module 里用了 `@ActivityContext` 还标 `@Singleton`**

编译期就会拦下来（作用域不匹配），但如果绕过去了，运行时会泄漏 Activity。

**8. 多模块项目里 Module 没生效**

feature 模块里的 `@Module` 只有被 `:app` 依赖（`implementation`）时才会被扫描到。漏了依赖，报 `MissingBinding`，代码看着完全没问题。

**9. KSP 版本和 Kotlin 版本对不上**

`2.0.21-1.0.28` 这种格式，前半段是 Kotlin 版本，必须和项目的 Kotlin 版本一致，否则编译插件直接失败。

## 什么时候值得上 Hilt

说点实话：

- **小项目**（五六个页面、依赖两三层），手动传参完全够用，Hilt 会增加理解成本，`MissingBinding` 报错对新手也不友好。
- **中大型项目**（页面 20+、依赖链三层以上、有 Repository/网络/数据库），Hilt 的收益很明显：不用写 Factory、不用手写单例、不用到处传 Context。
- **测试收益最大**。用 `@TestInstallIn` 可以在测试里把真实实现替换成假的，不用改生产代码：

```kotlin
@Module
@TestInstallIn(components = [SingletonComponent::class], replaces = [RepositoryModule::class])
abstract class FakeRepositoryModule {
    @Binds @Singleton
    abstract fun bindNoteRepository(impl: FakeNoteRepository): NoteRepository
}
```

判断标准：**如果你已经在写 `ViewModelProvider.Factory` 了，就该考虑 Hilt 了。**

## 小结

- `@HiltAndroidApp` 一次，`@AndroidEntryPoint` 每个入口类一次。
- 自己的类用 `@Inject constructor`，第三方类用 `@Module` + `@Provides`。
- 接口指向实现用 `@Binds`，所在类必须是 `abstract class`。
- 要单例就加 `@Singleton`，不加就是每次新建。
- 同类型多个实例用 `@Qualifier` 打标签。
- Context 一律用 `@ApplicationContext`。

相关：[ViewModel](./viewModel.md)、[Repository](./repository.md)、[Retrofit](./retrofit.md)
