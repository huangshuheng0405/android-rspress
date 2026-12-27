# Retrofit

Retrofit does not send network requests; OkHttp does. Retrofit translates a Kotlin interface method into an OkHttp request, then translates the response back into Kotlin objects.

## Interface methods and paths

```kotlin
interface NoteApi {
    @GET("notes")                          // relative path, appended to baseUrl
    suspend fun getNotes(): List<NoteDto>

    @HTTP(method = "DELETE", path = "notes/{id}", hasBody = true)   // custom method (e.g. DELETE with body)
    suspend fun deleteWithBody(@Path("id") id: Long, @Body reason: ReasonDto)
}
```

Built-in: `@GET`, `@POST`, `@PUT`, `@PATCH`, `@DELETE`, `@HEAD`, `@OPTIONS`, plus generic `@HTTP`.

**URL-related parameters**

| Annotation   | Purpose                                  | Example                      |
| ------------ | ---------------------------------------- | ---------------------------- |
| `@Path`      | Replace `{placeholder}` in the path      | `notes/{id}`                 |
| `@Query`     | Append query parameter                   | `?page=1`                    |
| `@QueryMap`  | Batch query parameters                   | `Map<String, String>`        |
| `@QueryName` | Parameter with name but no value         | `?flag`                      |
| `@Url`       | Full URL directly, ignoring baseUrl      | pagination `next` link, download URL |

```kotlin
@GET("notes")
suspend fun search(
    @Query("keyword") keyword: String?,                // null omits the parameter
    @Query("tag") tags: List<String>,                  // repeated params: ?tag=a&tag=b
    @QueryMap filters: Map<String, String> = emptyMap()
): List<NoteDto>

@GET("notes/{id}/comments")
suspend fun comments(@Path("id") id: Long): List<CommentDto>

@GET
suspend fun fetchByUrl(@Url url: String): List<NoteDto>
```

Details:

- `@Query` values are URL-encoded by default; for already-encoded strings use `@Query(value = "x", encoded = true)` to avoid double encoding.
- `@Path` values are encoded by default too; `/` becomes `%2F`. For paths that really contain slashes, use `@Path(value = "p", encoded = true)`.
- `@Url` must be the **first parameter** of the method; if it is relative, it resolves against baseUrl.

## Header

```kotlin
@Headers("Accept: application/json", "X-Client: android")      // fixed headers
@GET("notes")
suspend fun getNotes(@Header("Authorization") token: String): List<NoteDto>   // dynamic header

@GET("notes")
suspend fun withMap(@HeaderMap headers: Map<String, String>): List<NoteDto>
```

Global headers (token, device info) belong in an **OkHttp interceptor**, not on every method.

## Request body

```kotlin
// JSON body: serialized by the Converter
@POST("notes")
suspend fun create(@Body request: CreateNoteRequest): NoteDto

// form
@FormUrlEncoded
@POST("login")
suspend fun login(
    @Field("username") username: String,
    @Field("password") password: String
): TokenDto

// file upload
@Multipart
@POST("upload")
suspend fun upload(
    @Part file: MultipartBody.Part,
    @Part("description") description: RequestBody,
    @PartMap extras: Map<String, @JvmSuppressWildcards RequestBody> = emptyMap()
): UploadResponse
```

Notes:

- `@Body`, `@FormUrlEncoded` and `@Multipart` are **mutually exclusive**; a method can use only one.
- When `@Body` is passed a `RequestBody`, it bypasses the Converter and is used directly.
- In `@Multipart`, `@Part("name") String` makes the Converter serialize the string, and **JSON converters add quotes around strings**, so the server receives `"\"hello\""`. Fix: build a `RequestBody` manually, or add a **Scalars converter** to Retrofit.

## Return types

