# Ktor

Ktor is an asynchronous HTTP framework written in Kotlin by JetBrains, split into **Client** and **Server**. On Android you only use **Client**, which has the same role as [Retrofit](./retrofit.md): send requests, receive responses, turn JSON into objects.

The biggest difference is that **Ktor requests are written directly in code, not declared as annotated interfaces**:

|              | Ktor Client                          | Retrofit                    |
| ------------ | ------------------------------------ | --------------------------- |
| Request definition | Kotlin DSL calls               | interface + annotations     |
| Result       | manual `.body<T>()`                  | return type of the interface method |
| Serialization | `ContentNegotiation` plugin         | `Converter`                 |
| Engine       | pluggable (OkHttp / CIO / Android)   | fixed OkHttp                |
| Best for     | KMP, full-stack Kotlin, DSL fans     | traditional Android projects, interface-driven |

Both are `suspend`-style and can coexist, but a project should pick one network stack. Layering and error modeling are identical to the [Network](./network.md) page.

## Dependencies

Ktor's **core contains no network engine**; you must add an engine dependency. On Android the OkHttp engine is recommended: connection pool, HTTP/2 and TLS are delegated to OkHttp.

```kotlin
// build.gradle.kts
plugins {
    kotlin("plugin.serialization") version "$kotlin_version"
}

dependencies {
    implementation("io.ktor:ktor-client-core:$ktor_version")
    implementation("io.ktor:ktor-client-okhttp:$ktor_version") // engine

    implementation("io.ktor:ktor-client-content-negotiation:$ktor_version") // JSON conversion
    implementation("io.ktor:ktor-serialization-kotlinx-json:$ktor_version")
    implementation("io.ktor:ktor-client-logging:$ktor_version") // optional: logging
}
```

Optional engines:

| Engine dependency     | Suitable for                                            |
| --------------------- | ------------------------------------------------------- |
| `ktor-client-okhttp`  | First choice on Android; reuses OkHttp's connection pool, HTTP/2 |
| `ktor-client-android` | Lightest; uses `HttpURLConnection` underneath, fewer features |
| `ktor-client-cio`     | Pure Kotlin coroutine implementation; common in KMP, works on Android with fewer features |

Network permission is the same as Retrofit; don't forget to declare it in `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

## Creating the client

`HttpClient` is thread-safe and holds the engine, connection pool and thread pool, so **there should be only one globally** — the same reason as not creating a new `OkHttpClient` per request.

```kotlin
val json = Json {
    ignoreUnknownKeys = true // adding server fields won't crash
    coerceInputValues = true
}

val client = HttpClient(OkHttp) {
    expectSuccess = true // non-2xx throws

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
        url("https://api.example.com/") // note the trailing /
        contentType(ContentType.Application.Json)
    }
}
```

Key configurations:

| Configuration                 | Effect                                               | If omitted                                       |
| ----------------------------- | ---------------------------------------------------- | ------------------------------------------------ |
| `HttpClient(OkHttp)`          | Specifies the engine, OkHttp here                    | core alone reports engine not found              |
| `expectSuccess = true`        | 4xx/5xx throw (default `false`; check status yourself) | error responses are parsed as normal responses |
| `ContentNegotiation` + `json` | object ⇄ JSON                                        | `body<T>()` throws `NoTransformationFoundException` |
| `HttpTimeout`                 | connect / request / socket timeouts                  | engine defaults; poor networks may hang          |
| `defaultRequest`              | global baseUrl, common headers, Content-Type         | repeat on every request                          |

> The baseUrl in `defaultRequest` ends with `/`, and request paths use relative form `"notes"`; a leading slash `"/notes"` starts from the domain root and is easy to get wrong.

### Reusing an existing OkHttpClient

If the project already has an `OkHttpClient` with interceptors, let Ktor reuse it:

```kotlin
val client = HttpClient(OkHttp) {
    engine {
        preconfigured = existingOkHttpClient
    }
}
```

