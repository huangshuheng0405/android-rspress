# Introduce

## 服务发现

`@FeignClient(name = "...")`里的名字，必须和提供方Nacos中注册的`spring.application.name`一致。Feign通过Nacos获取实例列表，你不需要在代码里写IP和端口

## 负载均衡

当同一个服务有多个实例时，Feign默认会通过Spring Cloud LoadBalance以轮询等方式分发请求。引入依赖后自动注入

## 熔断降级

Feign本身不负责熔断，需要和Sentinel配合。在`application.yaml`中开启：

```yaml title="application.yaml"
feign:
  sentinel:
    enabled: true
```

然后在`@FeignClient`上指定`fallbackFactory`：

```java
@FeignClient(name = "service-user", fallbackFactory = UserClientFallbackFactory.class)
public interface UserClient { ... }
```

```java
@Component
public class UserClientFallbackFactory implements FallbackFactory<UserClient> {
    @Override
    public UserClient create(Throwable cause) {
        return id -> User.degraded("用户服务暂不可用: " + cause.getMessage());
    }
}
```

推荐用`FallbackFactory`而不是简单的`fallback`类，因为能拿到`Throwable cause`，方便在降级逻辑里区分是**被Sentinel限流/熔断还是业务异常**，对排查问题很有帮助

## 超时与日志

超时：Open Feign默认的超时时间，如果下游服务处理较慢，调用方会先抛出超时异常，可以在`application.yaml`中按服务或全局调整：

```yaml title="application"
spring:
  cloud:
    openfeign:
      client:
        config:
          default:                # 全局默认
            connect-timeout: 5000
            read-timeout: 10000
          service-user:           # 针对特定服务覆盖
            read-timeout: 30000
```

日志：Feign的日志级别默认`NONE`，调试时看不到请求细节。可以在配置文件中按服务调整，同时把对应客户端接口的日志级别设为 `DEBUG`：

```yaml
spring:
  cloud:
    openfeign:
      client:
        config:
          service-user:
            logger-level: FULL   # 记录请求方法、URL、头信息、请求体等全部细节
```

| 环节         | 由谁负责                  | 你需要做的                                          |
| :----------- | :------------------------ | :-------------------------------------------------- |
| **服务发现** | Nacos                     | 提供方注册到 Nacos，调用方配 `server-addr`          |
| **远程调用** | OpenFeign                 | 定义 `@FeignClient` 接口                            |
| **负载均衡** | Spring Cloud LoadBalancer | 自动生效，无需配置                                  |
| **熔断降级** | Sentinel                  | 开启 `feign.sentinel.enabled`，写 `FallbackFactory` |