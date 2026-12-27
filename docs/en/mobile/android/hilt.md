# Hilt

Hilt is Google's **dependency injection framework** (built on Dagger). In one sentence: **you tell it "what I need" and "how to create it", and it assembles the objects and hands them to you**, so you no longer manually `new` layer by layer.

## What problem it solves

First look at common code without Hilt:

```kotlin
class NoteViewModel : ViewModel() {
    private val repo = DefaultNoteRepository(
        api = RetrofitClient.noteApi,
        dao = AppDatabase.get(context).noteDao()
    )
}
```

The problems are obvious:

- **The ViewModel knows too much.** It must know how to create `NoteRepository`, and that Repository needs `NoteApi` and `NoteDao`.
- **Deep dependency chains get out of control.** Repository needs Api, Api needs Retrofit, Retrofit needs OkHttp, OkHttp needs interceptors, interceptors need TokenStore... you manually pass every layer.
- **Tests cannot substitute.** To give the ViewModel a fake Repository, you have to change production code.
- **Singletons rely on discipline.** `OkHttpClient` should be global, but nothing stops you from creating three.

Hilt takes over "how to create objects": mark the constructor with `@Inject` and Hilt knows how to create it; write `@Provides` in a Module and Hilt knows how to create third-party classes. When you need one, an `@Inject` field gets it.

## Four core annotations

| Annotation              | Placed on                     | Role                                              |
| ----------------------- | ----------------------------- | ------------------------------------------------- |
| `@HiltAndroidApp`       | `Application` class           | Generates the root of the dependency container; app entry |
| `@AndroidEntryPoint`    | Activity / Fragment / Service | Marks this class as able to receive injection     |
| `@Inject`               | constructor, field            | "I need this dependency" / "This is how to create me" |
| `@Module` + `@Provides` | ordinary class / object       | "This type is created this way"                   |

Remember the division: **your own classes use `@Inject constructor`, third-party classes (Retrofit, OkHttp, Room) use `@Module` + `@Provides`.**

## Step 1: add dependencies

```kotlin
plugins {
    id("com.google.dagger.hilt.android") version "2.51.1"
    id("com.google.devtools.ksp") version "2.0.21-1.0.28"
}

dependencies {
    implementation("com.google.dagger:hilt-android:2.51.1")
    ksp("com.google.dagger:hilt-compiler:2.51.1")

    // needed for hiltViewModel() in Compose
    implementation("androidx.hilt:hilt-navigation-compose:1.2.0")
}
```

Use **KSP** for new projects, not KAPT — KAPT is much slower, and Hilt has supported KSP since 2.48.

## Step 2: annotate Application

```kotlin
@HiltAndroidApp
class App : Application()
```

Must be registered in `AndroidManifest.xml`:

```xml
<application android:name=".App" ... />
```

Miss this step and at runtime you get `Hilt Activity must be attached to an @HiltAndroidApp Application`. **This is the first pitfall beginners hit.**

## Step 3: mark injectable classes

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

Rules:

- `@Inject` fields **cannot be `private`**; Hilt assigns them from outside. Use `lateinit var` (non-null) or a nullable type.
- Injection in an Activity happens after `super.onCreate()`, so using it before `onCreate` crashes.
- Only classes annotated with `@AndroidEntryPoint` can be injected. The Activity hosting a Fragment must also be annotated, otherwise runtime error.

## Step 4: constructor injection (most common)

For your own classes, put `@Inject` on the constructor:

```kotlin
class NoteRepository @Inject constructor(
    private val api: NoteApi,
    private val dao: NoteDao
)
```

That's it. After that, `@Inject` anywhere can get it, **no Module needed**.

The precondition is that its parameters (`NoteApi`, `NoteDao`) must also be providable by Hilt — either they also have `@Inject constructor`, or they are declared with `@Provides` in a Module. Miss one and compilation fails with `MissingBinding`.

## Step 5: Module + @Provides

Third-party classes whose constructors you cannot change only need Hilt to be told how to create them:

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

Key points:

- `@InstallIn(SingletonComponent::class)` means these dependencies live on the app-wide container and are globally available.
- `@Provides` method **parameters** are filled by Hilt automatically, so you don't worry about passing `client` and `json` to `provideRetrofit`.
- `@Singleton` ensures the method runs only once and the same instance is reused.

## @Binds: interface → implementation

