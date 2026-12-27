# Quick start

## Installation

There are two ways to download it:

- `docker` deployment
- the official `jar` package

Officially only the jar is published (download it from GitHub releases and run `java -jar sentinel-dashboard.jar`). The default port is 8080, and there is no official image. However, there is a widely used community image `bladex/sentinel-dashboard`, maintained by a team.

```bash
docker run -d --name sentinel-dashboard \
  -p 8858:8858 \
  bladex/sentinel-dashboard:1.8.10
```

Or write it into `docker-compose.yml`:

```yaml title="docker-compose.yml"
services:
  sentinel-dashboard:
    image: bladex/sentinel-dashboard:1.8.10
    container_name: sentinel-dashboard
    ports:
      - "8858:8858"
    restart: unless-stopped

```

:::tip

If you run the `jar` package, change the port by running `java -jar sentinel-dashboard.jar --server.port=xxxx`.

:::

The default username and password are both `sentinel`.

:::warning

The console does **not automatically show your microservices**. The client must **send at least one request first**; only then does Sentinel initialize and send a heartbeat to the console, and the application appears on the left side of the console.

:::

## Spring Boot

Add the SCA Sentinel starter to the microservice's `pom.xml`. No version is needed; it is managed by the SCA BOM:

```xml title="pom.xml"
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-sentinel</artifactId>
</dependency>
```

Tell the client the console address in `application.yaml`:

```yaml title="application.yaml"
spring:
  cloud:
    sentinel:
      transport:
        dashboard: localhost:8858   # address of your deployed console
        port: 8719                  # local port for client-console communication; default 8719
      eager: true                   # connect to the console at startup instead of waiting for the first request
```

**`eager: true`** is a very handy switch: with it, the application registers with the console as soon as it starts, avoiding the wait of "having to send a request before the app shows up".

## @SentinelResource

Annotate a method with `@SentinelResource` to declare it as a resource and specify what logic runs **when rate-limited / circuit-broken** and **when business code throws an exception**.

The two fallback methods are the easiest to confuse:

| Parameter      | Triggered when                                            | Problem it handles                         |
| -------------- | --------------------------------------------------------- | ------------------------------------------ |
| `blockHandler` | A Sentinel rule takes effect and blocks the request       | Traffic-control-level "rejection"          |
| `fallback`     | **Business code inside the method throws an exception**   | Business-logic-level "failure"             |

```java
@RestController
public class OrderController {

    @GetMapping("/order/{id}")
    @SentinelResource(
        value = "getOrder",                    // resource name; this is what you see in the console
        blockHandler = "getOrderBlocked",      // called when rate-limited / circuit-broken by Sentinel
        fallback = "getOrderFallback"          // called on business exceptions
    )
    public String getOrder(@PathVariable String id) {
        if ("bad".equals(id)) {
            throw new RuntimeException("Simulated business exception");
        }
        return "order:" + id;
    }

    // Fallback signature: original method parameters + BlockException
    public String getOrderBlocked(String id, BlockException ex) {
        return "Request was rate-limited, please try again later";
    }

    // fallback signature: same parameters as the original method (optionally plus Throwable)
    public String getOrderFallback(String id, Throwable t) {
        return "Query failed, returning fallback data";
    }
}
```

**Signature rules for the two fallback methods**: `blockHandler` must have one extra `BlockException` parameter compared to the original method; `fallback` must either have exactly the same parameter list as the original method or one extra `Throwable` at the end.

## config

Start the microservice, hit the endpoint once, and the resource `getorder` appears in the console's **"Cluster Point Link"**. Click **"+ Flow"** on the right to add a rule.

Four of the most commonly used rule types:

| Rule                        | In one sentence                                                                 | Typical scenario                                                    |
| :-------------------------- | :------------------------------------------------------------------------------ | :------------------------------------------------------------------ |
| **Flow rule**               | Limit QPS or concurrent thread count                                            | Protect a flash-sale endpoint from burst traffic                    |
| **Degrade rule**            | **Automatically cut off calls** when a dependency slows down or the error rate rises, then half-open to recover after a while | Downstream endpoint times out; prevent the caller from being dragged down |
| **Param (hot spot) rule**   | Refine rate limiting to **method parameter values**                             | A hot product ID gets hammered; limit only it, not others           |
| **System rule**             | Fall back on **machine-wide metrics** such as CPU, load, average RT            | Protect machines from being overwhelmed during big promotions       |

Suggested learning path: first add a **flow rule (QPS=2)** to an endpoint, refresh rapidly in the browser, and observe the request being intercepted by `blockHandler`; then add a **degrade rule (slow-call ratio)**, simulate a slow call with `Thread.sleep(2000)` in the business method, and observe requests going directly to `fallback` once the circuit breaker trips.

## rule persistent

Rules configured in the Sentinel console **live only in memory by default**. Once the microservice restarts, all rules are lost. If you already have Nacos set up, you can use it for **persistent rule storage**.

Add the datasource dependency:

```xml title="pom.xml"
<dependency>
    <groupId>com.alibaba.csp</groupId>
    <artifactId>sentinel-datasource-nacos</artifactId>
</dependency>
```
