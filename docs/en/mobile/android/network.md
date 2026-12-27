# Network

Getting network requests "working" is easy; keeping them maintainable six months later is hard. This page is about **how to organize the network layer**: how to configure dependencies, structure directories, model errors and order interceptors.

> This page only covers network layer design. For OkHttp's interceptor chain, connection pool and caching see [OkHttp](./okHttp.md); for Retrofit annotations, converters and multiple base URLs see [Retrofit](./retrofit.md).

## Dependencies and permissions

**Permissions**: internet access must be declared; add the second one if you need to check network state.

```xml title="AndroidManifest.xml"
<uses-permission android:name="android.permission.INTERNET" />
<!-- add when checking network state -->
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

**Dependencies**: Retrofit + OkHttp + logging interceptor + Kotlin Serialization.

```kotlin
dependencies {
    implementation("com.squareup.retrofit2:retrofit:$retrofit_version")
    implementation("com.squareup.okhttp3:okhttp:$okhttp_version")
    implementation("com.squareup.okhttp3:logging-interceptor:$okhttp_version")

    // JSON: kotlinx.serialization (requires the kotlin-serialization plugin)
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:$serialization_version")
    // Converter between Retrofit and Kotlin Serialization.
    // Newer Retrofit officially provides converter-kotlinx-serialization;
    // older versions use Jake Wharton's retrofit2-kotlinx-serialization-converter — follow official docs
    implementation("com.squareup.retrofit2:converter-kotlinx-serialization:$retrofit_version")
}
```

Two things to know in advance:

- **Android 9+ blocks cleartext HTTP by default**, allowing only HTTPS. During development, allow local services separately in `network_security_config`; release builds always use HTTPS.
- **Configure `Json` with `ignoreUnknownKeys = true`**, otherwise adding one server field crashes the client (also covered in "Common pitfalls").

## Layering and directories

A maintainable network layer usually looks like this:

```
data/
├── remote/
│   ├── api/            NoteApi, UserApi, AuthApi (split by business)
│   ├── dto/            NoteDto, ApiResponse (network models)
│   ├── interceptor/    AuthInterceptor, HeaderInterceptor
│   ├── mapper/         Dto → Entity / Domain conversions
│   └── NetworkModule   Hilt provides OkHttp / Retrofit / Api
├── local/              Room, DataStore
└── repository/         NoteRepository
```

Pin down each layer's responsibility, or they seep into each other:

| Layer         | Only does this                                  | Does not do                                   |
| ------------- | ----------------------------------------------- | --------------------------------------------- |
| `Api` interface | Declare requests and parameters               | Assemble common params, decide errors, retry  |
| `DTO`         | One-to-one description of server JSON           | Contain business logic, be exposed to UI      |
| `Interceptor` | Uniformly modify requests/responses (headers, logging, auth) | Business branches, showing toasts |
| `Repository`  | Caching, merging sources, model mapping         | Call `new OkHttpClient()` directly            |

## Split interfaces by resource

Do not put fifty methods in one `ApiService` — it becomes a huge file nobody dares touch. Split by business boundary:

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

Rule: **one interface file per backend resource/module**. Do not over-split either; `NoteDetailApi` and `NoteListApi` are unnecessary.

## Unified response envelope

Most backends wrap a layer:

```json
{ "code": 0, "message": "ok", "data": { "id": 1, "title": "..." } }
```

Corresponding model:

```kotlin title="ApiResponse.kt"
@Serializable
data class ApiResponse<T>(
    val code: Int,
    val message: String = "",
    val data: T? = null
)
```

## Data models

```kotlin title="User.kt"
data class User(
    val id: Long,
    val username: String
)
```

This class corresponds to the user object in the backend JSON.

## API interface

```kotlin title="ApiService.kt"
import retrofit2.http.GET

interface ApiService {

    @GET("user/info")
    suspend fun getUserInfo(): ApiResponse<User>

}
```

Suppose the backend URL is `http://10.0.2.2:8080/user/info`, then the base URL is `http://10.0.2.2:8080/`.

:::warning

Note: the Android emulator accessing a service on your computer's localhost usually needs `10.0.2.2`, not `localhost`.

:::

## Creating the Retrofit instance

```
```

## Wrapping request errors

### ApiError

