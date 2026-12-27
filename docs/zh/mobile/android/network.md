# Network

网络请求“能跑起来”很容易，难的是半年后还能改得动。这一篇讲的是**网络层怎么组织**：依赖怎么配、目录怎么分、错误怎么建模、拦截器按什么顺序挂。

> 这里只讲网络层的设计。OkHttp 的拦截器链、连接池、缓存等细节见 [OkHttp](./okHttp.md)；Retrofit 的注解、Converter、多 BaseUrl 见 [Retrofit](./retrofit.md)。

## 依赖与权限

**权限**：联网必须声明，需要判断网络状态时再加第二个。

```xml title="AndroidManifest.xml"
<uses-permission android:name="android.permission.INTERNET" />
<!-- 需要判断网络状态时再加 -->
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

**依赖**：Retrofit + OkHttp + 日志拦截器 + Kotlin Serialization。

```kotlin
dependencies {
    implementation("com.squareup.retrofit2:retrofit:$retrofit_version")
    implementation("com.squareup.okhttp3:okhttp:$okhttp_version")
    implementation("com.squareup.okhttp3:logging-interceptor:$okhttp_version")

    // JSON：kotlinx.serialization（需启用 kotlin-serialization 插件）
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:$serialization_version")
    // Retrofit 与 Kotlin Serialization 的转换器。
    // 新版 Retrofit 官方已提供 converter-kotlinx-serialization，
    // 旧版用 Jake Wharton 的 retrofit2-kotlinx-serialization-converter，以官方文档为准
    implementation("com.squareup.retrofit2:converter-kotlinx-serialization:$retrofit_version")
}
```

两件事要提前知道：

- **Android 9+ 默认禁止明文 HTTP**，只允许 HTTPS。开发期连本地服务要在 `network_security_config` 里单独放行，正式包一律用 HTTPS。
- **`Json` 要开 `ignoreUnknownKeys = true`**，否则服务端加一个字段客户端就崩，后面「常见坑」还会提到。

## 分层与目录

一个能长期维护的网络层，通常长这样：

```
data/
├── remote/
│   ├── api/            NoteApi、UserApi、AuthApi（按业务拆）
│   ├── dto/            NoteDto、ApiResponse（网络模型）
│   ├── interceptor/    AuthInterceptor、HeaderInterceptor
│   ├── mapper/         Dto → Entity / Domain 的转换
│   └── NetworkModule    Hilt 提供 OkHttp / Retrofit / Api
├── local/              Room、DataStore
└── repository/         NoteRepository
```

每一层的职责要卡死，不然写着写着就互相渗透了：

| 层            | 只做这件事                          | 不要做                         |
| ------------- | ----------------------------------- | ------------------------------ |
| `Api` 接口    | 声明有哪些请求、参数是什么          | 拼公共参数、判断错误、决定重试 |
| `DTO`         | 一对一描述服务端 JSON               | 放业务逻辑、暴露给 UI          |
| `Interceptor` | 统一改请求/响应（加头、日志、鉴权） | 做业务分支、弹提示             |
| `Repository`  | 缓存、合并数据源、模型转换          | 直接 `new OkHttpClient()`      |

## 接口按资源拆

不要写一个 `ApiService` 塞五十个方法——它最后会变成谁都不敢动的巨型文件。按业务边界拆：

```kotlin
interface NoteApi {
    @GET("notes")
    suspend fun list(@Query("page") page: Int): List<NoteDto>
}

interface AuthApi {
    @POST("auth/login")
    suspend fun login(@Body body: LoginRequest): ApiResponse<TokenDto>
}
```

判断标准：**一个接口文件对应一个后端资源/模块**。拆过头也不好，`NoteDetailApi`、`NoteListApi` 这种就没必要。

## 统一响应结构

大部分后端会包一层信封：

```json
{ "code": 0, "message": "ok", "data": { "id": 1, "title": "..." } }
```

对应模型：

```kotlin title="ApiResponse.kt"
@Serializable
data class ApiResponse<T>(
    val code: Int,
    val message: String = "",
    val data: T? = null
)
```

## 数据模型

```kotlin title="User.kt"
data class User(
    val id: Long,
    val username: String
)
```

这个类对于后端JSON中的用户对象

## API接口

```kotlin title="ApiService.kt"
import retrofit2.http.GET

