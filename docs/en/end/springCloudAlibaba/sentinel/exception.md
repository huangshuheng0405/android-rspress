# Exception

Sentinel's exception system revolves around one core parent class, `BlockException`. When a request is **blocked by a Sentinel rule**, a subclass of `BlockException` is thrown. If **business code itself throws an exception**, it is not wrapped into `BlockException` — this is the basis for the division of labor between `blockHandler` and `fallback`.

#### Exception hierarchy

```
BlockException (abstract class, extends Exception)
├── FlowException            // triggered by a flow rule
├── DegradeException         // triggered by a degrade (circuit breaking) rule
├── ParamFlowException       // triggered by a hot-spot parameter rule
├── AuthorityException       // triggered by an authority (whitelist/blacklist) rule
└── SystemBlockException     // triggered by a system adaptive protection rule
```

#### Sub-exceptions in detail

| Exception class            | Trigger condition                                                                              | Corresponding rule type    |
| :------------------------- | :--------------------------------------------------------------------------------------------- | :------------------------- |
| **`FlowException`**        | QPS or concurrent thread count exceeds the flow rule threshold                                 | Flow rule                  |
| **`DegradeException`**     | Slow-call ratio, error ratio or error count reaches the degrade threshold; requests are blocked while the **circuit breaker is OPEN** | Degrade rule |
| **`ParamFlowException`**   | Access frequency of a **specific parameter value** (e.g. a particular product ID) exceeds the hot-spot rule threshold | Param (hot spot) rule |
| **`AuthorityException`**   | The request origin is not in the whitelist, or matches the blacklist                           | Authority rule             |
| **`SystemBlockException`** | Overall system load (CPU, average RT, incoming QPS, etc.) exceeds the adaptive protection threshold | System rule           |

#### `blockHandler` vs `fallback`

This is where `@SentinelResource` is easiest to confuse; the division of labor depends on **the exception type**:

| Fallback method | Exception types handled                    | Typical scenario                                                                |
| --------------- | ------------------------------------------ | ------------------------------------------------------------------------------- |
| `block`         | `BlockException` and its subclasses        | Blocked by a Sentinel rule                                                      |
| `fallback`      | Other exceptions thrown by business code   | Business failures such as DB connection failure, `NullPointerException`, downstream timeout |

When a `BlockException` is thrown, the handling order is:

1. **First, check whether `@SentinelResource` has a `blockHandler`**: if configured, it is **invoked immediately** to handle the exception, and the process ends.
2. **Next, check whether `fallback` is configured**: if no `blockHandler` is set, the `BlockException` goes to the `fallback` method, because `BlockException` is itself a subclass of `Throwable`.
3. **Finally, propagate the exception upward**: if neither `blockHandler` nor `fallback` is configured, the `BlockException` is thrown directly from the annotated method. It may then be caught by an outer, global exception handling mechanism (such as `@ControllerAdvice`), or eventually surface as a server error.

## @SentinelResource

```java
@SentinelResource(
    value = "userInfo",                          // resource name; rules are configured against it
    blockHandler = "handleBlock",                // handles only BlockException
    fallback = "handleFallback",                 // handles business Throwable
    exceptionsToIgnore = IllegalArgumentException.class  // these exceptions bypass fallback
)
public User getUser(Long id) {
    return userService.get(id);                  // business code
}

// Signature = original method parameters + one extra BlockException at the end
public User handleBlock(Long id, BlockException ex) {
    return User.empty("Rate limited / circuit broken");
}

// Signature = original method parameters + one extra Throwable at the end
public User handleFallback(Long id, Throwable t) {
    return User.empty("Business fallback");
}

```

Rules:

- Signatures must match exactly: same return type, same original parameter list, plus the extra trailing parameter. `blockHandler` appends `BlockException`, `fallback` appends `Throwable`. If anything is missing, the method will not be found and the exception is thrown directly.
- It must be `public`; if the handler lives in another class, it must also be `static`.
- `blockHandler` takes precedence over `fallback`.

Still returns 500 at the web layer:

When `@SentinelResource` has no `blockHandler`, `BlockException` bubbles up to Spring's global exception handler and returns 500. To return `429` with a unified JSON body, configure a custom handler:

```java
@Component
public class MyBlockHandler implements BlockExceptionHandler {
    @Override
    public void handle(HttpServletRequest req, HttpServletResponse resp, BlockException ex) throws Exception {
        resp.setStatus(429);
        resp.setContentType("application/json;charset=UTF-8");
        String msg = ex instanceof FlowException ? "Too many requests" : "Service temporarily unavailable";
        resp.getWriter().write("{\"code\":429,\"msg\":\"" + msg + "\"}");
    }
}

```