```kotlin
// ① T directly: returns data on 2xx, throws otherwise
@GET("notes/{id}") suspend fun getNote(@Path("id") id: Long): NoteDto

// ② Response<T>: does not throw on HTTP errors; gives status code and error body
@GET("notes/{id}") suspend fun getNoteRaw(@Path("id") id: Long): Response<NoteDto>

// ③ Unit: does not care about the response body (e.g. DELETE, 204)
@DELETE("notes/{id}") suspend fun delete(@Path("id") id: Long)

// ④ ResponseBody: raw response body (file download)
@Streaming @GET suspend fun download(@Url url: String): ResponseBody

// ⑤ Call<T>: traditional style, not suspend; enqueue or execute yourself
@GET("notes") fun getNotesCall(): Call<List<NoteDto>>
```

## Creating the instance

The interface is only a declaration; the `Retrofit` instance does the work. A minimal working setup has three parts: **OkHttpClient** (actually sends requests), **Json/Converter** (object ↔ JSON), and **baseUrl**.

```kotlin
val json = Json {
    ignoreUnknownKeys = true      // adding server fields won't crash
    coerceInputValues = true
}

val client = OkHttpClient.Builder()
    .connectTimeout(15, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .writeTimeout(30, TimeUnit.SECONDS)
    .build()

val retrofit = Retrofit.Builder()
    .baseUrl("https://api.example.com/")     // must end with /
    .client(client)
    .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
    .build()

// dynamic proxy generates the interface implementation
val noteApi: NoteApi = retrofit.create(NoteApi::class.java)
```

What each configuration does:

| Configuration         | Description                                         | If omitted                                                               |
| --------------------- | --------------------------------------------------- | ------------------------------------------------------------------------ |
| `baseUrl`             | Prefix for all relative paths, **must end with `/`** | Wrong paths → 404; no trailing `/` throws `IllegalArgumentException`     |
| `client`              | The OkHttpClient that actually sends requests; timeouts and interceptors live here | Still works with a default internal client, but you cannot add interceptors or share the connection pool |
| `addConverterFactory` | Decides request body serialization and response deserialization | Throws `Unable to create converter for class ...`             |
| `create()`            | Generates the interface implementation with a dynamic proxy | —                                                                  |

`create()` is cheap, but interface instances should be cached (using `by lazy` in the singleton below); no need to rebuild on every call.

### Singleton pattern

`OkHttpClient` and `Retrofit` **must be globally unique**: every `OkHttpClient` has its own connection pool and thread pool; recreating means a new handshake every time.

```kotlin
object ApiClient {
    private val json = Json {
        ignoreUnknownKeys = true
        coerceInputValues = true
    }

    private val client = OkHttpClient.Builder()
        .connectTimeout(15, TimeUnit.SECONDS)
        .readTimeout(30, TimeUnit.SECONDS)
        .apply {
            if (BuildConfig.DEBUG) {
                addInterceptor(HttpLoggingInterceptor().apply {
                    level = HttpLoggingInterceptor.Level.BODY
                })
            }
        }
        .build()

    private val retrofit = Retrofit.Builder()
        .baseUrl(BuildConfig.BASE_URL)
        .client(client)
        .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
        .build()

    val noteApi: NoteApi by lazy { retrofit.create(NoteApi::class.java) }
}
```

### Hilt pattern

If the project uses Hilt, don't write your own singleton; let the container manage it:

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    @Provides @Singleton
    fun provideJson(): Json = Json {
        ignoreUnknownKeys = true
        coerceInputValues = true
    }

    @Provides @Singleton
    fun provideOkHttp(): OkHttpClient = OkHttpClient.Builder()
        .connectTimeout(15, TimeUnit.SECONDS)
        .readTimeout(30, TimeUnit.SECONDS)
        .build()

    @Provides @Singleton
    fun provideRetrofit(client: OkHttpClient, json: Json): Retrofit =
        Retrofit.Builder()
            .baseUrl(BuildConfig.BASE_URL)
            .client(client)
            .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
            .build()

    @Provides @Singleton
    fun provideNoteApi(retrofit: Retrofit): NoteApi = retrofit.create(NoteApi::class.java)
}
```

`@Singleton` ensures a single instance for the whole app; `provideRetrofit`'s parameters are injected by Hilt, so `client` and `json` are the same instances.

### Easily overlooked options

```kotlin
Retrofit.Builder()
    .baseUrl(...)
    .client(client)
    .addConverterFactory(...)
    .addCallAdapterFactory(...)   // returning Flow from an interface needs an extra CallAdapter
    .validateEagerly(BuildConfig.DEBUG)   // validate all interface annotations up front; errors surface at startup instead of runtime
    .build()