interface ApiService {

    @GET("user/info")
    suspend fun getUserInfo(): ApiResponse<User>

}
```

假设后端地址是：`http://10.0.2.2:8080/user/info`

那么BaseURL就是`http://10.0.2.2:8080/`

:::warning

注意：Android 模拟器访问你电脑本机的 localhost 服务，通常需要使用 `10.0.2.2`，不能直接使用 `localhost`。

:::

## 创建Retrofit实例

```

```

## 封装请求错误

### ApiError

```kotlin
sealed class ApiError {

    // HTTP 错误
    data class Http(
        val httpCode: Int,
        val message: String
    ) : ApiError()

    // 业务错误
    data class Business(
        val businessCode: Int,
        val message: String
    ) : ApiError()

    // 网络错误
    data class Network(
        val message: String
    ) : ApiError()

    // 其他未知错误
    data class Unknown(
        val message: String
    ) : ApiError()
}
```

### ApiResult

```kotlin
sealed class ApiResult<out T> {

    data class Success<T>(
        val data: T?
    ) : ApiResult<T>()

    data class Failure(
        val error: ApiError
    ) : ApiResult<Nothing>()
}
```

### ApiRequest

```kotlin fold title="ApiRequest.kt"
import retrofit2.HttpException
import java.io.IOException

object ApiRequest {

    private const val SUCCESS_CODE = 200

    suspend fun <T> execute(
        block: suspend () -> ApiResponse<T>
    ): ApiResult<T> {

        return try {

            // 1. 执行网络请求
            val response = block()

            // 2. 判断业务 code
            if (response.code == SUCCESS_CODE) {

                ApiResult.Success(response.data)

            } else {

                // 业务错误
                ApiResult.Failure(
                    ApiError.Business(
                        businessCode = response.code,
                        message = response.message
                    )
                )
            }

        } catch (e: HttpException) {

            // 3. HTTP 状态码错误
            ApiResult.Failure(
                ApiError.Http(
                    httpCode = e.code(),
                    message = getHttpErrorMessage(e.code())
                )
            )

        } catch (e: IOException) {

            // 4. 网络错误
            ApiResult.Failure(
                ApiError.Network(
                    message = "网络连接失败或请求超时"
                )
            )

        } catch (e: Exception) {

            // 5. 其他错误
            ApiResult.Failure(
                ApiError.Unknown(
                    message = e.message ?: "未知错误"
                )
            )
        }
    }

    // 根据 HTTP 状态码返回错误信息
    private fun getHttpErrorMessage(code: Int): String {
        return when (code) {
            400 -> "请求参数错误"
            401 -> "未登录或登录状态已过期"
            403 -> "没有访问权限"
            404 -> "请求的接口不存在"
            408 -> "请求超时"
            429 -> "请求过于频繁"
            500 -> "服务器内部错误"
            502 -> "网关错误"
            503 -> "服务器暂时不可用"
            504 -> "网关请求超时"
            else -> "HTTP 请求失败：$code"
        }
    }
}
```

把业务错误和HTTP错误分开处理

## 错误建模

网络层的错误其实有三类，混在一起处理是灾难的开始：

| 类型         | 例子                       | 捕获方式                  |
| ------------ | -------------------------- | ------------------------- |
| 网络/IO 错误 | 断网、DNS 失败、超时       | `IOException`             |
| HTTP 错误    | 401、404、500              | `retrofit2.HttpException` |
| 业务错误     | HTTP 200，但 `code = 1001` | 自己判断信封里的 `code`   |

统一成一个密封类，上层只处理这一种类型：

```kotlin
sealed interface ApiResult<out T> {
    data class Success<T>(val data: T) : ApiResult<T>
    data class HttpError(val code: Int, val message: String) : ApiResult<Nothing>
    data class BusinessError(val code: Int, val message: String) : ApiResult<Nothing>
    data class NetworkError(val cause: Throwable) : ApiResult<Nothing>
}
```

