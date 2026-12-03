# Retrofit

Retrofit不发网路请求，发请求的是OkHttp。Retrofit做的是把一个Kotlin接口方法翻译成一次OkHttp请求，再把响应翻译会Kotlin对象

## 接口方法与路径

```kotlin
interface NoteApi {
    @GET("notes")                          // 相对路径,拼在 baseUrl 后面
    suspend fun getNotes(): List<NoteDto>

    @HTTP(method = "DELETE", path = "notes/{id}", hasBody = true)   // 自定义方法(如带 Body 的 DELETE)
    suspend fun deleteWithBody(@Path("id") id: Long, @Body reason: ReasonDto)
}
```

内置:`@GET`、`@POST`、`@PUT`、`@PATCH`、`@DELETE`、`@HEAD`、`@OPTIONS`,以及通用的 `@HTTP`。

**URL相关参数**

| 注解         | 作用                          | 示例                         |
| ------------ | ----------------------------- | ---------------------------- |
| `@Path`      | 替换路径中的 `{占位符}`       | `notes/{id}`                 |
| `@Query`     | 追加查询参数                  | `?page=1`                    |
| `@QueryMap`  | 批量查询参数                  | `Map<String, String>`        |
| `@QueryName` | 只有名字没有值的参数          | `?flag`                      |
| `@Url`       | 直接指定完整 URL,忽略 baseUrl | 分页的 `next` 链接、下载地址 |

```kotlin
@GET("notes")
suspend fun search(
    @Query("keyword") keyword: String?,                // 传 null 则该参数被省略
    @Query("tag") tags: List<String>,                  // 重复参数:?tag=a&tag=b
    @QueryMap filters: Map<String, String> = emptyMap()
): List<NoteDto>

@GET("notes/{id}/comments")
suspend fun comments(@Path("id") id: Long): List<CommentDto>

@GET
suspend fun fetchByUrl(@Url url: String): List<NoteDto>
```

细节:

- `@Query` 的值默认会做 URL 编码;已经编码好的字符串用 `@Query(value = "x", encoded = true)`,避免二次编码。
- `@Path` 的值默认也会编码,斜杠 `/` 会被编码成 `%2F`;确实要传带斜杠的路径,用 `@Path(value = "p", encoded = true)`。
- `@Url` 必须是方法的**第一个参数**;它如果是相对地址,会基于 baseUrl 解析。

## Header

```kotlin
@Headers("Accept: application/json", "X-Client: android")      // 固定头
@GET("notes")
suspend fun getNotes(@Header("Authorization") token: String): List<NoteDto>   // 动态头

@GET("notes")
suspend fun withMap(@HeaderMap headers: Map<String, String>): List<NoteDto>
```

全局统一的头(Token、设备信息)请放在 **OkHttp 拦截器**里,不要在每个方法上都传。

## 请求体

```kotlin
// JSON 请求体:由 Converter 序列化
@POST("notes")
suspend fun create(@Body request: CreateNoteRequest): NoteDto

// 表单
@FormUrlEncoded
@POST("login")
suspend fun login(
    @Field("username") username: String,
    @Field("password") password: String
): TokenDto

// 文件上传
@Multipart
@POST("upload")
suspend fun upload(
    @Part file: MultipartBody.Part,
    @Part("description") description: RequestBody,
    @PartMap extras: Map<String, @JvmSuppressWildcards RequestBody> = emptyMap()
): UploadResponse
```

注意:

- `@Body`、`@FormUrlEncoded`、`@Multipart` **三者互斥**,一个方法只能用其中一种。
- `@Body` 传 `RequestBody` 时不会再经过 Converter,直接使用。
- `@Multipart` 中,`@Part("name") String` 会让 Converter 把字符串序列化,**JSON 转换器会给字符串加上引号**,导致服务器收到 `"\"hello\""`。解决办法:用 `RequestBody` 手动构造,或为 Retrofit 额外加 **Scalars 转换器**。

## 返回类型

```kotlin
// ① 直接返回 T:2xx 返回数据,其他情况抛异常
@GET("notes/{id}") suspend fun getNote(@Path("id") id: Long): NoteDto

// ② Response<T>:不对 HTTP 错误抛异常,可以拿状态码和错误体
@GET("notes/{id}") suspend fun getNoteRaw(@Path("id") id: Long): Response<NoteDto>

// ③ Unit:不关心响应内容(如 DELETE、204)
@DELETE("notes/{id}") suspend fun delete(@Path("id") id: Long)

// ④ ResponseBody:拿原始响应体(下载文件)
@Streaming @GET suspend fun download(@Url url: String): ResponseBody

// ⑤ Call<T>:传统写法,不是 suspend,自己 enqueue 或 execute
@GET("notes") fun getNotesCall(): Call<List<NoteDto>>
```

## 创建实例

接口只是声明，真正干活的是 `Retrofit` 实例。一个能用的最小组合由三部分组成：**OkHttpClient**（真正发请求）、**Json/Converter**（对象和 JSON 互转）、**baseUrl**。

```kotlin
val json = Json {
    ignoreUnknownKeys = true      // 服务器加字段不会崩
    coerceInputValues = true
}

val client = OkHttpClient.Builder()
    .connectTimeout(15, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .writeTimeout(30, TimeUnit.SECONDS)
    .build()

val retrofit = Retrofit.Builder()
    .baseUrl("https://api.example.com/")     // 必须以 / 结尾
    .client(client)
    .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
    .build()

// 动态代理生成接口实现
val noteApi: NoteApi = retrofit.create(NoteApi::class.java)
```