When a class has an interface (e.g. `NoteRepository` is an interface, `DefaultNoteRepository` the implementation), use `@Binds`:

```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {

    @Binds
    @Singleton
    abstract fun bindNoteRepository(impl: DefaultNoteRepository): NoteRepository
}
```

Differences between `@Binds` and `@Provides`:

|            | `@Provides`               | `@Binds`                                        |
| ---------- | ------------------------- | ----------------------------------------------- |
| Class type | `object` or ordinary class | **Must be `abstract class` or `interface`**    |
| Body       | Yes, creates the object    | No, just an abstract declaration                |
| Fits       | third-party classes, construction logic | an interface pointing to its single implementation |

`@Binds` reads like "bind `NoteRepository` to `DefaultNoteRepository`". `DefaultNoteRepository` itself must have `@Inject constructor`, otherwise still `MissingBinding`.

## Scopes: how long objects live

By default, **every injection creates a new object**. To share, add a scope:

| Annotation                | Object lifetime                  | Used for                              |
| ------------------------- | -------------------------------- | ------------------------------------- |
| none                      | new on every injection           | stateless, cheap classes              |
| `@Singleton`              | whole app                        | OkHttp, Retrofit, database, Repository |
| `@ActivityRetainedScoped` | across configuration changes    | things that live with the ViewModel   |
| `@ViewModelScoped`        | a single ViewModel               | shared state inside a ViewModel       |
| `@ActivityScoped`         | a single Activity                | shared only within an Activity        |
| `@FragmentScoped`         | a single Fragment                | within a Fragment                     |

**Note**: the scope annotation must match the component in `@InstallIn`. Putting `@ActivityScoped` in a `SingletonComponent` Module fails compilation.

## @InstallIn components

| Component                   | Lifecycle        | Can inject into                 |
| --------------------------- | ---------------- | ------------------------------- |
| `SingletonComponent`        | Application      | globally; most Modules use this |
| `ActivityRetainedComponent` | across config changes | parent container of ViewModel |
| `ViewModelComponent`        | a single ViewModel | inside `@HiltViewModel`       |
| `ActivityComponent`         | Activity         | Activity and its Fragments      |
| `FragmentComponent`         | Fragment         | Fragment                        |
| `ServiceComponent`          | Service          | Service                         |

`SingletonComponent` covers 90% of cases. Use `ViewModelComponent` only when "this dependency should be shared only within one ViewModel".

## @HiltViewModel

ViewModels have a dedicated annotation:

```kotlin
@HiltViewModel
class NoteViewModel @Inject constructor(
    private val repo: NoteRepository
) : ViewModel() {

    val notes = repo.observeNotes()
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
}
```

Obtaining it:

```kotlin
// Activity / Fragment
private val viewModel: NoteViewModel by viewModels()

// Compose
@Composable
fun NoteScreen(viewModel: NoteViewModel = hiltViewModel()) { ... }

// Compose + navigation args (from SavedStateHandle)
@Composable
fun NoteDetailScreen(viewModel: NoteDetailViewModel = hiltViewModel()) { ... }
```

`@HiltViewModel` automatically injects `SavedStateHandle` into the constructor, so navigation arguments need no hand-written Factory:

```kotlin
@HiltViewModel
class NoteDetailViewModel @Inject constructor(
    private val repo: NoteRepository,
    savedStateHandle: SavedStateHandle
) : ViewModel() {
    private val noteId: Long = checkNotNull(savedStateHandle["id"])
}
```

## @Qualifier: multiple instances of the same type

When two dependencies share a type (two `Retrofit`s, two `String`s, two `CoroutineDispatcher`s), Hilt cannot tell which to give; tag them:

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

When using them:

```kotlin
class PayRepository @Inject constructor(
    @PayRetrofit private val retrofit: Retrofit
)
```

Common uses: multiple base URLs, `Dispatchers.IO` vs `Dispatchers.Default` (both `CoroutineDispatcher`), `baseUrl` and `apiKey` (both `String`).

## Context injection: Application Context

When Context is needed, do not inject the Activity's:

```kotlin
class TokenStore @Inject constructor(
    @ApplicationContext private val context: Context
)
```

- `@ApplicationContext`: the Application Context, lives until the process ends; safe.
- `@ActivityContext`: the current Activity's Context; injecting it into long-lived objects leaks memory.