包一层 `safeApiCall`，把异常吃掉并翻译成类型：

```kotlin
suspend fun <T> safeApiCall(block: suspend () -> T): ApiResult<T> = try {
    ApiResult.Success(block())
} catch (e: HttpException) {
    ApiResult.HttpError(e.code(), e.message())
} catch (e: IOException) {
    ApiResult.NetworkError(e)
} catch (e: SerializationException) {
    // 服务端字段变了、类型对不上
    ApiResult.BusinessError(-1, "数据解析失败")
}
```

注意 `HttpException` 是 `retrofit2.HttpException`，别和 `org.apache.http` 那个搞混。

UI 层就可以这样写，不用再关心异常类型：

```kotlin
when (val result = repo.getNote(id)) {
    is ApiResult.Success -> render(result.data)
    is ApiResult.HttpError -> showError("服务器错误 ${result.code}")
    is ApiResult.BusinessError -> toast(result.message)
    is ApiResult.NetworkError -> showOffline()
}
```

**一个常见错误**：在 Repository 里 `catch (e: Exception) { null }`。异常被吞掉，界面只能显示“加载失败”，用户和你都不知道是断网还是 token 过期。

## 拦截器设计

拦截器是网络层唯一适合做“横切逻辑”的地方——所有请求都要加的东西，都放这儿。

### 鉴权

```kotlin
class AuthInterceptor(
    private val tokenProvider: () -> String?
) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val token = tokenProvider()
        val request = if (token.isNullOrBlank()) {
            chain.request()
        } else {
            chain.request().newBuilder()
                .header("Authorization", "Bearer $token")
                .build()
        }
        return chain.proceed(request)
    }
}
```

### 公共参数

```kotlin
class CommonParamsInterceptor(
    private val appVersion: String
) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val origin = chain.request()
        val url = origin.url.newBuilder()
            .addQueryParameter("platform", "android")
            .addQueryParameter("appVersion", appVersion)
            .build()
        return chain.proceed(origin.newBuilder().url(url).build())
    }
}
```

### 顺序很重要

```kotlin
OkHttpClient.Builder()
    .addInterceptor(AuthInterceptor { tokenStore.token })
    .addInterceptor(CommonParamsInterceptor(BuildConfig.VERSION_NAME))
    .addInterceptor(HttpLoggingInterceptor().apply {
        level = if (BuildConfig.DEBUG) HttpLoggingInterceptor.Level.BODY
                else HttpLoggingInterceptor.Level.NONE
    })
    .build()
```

**日志拦截器放最后**，这样 Logcat 里看到的是经过鉴权、加了公共参数之后的**最终请求**。放在最前面，你会看到一堆没有 token 的请求，然后怀疑人生。

另外，`addInterceptor`（应用拦截器）和 `addNetworkInterceptor`（网络拦截器）不是一回事：前者只被调用一次，能拿到原始请求；后者在真正建立连接时调用，会拿到重定向后的请求，还可能被调用多次。日志用应用拦截器就行。

### Token 过期怎么办

401 的处理有两种做法：

- **简单版**：`safeApiCall` 里收到 401 → 清 token → 抛一个「登录已过期」的业务错误，让 UI 跳登录页。
- **复杂版**：拦截器里同步刷新 token 再重放请求。要处理并发（多个请求同时 401 只刷新一次）、刷新接口本身 401 要防止死循环，实现成本不低。项目小的时候别上这套。

## 超时与重试

```kotlin
OkHttpClient.Builder()
    .connectTimeout(15, TimeUnit.SECONDS)   // 建立连接
    .readTimeout(30, TimeUnit.SECONDS)      // 等响应
    .writeTimeout(30, TimeUnit.SECONDS)     // 上传
    .retryOnConnectionFailure(true)         // 默认就是 true，连接层失败会重试
    .build()
```

几个判断：