四行配置各自的作用：

| 配置                  | 说明                                                | 漏了会怎样                                                                   |
| --------------------- | --------------------------------------------------- | ---------------------------------------------------------------------------- |
| `baseUrl`             | 所有相对路径的前缀，**必须以 `/` 结尾**             | 路径拼错，404；不以 `/` 结尾直接抛 `IllegalArgumentException`                |
| `client`              | 真正发请求的 OkHttpClient，超时、拦截器都挂在它身上 | 不传也能跑，但用的是 Retrofit 内部的默认实例，加不了拦截器，也共享不了连接池 |
| `addConverterFactory` | 决定请求体怎么序列化、响应体怎么反序列化            | 抛 `Unable to create converter for class ...`                                |
| `create()`            | 用动态代理生成接口实现                              | —                                                                            |

`create()` 本身很轻，但接口实例应该缓存（下面单例里用 `by lazy`），没必要每次调用都重建。

### 单例写法

`OkHttpClient` 和 `Retrofit` **必须全局唯一**：每个 `OkHttpClient` 都有自己的连接池和线程池，重复创建等于每次都重新握手。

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

### Hilt 写法

项目用了 Hilt 就别自己写单例，交给容器：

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

`@Singleton` 保证整个 App 只创建一次；`provideRetrofit` 的参数由 Hilt 自动注入，所以 `client` 和 `json` 也是同一份。

### 几个容易忽略的配置

```kotlin
Retrofit.Builder()
    .baseUrl(...)
    .client(client)
    .addConverterFactory(...)
    .addCallAdapterFactory(...)   // 要让接口直接返回 Flow，需要额外的 CallAdapter
    .validateEagerly(BuildConfig.DEBUG)   // 提前校验所有接口注解，错误在启动时暴露而不是运行时
    .build()
```

- **返回 `Flow`** 不是 Retrofit 原生能力，`suspend` 才是。要 `fun observe(): Flow<T>` 得加 `retrofit2-kotlinx-coroutines` 之类的 CallAdapter，或者干脆在 Repository 里用 `flow { emit(api.get()) }` 包一层——后者更简单。
- **`validateEagerly(true)`** 建议只在 Debug 开：它会在创建时把所有接口方法解析一遍，注解写错能立刻发现，代价是稍微多一点启动时间。
- **超时、拦截器都配在 `OkHttpClient` 上**，不是 `Retrofit` 上。这是最容易搞混的地方。

## Converter

负责对象$\leftrightarrow$HTTP请求/响应体

可用转换器

| 转换器                   | 说明                                                                            |
| ------------------------ | ------------------------------------------------------------------------------- |
| **Kotlin Serialization** | 官方推荐给 Kotlin 项目,编译期生成序列化代码,无反射                              |
| **Moshi**                | Square 出品,对 Kotlin 支持好(配合 codegen)                                      |
| **Gson**                 | 老牌,但对 Kotlin 的空安全、默认值**不友好**(会绕过构造函数,非空字段可能是 null) |
| **Jackson**              | 功能强大,Android 上相对少用                                                     |
| **Scalars**              | 处理 `String`、基本类型、`ResponseBody`                                         |
| **Protobuf / Wire**      | Protocol Buffers                                                                |

### 多个转换器

Retrofit会按添加顺序逐个询问，“你能处理这个类型吗”，第一个能用的就用它

```kotlin
Retrofit.Builder()
    .addConverterFactory(ScalarsConverterFactory.create())       // 先:处理 String 等
    .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))   // 后:处理对象
```

Scalars 放前面,是为了让返回/传入 `String` 时不被 JSON 转换器套上引号。

### Kotlin Serialization

#### @Serialization

```kotlin
@Serializable
data class User(...)
```

声明这个类需要JSON序列化和反序列化

#### @SerialName

假设后端返回：

```kotlin
{
  "id": 1,
  "username": "张三",
  "create_time": "2026-12-03"
}
```

后端使用下划线命名`create_time`

但Kotlin通常使用驼峰命名`createTime`，就可以通过`@SerialName`映射

```kotlin
@SerialName("create_time")
val createTime: String? = null
```

**还有一个重要的配置**

Kotlinx Serialization默认不允许JSON中出现数据类没有定义的字段

假设后端返回

```json
{
  "id": 1,
  "username": "张三",
  "age": 20
}
```

但User没有`age`属性，这时候解析会出异常，我们通常会开启：

```kotlin
ignoreUnknownKeys = true
```

```kotlin
val json = Json {
    ignoreUnknownKeys = true      // 服务器加字段不会崩
    coerceInputValues = true      // JSON 里的 null 遇到非空且有默认值的属性时用默认值
    explicitNulls = false         // 序列化时不输出 null 字段
    isLenient = false             // 通常保持严格
}
```

## 多个baseUrl

多个Retrofit实例，共享同一个OkHttpClient

```kotlin
@Provides @Singleton @MainApi
fun provideMainRetrofit(client: OkHttpClient, json: Json): Retrofit =
    Retrofit.Builder().baseUrl("https://api.example.com/").client(client).addConverterFactory(...).build()

@Provides @Singleton @PayApi
fun providePayRetrofit(client: OkHttpClient, json: Json): Retrofit =
    Retrofit.Builder().baseUrl("https://pay.example.com/").client(client).addConverterFactory(...).build()
```

用 `@Qualifier` 区分(参考 Hilt 篇)。Retrofit 实例很轻,**重的是 OkHttpClient**,共享它就不会浪费连接池。