```kotlin
sealed class ApiError {

    // HTTP error
    data class Http(
        val httpCode: Int,
        val message: String
    ) : ApiError()

    // Business error
    data class Business(
        val businessCode: Int,
        val message: String
    ) : ApiError()

    // Network error
    data class Network(
        val message: String
    ) : ApiError()

    // Other unknown error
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

            // 1. Execute the network request
            val response = block()

            // 2. Check the business code
            if (response.code == SUCCESS_CODE) {

                ApiResult.Success(response.data)

            } else {

                // Business error
                ApiResult.Failure(
                    ApiError.Business(
                        businessCode = response.code,
                        message = response.message
                    )
                )
            }

        } catch (e: HttpException) {

            // 3. HTTP status error
            ApiResult.Failure(
                ApiError.Http(
                    httpCode = e.code(),
                    message = getHttpErrorMessage(e.code())
                )
            )

        } catch (e: IOException) {

            // 4. Network error
            ApiResult.Failure(
                ApiError.Network(
                    message = "Network connection failed or request timed out"
                )
            )

        } catch (e: Exception) {

            // 5. Other errors
            ApiResult.Failure(
                ApiError.Unknown(
                    message = e.message ?: "Unknown error"
                )
            )
        }
    }

    // Return an error message by HTTP status code
    private fun getHttpErrorMessage(code: Int): String {
        return when (code) {
            400 -> "Invalid request parameters"
            401 -> "Not logged in or session expired"
            403 -> "No permission to access"
            404 -> "Requested endpoint does not exist"
            408 -> "Request timed out"
            429 -> "Too many requests"
            500 -> "Internal server error"
            502 -> "Bad gateway"
            503 -> "Server temporarily unavailable"
            504 -> "Gateway timeout"
            else -> "HTTP request failed: $code"
        }
    }
}
```

Handle business errors and HTTP errors separately.

## Error modeling

There are actually three kinds of network layer errors; mixing them is the start of a disaster:

| Type              | Example                          | Caught as                 |
| ----------------- | -------------------------------- | ------------------------- |
| Network/IO error  | No network, DNS failure, timeout | `IOException`             |
| HTTP error        | 401, 404, 500                    | `retrofit2.HttpException` |
| Business error    | HTTP 200, but `code = 1001`      | Check the envelope `code` yourself |

Unify them into one sealed class; the upper layer handles only that type:

```kotlin
sealed interface ApiResult<out T> {
    data class Success<T>(val data: T) : ApiResult<T>
    data class HttpError(val code: Int, val message: String) : ApiResult<Nothing>
    data class BusinessError(val code: Int, val message: String) : ApiResult<Nothing>
    data class NetworkError(val cause: Throwable) : ApiResult<Nothing>
}
```

Wrap with `safeApiCall` to swallow exceptions and translate them into types:

```kotlin
suspend fun <T> safeApiCall(block: suspend () -> T): ApiResult<T> = try {
    ApiResult.Success(block())
} catch (e: HttpException) {
    ApiResult.HttpError(e.code(), e.message())
} catch (e: IOException) {
    ApiResult.NetworkError(e)
} catch (e: SerializationException) {
    // server fields changed or types do not match
    ApiResult.BusinessError(-1, "Failed to parse data")
}
```

Note `HttpException` is `retrofit2.HttpException`; do not confuse it with the one in `org.apache.http`.

The UI layer can then be written without caring about exception types:

```kotlin
when (val result = repo.getNote(id)) {
    is ApiResult.Success -> render(result.data)
    is ApiResult.HttpError -> showError("Server error ${result.code}")
    is ApiResult.BusinessError -> toast(result.message)
    is ApiResult.NetworkError -> showOffline()
}
```

**A common mistake**: `catch (e: Exception) { null }` in Repository. The exception is swallowed and the UI can only show "load failed"; neither the user nor you know if it was offline or an expired token.

## Interceptor design

Interceptors are the only place in the network layer suitable for "cross-cutting logic" — everything every request needs goes here.

### Authentication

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

### Common parameters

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

### Order matters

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

**Put the logging interceptor last**, so what you see in Logcat is the **final request** after authentication and common parameters. Put it first and you'll see requests without tokens and question your life.

Also, `addInterceptor` (application interceptor) and `addNetworkInterceptor` (network interceptor) are different: the former is called once and sees the original request; the latter is called when a connection is actually made, sees redirected requests and may be called multiple times. Use application interceptors for logging.

### What to do when the token expires

Two approaches to handling 401:

- **Simple**: in `safeApiCall`, on 401 → clear token → throw a "session expired" business error, letting the UI navigate to login.
- **Complex**: in an interceptor, synchronously refresh the token and replay the request. Must handle concurrency (multiple simultaneous 401s refresh only once) and avoid infinite loops when the refresh endpoint itself returns 401. Costly; skip it for small projects.

## Timeouts and retries

```kotlin
OkHttpClient.Builder()
    .connectTimeout(15, TimeUnit.SECONDS)   // establish connection
    .readTimeout(30, TimeUnit.SECONDS)      // wait for response
    .writeTimeout(30, TimeUnit.SECONDS)     // upload
    .retryOnConnectionFailure(true)         // true by default; retries connection-layer failures
    .build()
```

Guidelines:

- **Short connect timeout, longer read timeout**. Connection failures usually resolve in seconds, while slow server processing is normal.
- **Do not blindly retry POST**. Retrying non-idempotent requests like creating orders or payments may cause duplicates. OkHttp's `retryOnConnectionFailure` only retries **connection-layer** failures and does not replay requests that were sent and got a response, so it is relatively safe; hand-written retry logic needs extra care.
- **Retries need a cap**; exponential backoff is better than fixed intervals.

## Multiple environments and base URLs

Move URLs out of code into `build.gradle.kts`:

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

`baseUrl` **must end with `/`**, otherwise Retrofit loses a path segment when joining relative paths: `https://api.example.com/v1` + `notes` becomes `https://api.example.com/notes`.

For multiple servers (e.g. image service, third-party API), distinguish with qualifiers:

```kotlin
@Provides @Singleton @Named("main")
fun provideMainRetrofit(client: OkHttpClient): Retrofit = ...

@Provides @Singleton @Named("upload")
fun provideUploadRetrofit(client: OkHttpClient): Retrofit = ...
```

For an occasional special domain, use `@Url`:

```kotlin
@GET
suspend fun download(@Url url: String): ResponseBody
```

## What the network layer should not do

| Should not do                                | Should be done by                          |
| -------------------------------------------- | ------------------------------------------ |
| Cache responses (hand-written Map)           | Room / OkHttp `Cache` / Repository         |
| Show Toasts, navigate pages                  | UI layer                                   |
| Hold `Context` / `Activity`                  | Pass only `applicationContext` when needed |
| Branch on business in interceptors (e.g. navigate on code=1001) | Repository / ViewModel      |
| Return `UiState` directly                    | ViewModel                                  |

In one sentence: **the network layer only sends requests and turns responses into Kotlin objects**; everything else is pushed upward.

## Common pitfalls

**1. `baseUrl` missing trailing `/`**

Path joining breaks with 404s that are hard to spot. Retrofit also requires baseUrl to end with `/`.

**2. Creating a new Retrofit / OkHttpClient per request**

Every `OkHttpClient` has its own connection pool and thread pool; recreating means a fresh handshake for every request. Must be a singleton.

**3. Forgetting `ignoreUnknownKeys = true`**

Adding a server field crashes the client with `SerializationException`. Almost every project should enable this.

**4. Catching everything as `Exception`**

The UI cannot tell offline from expired token and only shows "network error". Model the three categories above separately.

**5. Calling `response.body.string()` in an interceptor**

The body is a one-shot stream; read once and it is empty, so Retrofit later parses an empty string. To inspect content in an interceptor, use `response.peekBody(1024 * 1024)`.

**6. Shipping with logging `Level.BODY`**

Tokens, phone numbers and IDs all go to Logcat, leaking user data. Enable only when `BuildConfig.DEBUG`.

**7. Cleartext HTTP**

Blocked by default on Android 9+; release builds must use HTTPS. To reach a local service in development, configure `network_security_config` for it instead of allowing globally.

**8. Letting UI call Api directly**

Bypasses Repository; caching, error mapping and model conversion all stop working, and `try/catch` appears everywhere in the UI.

## Summary

- Split interfaces by resource; DTOs only describe JSON; interceptors only handle cross-cutting concerns; Repository handles caching and conversion.
- Model errors in three categories (IO / HTTP / business) and raise them uniformly as `ApiResult`.
- Interceptor order: auth → common params → logging (last).
- Set timeouts per layer; do not casually retry non-idempotent requests.
- The network layer only "sends requests + converts objects"; toasts, caching and navigation are not its job.

Related: [OkHttp](./okHttp.md), [Retrofit](./retrofit.md), [Repository](./repository.md)