- **连接超时短、读超时长**。连不上通常几秒内就有结果，而服务端处理慢是正常的。
- **不要盲目重试 POST**。上传订单、支付这类非幂等请求重试可能造成重复下单。OkHttp 的 `retryOnConnectionFailure` 只在**连接层**失败时重试，不会重放已经发出并收到响应的请求，相对安全；自己手写的重试逻辑要额外小心。
- **重试要有上限**，指数退避比固定间隔好。

## 多环境与多 BaseUrl

把地址从代码里拿出来，放到 `build.gradle.kts`：

```kotlin
buildTypes {
    debug {
        buildConfigField("String", "BASE_URL", "\"https://dev-api.example.com/\"")
    }
    release {
        buildConfigField("String", "BASE_URL", "\"https://api.example.com/\"")
    }
}
```

`baseUrl` **必须以 `/` 结尾**，否则 Retrofit 在拼接相对路径时会丢层级：`https://api.example.com/v1` + `notes` 会变成 `https://api.example.com/notes`。

需要连多个服务器（比如图片服务、第三方 API）时，用限定符区分：

```kotlin
@Provides @Singleton @Named("main")
fun provideMainRetrofit(client: OkHttpClient): Retrofit = ...

@Provides @Singleton @Named("upload")
fun provideUploadRetrofit(client: OkHttpClient): Retrofit = ...
```

偶尔的单次特殊域名可以用 `@Url`：

```kotlin
@GET
suspend fun download(@Url url: String): ResponseBody
```

## 网络层不该做的事

| 不该做                                      | 应该由谁做                               |
| ------------------------------------------- | ---------------------------------------- |
| 缓存响应（自己写 Map 存）                   | Room / OkHttp 的 `Cache` / Repository    |
| 弹 Toast、跳页面                            | UI 层                                    |
| 持有 `Context`、`Activity`                  | 需要 Context 时只传 `applicationContext` |
| 在拦截器里判断业务（比如 code=1001 就跳转） | Repository / ViewModel                   |
| 直接返回 `UiState`                          | ViewModel                                |

一句话：**网络层只负责「把请求发出去、把响应变成 Kotlin 对象」**，别的都往上层推。

## 常见坑

**1. `baseUrl` 结尾少了 `/`**

路径拼接出错，报 404 而且很难看出来。Retrofit 也要求 baseUrl 必须以 `/` 结尾。

**2. 每次请求都新建 Retrofit / OkHttpClient**

每个 `OkHttpClient` 都有独立的连接池和线程池，重复创建等于每次请求都重新握手。必须单例。

**3. 忘了 `ignoreUnknownKeys = true`**

服务端加个字段，客户端直接 `SerializationException` 崩溃。这个配置几乎所有项目都该开。

**4. 错误全 catch 成 `Exception`**

UI 分不清断网和 token 过期，只能统一提示“网络错误”。按上面三类分开建模。

**5. 在拦截器里读 `response.body.string()`**

Body 是一次性的流，读一次就空了，后面 Retrofit 解析会拿到空字符串。要在拦截器里看内容，用 `response.peekBody(1024 * 1024)`。

**6. 日志拦截器 `Level.BODY` 上线**

Token、手机号、身份证全打到 Logcat，等于把用户数据送出去。只在 `BuildConfig.DEBUG` 时开。

**7. 明文 HTTP**

Android 9+ 默认禁止，正式包必须 HTTPS。开发期要连本地服务，单独配 `network_security_config`，不要全局放开。

**8. 让 UI 直接调 Api**

绕过了 Repository，缓存、错误转换、模型映射全部失效，界面里到处是 `try/catch`。

## 小结

- 接口按资源拆，DTO 只管 JSON，拦截器只管横切，Repository 管缓存和转换。
- 错误分三类建模（IO / HTTP / 业务），用 `ApiResult` 统一往上抛。
- 拦截器顺序：鉴权 → 公共参数 → 日志（最后）。
- 超时要分层设置，非幂等请求不要乱重试。
- 网络层只做「发请求 + 转对象」，提示、缓存、跳转都不归它管。

相关：[OkHttp](./okHttp.md)、[Retrofit](./retrofit.md)、[Repository](./repository.md)