## Sending requests

All request methods (`get`, `post`, `put`, `patch`, `delete`, `head`, `options`) are suspend functions returning `HttpResponse`.

### GET and query parameters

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
        keyword?.let { parameter("keyword", it) } // manually skip null
    }.body()
```

Calling `parameter` multiple times with the same key appends repeated parameters: `?tag=a&tag=b`. URL encoding is handled by Ktor automatically.

### Header and auth

```kotlin
client.get("me") {
    header(HttpHeaders.Authorization, "Bearer $token")
}

// equivalent built-in extension
client.get("me") {
    bearerAuth(token)
}
```

Fixed common headers (device info, channel) go in `defaultRequest`; dynamic tokens use `bearerAuth` or the [Auth plugin](#auth-and-token-refresh).

### POST / PUT / DELETE

```kotlin
@Serializable
data class CreateNoteRequest(val title: String, val body: String)

suspend fun createNote(request: CreateNoteRequest): NoteDto =
    client.post("notes") {
        setBody(request) // serialized by ContentNegotiation
    }.body()

client.put("notes/1") { setBody(request) }
client.delete("notes/1")
```

`Content-Type` is set globally by `contentType(...)` in `defaultRequest`; otherwise set it per request.

### Forms

```kotlin
client.post("login") {
    setBody(FormDataContent(Parameters.build {
        append("username", "tom")
        append("password", "123")
    }))
}
```

`FormDataContent` sets `Content-Type` to `application/x-www-form-urlencoded` automatically.

## Handling responses

```kotlin
val response: HttpResponse = client.get("notes")

// parse into objects (requires ContentNegotiation)
val notes: List<NoteDto> = response.body()

// status code, response headers
val code = response.status.value
val contentType = response.headers[HttpHeaders.ContentType]

// raw string
val text = response.bodyAsText()

// raw bytes (file download)
val bytes = response.body<ByteArray>()
```

| Need                  | Code                                       |
| --------------------- | ------------------------------------------ |
| Parse JSON to objects | `.body<T>()`                               |
| Read text only        | `.bodyAsText()`                            |
| Download bytes        | `.body<ByteArray>()`                       |
| Ignore response body  | call `post(...)` without `body()`          |

With `expectSuccess = true`, non-2xx throws `ResponseException`, so `body<T>()` only runs on the success path. To check yourself:

```kotlin
val response = client.get("notes")
if (response.status.isSuccess()) {
    val notes = response.body<List<NoteDto>>()
} else {
    val message = response.bodyAsText()
}
```

## Error handling

Ktor exceptions fall into categories, matching Retrofit's modeling:

| Exception                                                                             | Triggered by                |
| ------------------------------------------------------------------------------------- | --------------------------- |
| `ClientRequestException`                                                              | 4xx                         |
| `ServerResponseException`                                                             | 5xx                         |
| `RedirectResponseException`                                                           | 3xx (when auto-follow is off) |
| `HttpRequestTimeoutException` / `ConnectTimeoutException` / `SocketTimeoutException`  | timeouts                    |
| `IOException`                                                                         | no network, DNS failure, connection refused |
| `ContentConvertException` / `SerializationException`                                  | JSON fields/types mismatch  |

All timeout exceptions are subclasses of `IOException`, so catching it covers them; catch specific ones when you need to distinguish.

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
    // covers 4xx / 5xx; get status code and error body here
    ApiResult.HttpError(e.response.status.value, e.response.bodyAsText())
} catch (e: IOException) {
    // offline, timeouts
    ApiResult.NetworkError(e)
} catch (e: Exception) {
    // parse failures etc.
    ApiResult.UnknownError(e)
}
```

`ResponseException` is the common superclass of the three HTTP exceptions; `e.response` is that response, so you can read the error body from it.

## Auth and token refresh

Manually adding a token to every request is tedious; for automatic token refresh use Ktor's `Auth` plugin:

```kotlin
install(Auth) {
    bearer {
        loadTokens {
            BearerTokens(tokenStore.accessToken, tokenStore.refreshToken)
        }
        refreshTokens {
            // return null on failure and Ktor lets the 401 through
            val newToken = refreshApi.refresh(tokenStore.refreshToken)
            BearerTokens(newToken.access, newToken.refresh)
        }
        sendWithoutRequest { request ->
            request.url.host == "api.example.com"
        }
    }
}
```

On a 401, the plugin calls `refreshTokens` automatically and replays the request. Two pitfalls:

- **The refresh endpoint must use a client without the `Auth` plugin**, otherwise a failed refresh triggers another refresh — infinite loop.
- When multiple concurrent requests get 401 at once, Ktor coalesces refreshes into one, but your `refreshApi` should still be thread-safe.

## Timeouts and cancellation

Global timeouts are configured in `HttpTimeout`; a single request can override:

```kotlin
client.get("slow-report") {
    timeout {
        requestTimeoutMillis = 60_000
    }
}
```

No `suspendCancellableCoroutine` needed for cancellation: Ktor requests are suspend functions themselves, so **cancelling the coroutine cancels the request** (unlike raw OkHttp callbacks which need manual `cancel()`).

```kotlin
viewModelScope.launch {
    val notes = client.get("notes").body<List<NoteDto>>()
}
```

## Upload and download

### Multiple file upload

```kotlin
client.submitFormWithBinaryData(
    url = "upload",
    formData = formData {
        append("description", "Avatar")
        append(
            "file",
            file.readBytes(), // note: read files on Dispatchers.IO
            Headers.build {
                append(HttpHeaders.ContentType, "image/png")
                append(HttpHeaders.ContentDisposition, "filename=\"avatar.png\"")
            },
        )
    },
)
```

### Download

For small files just get bytes:

```kotlin
val bytes: ByteArray = client.get("files/1").body()
```

For large files do not read everything into memory; stream with `prepareGet`:

```kotlin
client.prepareGet("files/1").execute { response ->
    val channel = response.bodyAsChannel()
    // read and write to file as you go
}
```

## Providing with Hilt

Same as the Retrofit setup: let the container manage it and guarantee a global singleton:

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

## Common pitfalls

1. **Creating a new `HttpClient` per request**: rebuilds engine, connection pool and thread pool, i.e. a new handshake every time. Must be a singleton.
2. **Calling `body<T>()` without `ContentNegotiation`**: throws `NoTransformationFoundException`; looks like "parse failure" but the plugin is missing.
3. **`expectSuccess` defaults to `false`**: 4xx/5xx do not throw, and `body<T>()` may parse an error page. Either enable it or check `status.isSuccess()` every time.
4. **`Json` without `ignoreUnknownKeys`**: adding one server field causes `SerializationException`.
5. **Only core without an engine**: `HttpClient(OkHttp)` cannot find the OkHttp engine; compile/runtime error.
6. **baseUrl missing trailing `/`, or request path with leading `/`**: mismatched path joining, 404 hard to spot.
7. **Shipping `LogLevel.BODY`**: tokens and phone numbers go to Logcat; enable only when `BuildConfig.DEBUG`.

## Summary

- Ktor Client sends requests via DSL; `suspend` supports coroutine cancellation natively, not callbacks.
- core has no engine; Android recommends `ktor-client-okhttp`; `HttpClient` is a global singleton.
- JSON via `ContentNegotiation` + `kotlinx.serialization`; remember `ignoreUnknownKeys = true`.
- `expectSuccess = true` + classifying `ResponseException` / `IOException` gives the clearest error handling.
- Common baseUrl and headers in `defaultRequest`; token refresh via the `Auth` plugin (refresh client without Auth).
- Large files: stream with `prepareGet`; don't load everything into memory.

Related: [Retrofit](./retrofit.md), [OkHttp](./okHttp.md), [Network](./network.md), [Hilt](./hilt.md)
