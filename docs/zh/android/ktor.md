# Ktor

Ktor 是 JetBrains 用 Kotlin 写的异步 HTTP 框架，分为 **Client** 和 **Server** 两部分。Android 上只会用到 **Client**，它和 [Retrofit](./retrofit.md) 定位相同：负责「发请求、收响应、把 JSON 转成对象」。

最大的区别是 **Ktor 的请求直接写在代码里，而不是声明成注解接口**：

|          | Ktor Client                          | Retrofit                    |
| -------- | ------------------------------------ | --------------------------- |
| 请求定义 | Kotlin DSL 直接调用                  | 接口 + 注解                 |
| 返回结果 | 手动 `.body<T>()`                    | 接口方法的返回值            |
| 序列化   | `ContentNegotiation` 插件            | `Converter`                 |
| 底层     | 可插拔引擎（OkHttp / CIO / Android） | 固定 OkHttp                 |
| 适合场景 | KMP、全栈 Kotlin、喜欢 DSL           | 传统 Android 项目、接口驱动 |

两者都是 `suspend` 风格，可以同时存在，但一个项目里最好只选一套网络栈。网络层怎么分层、错误怎么建模，思路和 [Network](./network.md) 那篇完全通用。

## 依赖

Ktor 的 **core 不包含任何网络引擎**，必须额外选一个引擎依赖。Android 上推荐 OkHttp 引擎：连接池、HTTP/2、TLS 都交给 OkHttp。

```kotlin
// build.gradle.kts
plugins {
    kotlin("plugin.serialization") version "$kotlin_version"
}

dependencies {
    implementation("io.ktor:ktor-client-core:$ktor_version")
    implementation("io.ktor:ktor-client-okhttp:$ktor_version") // 引擎

    implementation("io.ktor:ktor-client-content-negotiation:$ktor_version") // JSON 转换
    implementation("io.ktor:ktor-serialization-kotlinx-json:$ktor_version")
    implementation("io.ktor:ktor-client-logging:$ktor_version") // 可选：日志
}
```

可选引擎：

| 引擎依赖              | 适用场景                                               |
| --------------------- | ------------------------------------------------------ |
| `ktor-client-okhttp`  | Android 首选，复用 OkHttp 的连接池、HTTP/2             |
| `ktor-client-android` | 最轻，底层是 `HttpURLConnection`，功能少               |
| `ktor-client-cio`     | 纯 Kotlin 协程实现，KMP 常用，Android 上也能跑但功能少 |

联网权限和 Retrofit 一样，别忘了在 `AndroidManifest.xml` 里声明：

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

## 创建客户端

`HttpClient` 是线程安全的，内部持有引擎、连接池和线程池，**应该全局只有一个**——和不要每次请求都 new 一个 `OkHttpClient` 是同一个道理。

```kotlin
val json = Json {
    ignoreUnknownKeys = true // 服务端加字段不会崩
    coerceInputValues = true
}

val client = HttpClient(OkHttp) {
    expectSuccess = true // 非 2xx 直接抛异常

    install(ContentNegotiation) {
        json(json)
    }

    install(HttpTimeout) {
        connectTimeoutMillis = 15_000
        requestTimeoutMillis = 30_000
        socketTimeoutMillis = 30_000
    }

    install(Logging) {
        logger = object : Logger {
            override fun log(message: String) {
                android.util.Log.d("Ktor", message)
            }
        }
        level = if (BuildConfig.DEBUG) LogLevel.BODY else LogLevel.NONE
    }

    defaultRequest {
        url("https://api.example.com/") // 注意结尾的 /
        contentType(ContentType.Application.Json)
    }
}
```

几处关键配置：

| 配置                          | 作用                                                 | 漏了会怎样                                      |
| ----------------------------- | ---------------------------------------------------- | ----------------------------------------------- |
| `HttpClient(OkHttp)`          | 指定引擎，这里用 OkHttp                              | 只用 core 会报找不到引擎                        |
| `expectSuccess = true`        | 4xx/5xx 抛异常（默认是 `false`，需要自己判断状态码） | 错误响应被当成正常响应往下解析                  |
| `ContentNegotiation` + `json` | 对象 $\leftrightarrow$ JSON                          | `body<T>()` 抛 `NoTransformationFoundException` |
| `HttpTimeout`                 | 连接、请求、socket 三层超时                          | 用引擎默认值，弱网下容易一直挂着                |
| `defaultRequest`              | 统一 baseUrl、公共 Header、Content-Type              | 每个请求都要重复写                              |

> `defaultRequest` 里的 baseUrl 以 `/` 结尾，请求路径用相对写法 `"notes"`；带上前导斜杠 `"/notes"` 会被当成从域名根路径开始，容易拼错。

### 复用已有的 OkHttpClient

如果项目里已经有一个配好拦截器的 `OkHttpClient`，可以让 Ktor 直接复用它：

```kotlin
val client = HttpClient(OkHttp) {
    engine {
        preconfigured = existingOkHttpClient
    }
}
```

