# Introduce

## Service discovery

The name in `@FeignClient(name = "...")` must match the `spring.application.name` registered by the provider in Nacos. Feign fetches the instance list from Nacos, so you do not need to hardcode IPs and ports in your code.

## Load balancing

When a service has multiple instances, Feign distributes requests via Spring Cloud LoadBalancer (round-robin by default). It is auto-configured once the dependency is added.

## Circuit breaking and fallback

Feign itself does not handle circuit breaking; it works with Sentinel. Enable it in `application.yaml`:

```yaml title="application.yaml"
feign:
  sentinel:
    enabled: true
```

Then specify `fallbackFactory` on `@FeignClient`:

```java
@FeignClient(name = "service-user", fallbackFactory = UserClientFallbackFactory.class)
public interface UserClient { ... }
```

```java
@Component
public class UserClientFallbackFactory implements FallbackFactory<UserClient> {
    @Override
    public UserClient create(Throwable cause) {
        return id -> User.degraded("User service temporarily unavailable: " + cause.getMessage());
    }
}
```

Prefer `FallbackFactory` over a simple `fallback` class: it gives you the `Throwable cause`, making it easy to distinguish **Sentinel rate limiting / circuit breaking from business exceptions** in the fallback logic, which helps a lot with troubleshooting.

## Timeout and logging

Timeout: OpenFeign has a default timeout. If a downstream service is slow, the caller throws a timeout exception first. You can adjust it per service or globally in `application.yaml`:

```yaml title="application"
spring:
  cloud:
    openfeign:
      client:
        config:
          default:                # global default
            connect-timeout: 5000
            read-timeout: 10000
          service-user:           # override for a specific service
            read-timeout: 30000
```

Logging: Feign's log level defaults to `NONE`, so you cannot see request details while debugging. Configure it per service in the config file, and set the corresponding client interface's log level to `DEBUG`:

```yaml
spring:
  cloud:
    openfeign:
      client:
        config:
          service-user:
            logger-level: FULL   # logs full details: method, URL, headers, body, etc.
```

| Concern              | Handled by                | What you need to do                                                  |
| :------------------- | :------------------------ | :------------------------------------------------------------------- |
| **Service discovery** | Nacos                    | Provider registers with Nacos; consumer configures `server-addr`     |
| **Remote call**      | OpenFeign                 | Define a `@FeignClient` interface                                    |
| **Load balancing**   | Spring Cloud LoadBalancer | Works automatically; no configuration needed                         |
| **Circuit breaking** | Sentinel                  | Enable `feign.sentinel.enabled` and write a `FallbackFactory`        |
