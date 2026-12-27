# Quick Start

## Add Dependencies

Create a new module named `gateway-service` under the project root, then add the following to its `pom.xml`:

```xml title="pom.xml"
<dependencies>
    <!-- Gateway itself (note the coordinate change in 5.x) -->
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-gateway-server-webflux</artifactId>
    </dependency>

    <!-- Nacos service discovery -->
    <dependency>
        <groupId>com.alibaba.cloud</groupId>
        <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
    </dependency>
</dependencies>
```

:::tip

In 5.x, the starter coordinate is `spring-cloud-starter-gateway-server-webflux`, not the old `spring-cloud-starter-gateway`. The version is managed by the Spring Cloud BOM, so you do not need to specify one manually.

:::

> Note: `spring-boot-starter-web` must not appear in the dependency tree of the Gateway module.

## Configuration

> **Prefix change in 5.x**: use `spring.cloud.gateway.server.webflux.routes`. The old prefix `spring.cloud.gateway.routes` is silently ignored, which causes 404s.

```yaml title="application.yaml"
server:
  port: 10010   # Gateway port, avoid Nacos console's 8080

spring:
  application:
    name: gateway-service

  cloud:
    nacos:
      discovery:
        server-addr: localhost:8848
        username: nacos
        password: your-nacos-password

    gateway:
      server:
        webflux:
          routes:
            - id: user-service
              uri: lb://user-service    # Fetch the instance list of user-service from Nacos
              predicates:
                - Path=/api/user/**     # Matching path
              filters:
                - StripPrefix=1         # Strip the first path segment /api

            - id: order-service
              uri: lb://order-service
              predicates:
                - Path=/api/order/**
              filters:
                - StripPrefix=1
```

- id: unique identifier of the route
- uri: target address; `lb://service-name` forwards through the registry with load balancing
- predicates: assertions; the route matches only when the conditions are met
- filters: process the request/response before and after forwarding

## Start

1. Start Nacos
2. Start the business services
3. Start `gateway-service`