```

- **Returning `Flow`** is not native to Retrofit; `suspend` is. To get `fun observe(): Flow<T>`, add a CallAdapter such as `retrofit2-kotlinx-coroutines`, or simply wrap with `flow { emit(api.get()) }` in Repository — the latter is simpler.
- **`validateEagerly(true)`** is best enabled only in Debug: it parses all interface methods at creation time so wrong annotations are found immediately, at the cost of slightly longer startup.
- **Timeouts and interceptors belong on `OkHttpClient`**, not `Retrofit`. This is the easiest place to get confused.

## Converter

Responsible for object ↔ HTTP request/response body.

Available converters:

| Converter                | Description                                                                     |
| ------------------------ | ------------------------------------------------------------------------------- |
| **Kotlin Serialization** | Officially recommended for Kotlin; generates serialization code at compile time, no reflection |
| **Moshi**                | By Square; good Kotlin support (with codegen)                                   |
| **Gson**                 | Veteran, but **unfriendly to Kotlin null safety and defaults** (bypasses constructors; non-null fields can be null) |
| **Jackson**              | Powerful; relatively uncommon on Android                                        |
| **Scalars**              | Handles `String`, primitives, `ResponseBody`                                    |
| **Protobuf / Wire**      | Protocol Buffers                                                                |

### Multiple converters

Retrofit asks each converter in order "can you handle this type?", and uses the first that can:

```kotlin
Retrofit.Builder()
    .addConverterFactory(ScalarsConverterFactory.create())       // first: handles String etc.
    .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))   // later: handles objects
```

Scalars goes first so that `String` parameters/returns are not wrapped in quotes by the JSON converter.

### Kotlin Serialization

#### @Serializable

```kotlin
@Serializable
data class User(...)
```

Declares that this class needs JSON serialization and deserialization.

#### @SerialName

Suppose the backend returns:

```kotlin
{
  "id": 1,
  "username": "John",
  "create_time": "2026-12-03"
}
```

The backend uses snake_case `create_time`, while Kotlin conventionally uses camelCase `createTime`; map it with `@SerialName`:

```kotlin
@SerialName("create_time")
val createTime: String? = null
```

**Another important configuration**

Kotlinx Serialization by default does not allow unknown fields in JSON that are not defined in the data class.

Suppose the backend returns

```json
{
  "id": 1,
  "username": "John",
  "age": 20
}
```

but `User` has no `age` property; parsing throws an exception. So we usually enable:

```kotlin
ignoreUnknownKeys = true
```

```kotlin
val json = Json {
    ignoreUnknownKeys = true      // adding server fields won't crash
    coerceInputValues = true      // null in JSON uses the default value for non-null properties with defaults
    explicitNulls = false         // omit null fields when serializing
    isLenient = false             // usually keep strict
}
```

## Multiple base URLs

Multiple Retrofit instances sharing one OkHttpClient:

```kotlin
@Provides @Singleton @MainApi
fun provideMainRetrofit(client: OkHttpClient, json: Json): Retrofit =
    Retrofit.Builder().baseUrl("https://api.example.com/").client(client).addConverterFactory(...).build()

@Provides @Singleton @PayApi
fun providePayRetrofit(client: OkHttpClient, json: Json): Retrofit =
    Retrofit.Builder().baseUrl("https://pay.example.com/").client(client).addConverterFactory(...).build()
```

Distinguish with `@Qualifier` (see the Hilt page). Retrofit instances are light; **OkHttpClient is the heavy part**, and sharing it avoids wasting connection pools.
