# Exception

Sentinel的异常体系围绕一个核心父类`BlockException`展开。当请求被`Sentinel`**规则拦截**时，就会抛出 `BLockException`的子类，如果方法内部**业务代码自身抛出异常**，则不会被包装成`BlockException`，这就是 `blockHandler`和`fallback`的分工依据

#### 异常继承关系

```
BlockException (抽象类, extends Exception)
├── FlowException            // 流控规则触发
├── DegradeException         // 熔断降级规则触发
├── ParamFlowException       // 热点参数限流规则触发
├── AuthorityException       // 授权规则（黑白名单）触发
└── SystemBlockException     // 系统自适应保护规则触发
```

#### 各类子异常详解

| 异常类                     | 触发条件                                                                     | 对应规则类型         |
| :------------------------- | :--------------------------------------------------------------------------- | :------------------- |
| **`FlowException`**        | QPS 或并发线程数超过流控规则阈值                                             | 流控规则 (Flow)      |
| **`DegradeException`**     | 慢调用比例、异常比例或异常数达到熔断阈值，**熔断器处于 OPEN 状态**时拦截请求 | 熔断规则 (Degrade)   |
| **`ParamFlowException`**   | 某个**特定参数值**（如特定商品 ID）的访问频率超过热点参数规则阈值            | 热点规则 (Param)     |
| **`AuthorityException`**   | 请求来源（origin）不在授权规则的白名单中，或命中了黑名单                     | 授权规则 (Authority) |
| **`SystemBlockException`** | 系统整体负载（CPU、平均 RT、入口 QPS 等）超过自适应保护阈值                  | 系统规则 (System)    |

#### `blockHandler` vs `fallback`

这是在`@SentinelResource`时最容易混淆的地方，二者的分工取决于**异常的类型**：

| 兜底方法   | 处理的异常类型           | 典型场景                                                   |
| ---------- | ------------------------ | ---------------------------------------------------------- |
| `block`    | `BlockException`及其子类 | 被Sentinel规则拦截                                         |
| `fallback` | 业务代码抛出的其他异常   | 数据库连接失败、`NullPointerException`、下游超时等业务故障 |

一个`BlockException`被抛出，处理顺序：

1. **首先，检查 `@SentinelResource` 是否配置了 `blockHandler`**：如果配置了，就**立即调用它**来处理异常，流程结束。
2. **其次，检查是否配置了 `fallback`**：如果 `blockHandler` 没配置，那么 `BlockException` 会走到 `fallback` 方法，因为 `BlockException` 本身也是 `Throwable` 的子类。
3. **最后，异常向上抛出**：如果 `blockHandler` 和 `fallback` 都没有配置，`BlockException` 就会从注解方法中直接抛出，此时可能会被更外层的、全局性的异常处理机制（如 `@ControllerAdvice`）捕获，或者最终表现为一个服务器错误。

## @SentinelResource

```java
@SentinelResource(
    value = "userInfo",                          // 资源名，规则按它配
    blockHandler = "handleBlock",                // 只接 BlockException
    fallback = "handleFallback",                 // 接业务 Throwable
    exceptionsToIgnore = IllegalArgumentException.class  // 这些异常不走 fallback
)
public User getUser(Long id) {
    return userService.get(id);                  // 业务代码
}

// 签名 = 原方法参数 + 末尾多一个 BlockException
public User handleBlock(Long id, BlockException ex) {
    return User.empty("被限流/熔断了");
}

// 签名 = 原方法参数 + 末尾多一个 Throwable
public User handleFallback(Long id, Throwable t) {
    return User.empty("业务降级");
}

```

规则：

- 签名要完全对上：返回类型一致、原参数列表一致、某尾追加入参，`blockHandler`追加`BlockException`，`fallback`追加`Throwable`，缺一个都会找不到这个方法，异常直接抛出去
- 必须是`public`：如果handler写在另一个类里，那么还必须是`static`
- `blockHandler`优先级高于`fallback`

Web层还是500：

`@SentinelResource`没配`blockHandler`时，`BlockException`会冒到Spring全局异常处理器500。如果要配置`429`+统一JSON，配一个自定义处理器：

```java
@Component
public class MyBlockHandler implements BlockExceptionHandler {
    @Override
    public void handle(HttpServletRequest req, HttpServletResponse resp, BlockException ex) throws Exception {
        resp.setStatus(429);
        resp.setContentType("application/json;charset=UTF-8");
        String msg = ex instanceof FlowException ? "请求过于频繁" : "服务暂不可用";
        resp.getWriter().write("{\"code\":429,\"msg\":\"" + msg + "\"}");
    }
}

```

