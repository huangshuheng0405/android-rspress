# OkHttp

**OkHttp is an HTTP client library developed by Square**, the de facto standard network layer on Android.

- **Retrofit from the previous page is built on OkHttp**: Retrofit handles "turning interface declarations into requests", while OkHttp handles "actually sending requests and receiving responses".
- Built-in **connection pool, HTTP/2, transparent GZIP compression, response cache, automatic retry and redirect, TLS support**.
- Extend request and response handling uniformly through the **interceptor** mechanism.
- Written in Kotlin since 4.x.

## Core objects

| Object                         | Role                                                    |
| ------------------------------ | ------------------------------------------------------- |
| `OkHttpClient`                 | Client; holds configuration, connection pool, thread pool; **should be a global singleton** |
| `Request`                      | One request: URL, method, headers, body                 |
| `Response`                     | One response: status code, headers, body                |
| `Call`                         | A pending/executed request; can be cancelled            |
| `RequestBody` / `ResponseBody` | Request body / response body                            |
| `Interceptor`                  | Interceptor                                             |

## Basic usage

Create a client (singleton):

```kotlin
val client = OkHttpClient.Builder()
    .connectTimeout(15, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .writeTimeout(30, TimeUnit.SECONDS)
    .build()
```

### GET

**Synchronous: `execute()`**, blocks the current thread, **must not be called on the main thread**:

```kotlin
val request = Request.Builder()
    .url("https://api.example.com/notes")
    .header("Accept", "application/json")
    .build()

client.newCall(request).execute().use { response ->     // use closes the response automatically
    if (response.isSuccessful) {
        val json = response.body?.string()
    }
}
```

**Asynchronous: `enqueue()`**, runs on OkHttp's thread pool; the callback is **not on the main thread**:

```kotlin
client.newCall(request).enqueue(object : Callback {
    override fun onFailure(call: Call, e: IOException) { /* network-layer failure */ }

    override fun onResponse(call: Call, response: Response) {
        response.use {
            val json = it.body?.string()
            // to update UI you must switch back to the main thread yourself
        }
    }
})
```

### POST

```kotlin
val body = """{"title":"a","body":"b"}"""
    .toRequestBody("application/json; charset=utf-8".toMediaType())

val request = Request.Builder()
    .url("https://api.example.com/notes")
    .post(body)
    .build()
```

### Form and file

```kotlin
// form
val form = FormBody.Builder()
    .add("username", "tom")
    .add("password", "123")
    .build()

// Multipart (file upload)
val multipart = MultipartBody.Builder()
    .setType(MultipartBody.FORM)
    .addFormDataPart("description", "Avatar")
    .addFormDataPart("file", file.name, file.asRequestBody("image/*".toMediaType()))
    .build()
```

## Using it with coroutines

OkHttp's core API is **blocking** (`execute`) and **callback-based** (`enqueue`), not `suspend`. So:

- If you use **Retrofit**, it has already wrapped them as `suspend`; use it directly.
- If you use OkHttp directly, you need to convert callbacks into suspend functions (`suspendCancellableCoroutine` from the coroutine chapter):

```kotlin
suspend fun Call.await(): Response = suspendCancellableCoroutine { cont ->
    enqueue(object : Callback {
        override fun onResponse(call: Call, response: Response) {
            cont.resume(response) { _, _, _ -> response.close() }   // close response on cancellation
        }
        override fun onFailure(call: Call, e: IOException) {
            if (cont.isCancelled) return
            cont.resumeWithException(e)
        }
    })
    cont.invokeOnCancellation { cancel() }      // cancel the request when the coroutine is cancelled
}
```

## Timeouts

| Timeout          | Meaning                                                | Default      |
| ---------------- | ------------------------------------------------------ | ------------ |
| `connectTimeout` | Max time to establish the TCP/TLS connection           | 10 seconds   |
| `readTimeout`    | Max interval between two reads of data                 | 10 seconds   |
| `writeTimeout`   | Max interval between two writes of data                | 10 seconds   |
| `callTimeout`    | Total time limit for the **whole request** (from start to finishing reading the response) | 0 (no limit) |

Key point: `readTimeout` is the **interval between two chunks of data arriving**, not the total download time, so a large download that keeps receiving data will not trigger it. To cap the whole request, use `callTimeout`.