## 发送请求

所有请求方法（`get`、`post`、`put`、`patch`、`delete`、`head`、`options`）都是挂起函数，返回 `HttpResponse`。

### GET 与查询参数

```kotlin
@Serializable
data class NoteDto(
    val id: Long,
    val title: String,
    @SerialName("create_time") val createTime: String? = null,
)

suspend fun getNotes(page: Int, keyword: String? = null): List<NoteDto> =
    client.get("notes") {
        parameter("page", page)
        keyword?.let { parameter("keyword", it) } // null 手动跳过
    }.body()
```

同一个 key 多次调用 `parameter` 会追加成重复参数：`?tag=a&tag=b`。URL 编码 Ktor 会自动处理。

### Header 与鉴权

```kotlin
client.get("me") {
    header(HttpHeaders.Authorization, "Bearer $token")
}

// 等价的内置扩展
client.get("me") {
    bearerAuth(token)
}
```

固定的公共头（设备信息、渠道）放 `defaultRequest`，动态 Token 用 `bearerAuth` 或 [Auth 插件](#鉴权与-token-刷新)。

### POST / PUT / DELETE

```kotlin
@Serializable
data class CreateNoteRequest(val title: String, val body: String)

suspend fun createNote(request: CreateNoteRequest): NoteDto =
    client.post("notes") {
        setBody(request) // 交给 ContentNegotiation 序列化
    }.body()

client.put("notes/1") { setBody(request) }
client.delete("notes/1")
```

请求的 `Content-Type` 由 `defaultRequest` 里的 `contentType(...)` 统一设置；没有配的话就在每个请求里单独写。

### 表单

```kotlin
client.post("login") {
    setBody(FormDataContent(Parameters.build {
        append("username", "tom")
        append("password", "123")
    }))
}
```

`FormDataContent` 会自动把 `Content-Type` 设为 `application/x-www-form-urlencoded`。

## 处理响应

```kotlin
val response: HttpResponse = client.get("notes")

// 解析成对象（需要 ContentNegotiation）
val notes: List<NoteDto> = response.body()

// 状态码、响应头
val code = response.status.value
val contentType = response.headers[HttpHeaders.ContentType]

// 原始字符串
val text = response.bodyAsText()

// 原始字节（下载文件）
val bytes = response.body<ByteArray>()
```

| 需求             | 写法                               |
| ---------------- | ---------------------------------- |
| 解析 JSON 到对象 | `.body<T>()`                       |
| 只读文本         | `.bodyAsText()`                    |
| 下载字节         | `.body<ByteArray>()`               |
| 不关心响应体     | 调用 `post(...)` 即可，不 `body()` |

`expectSuccess = true` 时，非 2xx 会抛 `ResponseException`，所以 `body<T>()` 只在成功分支里执行。如果想自己判断：

```kotlin
val response = client.get("notes")
if (response.status.isSuccess()) {
    val notes = response.body<List<NoteDto>>()
} else {
    val message = response.bodyAsText()
}
```

## 错误处理

Ktor 的异常分三类，和 Retrofit 的建模思路一致：

| 异常                                                                                 | 触发场景                    |
| ------------------------------------------------------------------------------------ | --------------------------- |
| `ClientRequestException`                                                             | 4xx                         |
| `ServerResponseException`                                                            | 5xx                         |
| `RedirectResponseException`                                                          | 3xx（关闭自动跟随重定向时） |
| `HttpRequestTimeoutException` / `ConnectTimeoutException` / `SocketTimeoutException` | 各类超时                    |
| `IOException`                                                                        | 断网、DNS 失败、连接被拒    |
| `ContentConvertException` / `SerializationException`                                 | JSON 字段对不上、类型不匹配 |

所有超时异常都是 `IOException` 的子类，统一 catch 就能兜住；需要区分时再单独 catch。

```kotlin
sealed interface ApiResult<out T> {
    data class Success<T>(val data: T) : ApiResult<T>
    data class HttpError(val code: Int, val message: String) : ApiResult<Nothing>
    data class NetworkError(val cause: Throwable) : ApiResult<Nothing>
    data class UnknownError(val cause: Throwable) : ApiResult<Nothing>
}

suspend fun <T> safeRequest(block: suspend () -> T): ApiResult<T> = try {
    ApiResult.Success(block())
} catch (e: ResponseException) {
    // 4xx / 5xx 都能在这里拿到状态码和错误体
    ApiResult.HttpError(e.response.status.value, e.response.bodyAsText())
} catch (e: IOException) {
    // 断网、超时
    ApiResult.NetworkError(e)
} catch (e: Exception) {
    // 解析失败等
    ApiResult.UnknownError(e)
}
```

`ResponseException` 是上面三个 HTTP 异常的公共父类，`e.response` 就是那次响应，可以用它读错误体。

## 鉴权与 Token 刷新

每个请求手动塞 token 太麻烦，Token 需要自动刷新时用 Ktor 的 `Auth` 插件：

```kotlin
install(Auth) {
    bearer {
        loadTokens {
            BearerTokens(tokenStore.accessToken, tokenStore.refreshToken)
        }
        refreshTokens {
            // 失败时返回 null，Ktor 就会把 401 抛出去
            val newToken = refreshApi.refresh(tokenStore.refreshToken)
            BearerTokens(newToken.access, newToken.refresh)
        }
        sendWithoutRequest { request ->
            request.url.host == "api.example.com"
        }
    }
}
```

请求命中 401 时，插件会自动调用 `refreshTokens` 刷新并重放请求。两个坑：

- **刷新接口本身要用不带 `Auth` 插件的 client**，否则刷新失败又触发刷新，死循环。
- 并发多个请求同时 401 时，Ktor 会把刷新合并成一次；但你自己的 `refreshApi` 仍要保证线程安全。

## 超时与取消

全局超时在 `HttpTimeout` 里配，单个请求可以覆盖：

```kotlin
client.get("slow-report") {
    timeout {
        requestTimeoutMillis = 60_000
    }
}
```

取消不需要 `suspendCancellableCoroutine`：Ktor 的请求本身就是挂起函数，**协程一取消，请求就跟着取消**（和 OkHttp 原始回调需要手动 `cancel()` 不同）。

```kotlin
viewModelScope.launch {
    val notes = client.get("notes").body<List<NoteDto>>()
}
```

## 上传与下载

### 多文件上传

```kotlin
client.submitFormWithBinaryData(
    url = "upload",
    formData = formData {
        append("description", "头像")
        append(
            "file",
            file.readBytes(), // 注意：读文件放 Dispatchers.IO
            Headers.build {
                append(HttpHeaders.ContentType, "image/png")
                append(HttpHeaders.ContentDisposition, "filename=\"avatar.png\"")
            },
        )
    },
)
```

### 下载

小文件直接拿字节：

```kotlin
val bytes: ByteArray = client.get("files/1").body()
```

大文件不要整个读进内存，用 `prepareGet` 流式处理：

```kotlin
client.prepareGet("files/1").execute { response ->
    val channel = response.bodyAsChannel()
    // 边读边写文件
}
```

## 用 Hilt 提供

和 Retrofit 那套一样，交给容器管理，保证全局单例：

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    @Provides
    @Singleton
    fun provideJson(): Json = Json {
        ignoreUnknownKeys = true
        coerceInputValues = true
    }

    @Provides
    @Singleton
    fun provideHttpClient(json: Json): HttpClient = HttpClient(OkHttp) {
        expectSuccess = true
        install(ContentNegotiation) { json(json) }
        install(HttpTimeout) {
            connectTimeoutMillis = 15_000
            requestTimeoutMillis = 30_000
        }
        defaultRequest { url(BuildConfig.BASE_URL) }
    }

    @Provides
    @Singleton
    fun provideNoteApi(client: HttpClient): NoteApi = NoteApi(client)
}
```

```kotlin
class NoteApi(private val client: HttpClient) {
    suspend fun getNotes(): List<NoteDto> = client.get("notes").body()
}
```

## 常见坑

1. **每次请求都新建 `HttpClient`**：引擎、连接池、线程池全部重建，等于每次都重新握手。必须单例。
2. **没装 `ContentNegotiation` 就 `body<T>()`**：抛 `NoTransformationFoundException`，看起来像「解析失败」，其实是插件没装。
3. **`expectSuccess` 默认是 `false`**：4xx/5xx 不会抛异常，`body<T>()` 可能拿着错误页去解析。要么打开，要么每次手动判断 `status.isSuccess()`。
4. **`Json` 没开 `ignoreUnknownKeys`**：服务端加一个字段，客户端直接 `SerializationException`。
5. **只加了 core 没加引擎**：`HttpClient(OkHttp)` 找不到 OkHttp 引擎，编译/运行时报错。
6. **baseUrl 结尾少 `/`，或请求路径带前导 `/`**：路径拼接错位，404 且很难发现。
7. **日志 `LogLevel.BODY` 上线**：Token、手机号全进 Logcat，只在 `BuildConfig.DEBUG` 时开。

## 小结

- Ktor Client 用 DSL 发请求，`suspend` 天然支持协程取消，不是回调。
- core 不含引擎，Android 推荐 `ktor-client-okhttp`；`HttpClient` 全局单例。
- JSON 靠 `ContentNegotiation` + `kotlinx.serialization`，记得 `ignoreUnknownKeys = true`。
- `expectSuccess = true` + 按 `ResponseException` / `IOException` 分类，错误处理最清晰。
- 公共 baseUrl、Header 放 `defaultRequest`，Token 刷新用 `Auth` 插件（刷新 client 不要带 Auth）。
- 大文件用 `prepareGet` 流式读写，别一次性读进内存。

相关：[Retrofit](./retrofit.md)、[OkHttp](./okHttp.md)、[Network](./network.md)、[Hilt](./hilt.md)