For things like `context.getString(...)` or `context.getSharedPreferences(...)`, always use `@ApplicationContext`.

## Putting it all together: one complete chain

```kotlin
// 1. Database (third-party; use Module)
@Module @InstallIn(SingletonComponent::class)
object DatabaseModule {
    @Provides @Singleton
    fun provideDatabase(@ApplicationContext context: Context): AppDatabase =
        Room.databaseBuilder(context, AppDatabase::class.java, "app.db").build()

    @Provides
    fun provideNoteDao(db: AppDatabase): NoteDao = db.noteDao()
}

// 2. Your class implementing the interface (use @Inject constructor)
class DefaultNoteRepository @Inject constructor(
    private val api: NoteApi,
    private val dao: NoteDao
) : NoteRepository { /* ... */ }

// 3. Interface → implementation (use @Binds)
@Module @InstallIn(SingletonComponent::class)
abstract class RepositoryModule {
    @Binds @Singleton
    abstract fun bindNoteRepository(impl: DefaultNoteRepository): NoteRepository
}

// 4. ViewModel uses it directly
@HiltViewModel
class NoteViewModel @Inject constructor(
    private val repo: NoteRepository
) : ViewModel()
```

Along the whole chain, **nowhere is an object manually `new`ed**, and `AppDatabase` is never passed around.

## Common pitfalls

**1. Forgetting `@HiltAndroidApp`**

Crashes at runtime: `Hilt Activity must be attached to an @HiltAndroidApp Application`. Check the Application class annotation and `android:name` in the manifest.

**2. Forgetting `@AndroidEntryPoint`**

`@Inject lateinit var` stays uninitialized; using it throws `UninitializedPropertyAccessException`.

**3. Declaring `@Inject` fields as `private`**

Compile error. Hilt assigns fields from outside the class and cannot access `private`.

**4. Module missing `@InstallIn`**

Reports `@Module is missing @InstallIn` or binding not found.

**5. Interface missing `@Binds`**

Reports `MissingBinding: NoteRepository cannot be provided without an @Provides-annotated method`. Two causes: the interface is not bound to an implementation, or the implementation lacks `@Inject constructor`.

**6. Circular dependencies**

`A` depends on `B`, which depends on `A`; Hilt reports a circular dependency error. Usually solved by extracting a third class, or turning one into a method parameter (used and discarded, not held).

**7. Using `@ActivityContext` in a Module also marked `@Singleton`**

Caught at compile time (scope mismatch), but if bypassed it leaks the Activity at runtime.

**8. Module in a multi-module project not taking effect**

A `@Module` in a feature module is only scanned if `:app` depends on it (`implementation`). Missing the dependency reports `MissingBinding` even though the code looks fine.

**9. KSP version not matching Kotlin version**

Formats like `2.0.21-1.0.28`: the first part is the Kotlin version and must match the project's Kotlin version, otherwise the compiler plugin fails outright.

## When is Hilt worth it

Honestly:

- **Small projects** (five or six screens, two or three dependency layers): manual passing is plenty; Hilt adds a learning curve and `MissingBinding` errors are unfriendly to beginners.
- **Medium/large projects** (20+ screens, 3+ dependency layers, Repository/network/database): Hilt pays off clearly — no Factories, no manual singletons, no passing Context everywhere.
- **Biggest payoff in testing**. `@TestInstallIn` replaces real implementations with fakes in tests without touching production code:

```kotlin
@Module
@TestInstallIn(components = [SingletonComponent::class], replaces = [RepositoryModule::class])
abstract class FakeRepositoryModule {
    @Binds @Singleton
    abstract fun bindNoteRepository(impl: FakeNoteRepository): NoteRepository
}
```

Rule of thumb: **if you are already writing a `ViewModelProvider.Factory`, it's time to consider Hilt.**

## Summary

- `@HiltAndroidApp` once; `@AndroidEntryPoint` on every entry-point class.
- Own classes use `@Inject constructor`; third-party classes use `@Module` + `@Provides`.
- Interfaces to implementations use `@Binds` in an `abstract class`.
- Want a singleton? Add `@Singleton`; otherwise a new one every time.
- Multiple instances of one type → tag with `@Qualifier`.
- Context → always `@ApplicationContext`.

Related: [ViewModel](./viewModel.md), [Repository](./repository.md), [Retrofit](./retrofit.md)
