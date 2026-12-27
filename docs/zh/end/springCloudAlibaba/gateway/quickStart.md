# 快速开始

## 引入依赖

在项目根目录新建一个模块`gateway-service`，然后再该模块的`pom.xml`加上：

```xml title="pom.xml"
<dependencies>
    <!-- Gateway 本体（注意 5.x 坐标变化） -->
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-gateway-server-webflux</artifactId>
    </dependency>

    <!-- Nacos 服务发现 -->
    <dependency>
        <groupId>com.alibaba.cloud</groupId>
        <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
    </dependency>
</dependencies>
```

:::tip

5.x 的 starter 坐标是 `spring-cloud-starter-gateway-server-webflux`，不是旧的 `spring-cloud-starter-gateway`。版本由 Spring Cloud BOM 管理，不需要手写版本号。

:::

> 注意Gateway模块的依赖树里不能出现`spring-boot-starter-web`

## 配置

> **5.x 配置前缀变化**：使用 `spring.cloud.gateway.server.webflux.routes`，旧前缀 `spring.cloud.gateway.routes` 会被静默忽略，导致 404。

```yaml title="application.yaml"
server:
  port: 10010   # 网关端口，避开 Nacos 控制台 8080

spring:
  application:
    name: gateway-service

  cloud:
    nacos:
      discovery:
        server-addr: localhost:8848
        username: nacos
        password: 你的Nacos密码

    gateway:
      server:
        webflux:
          routes:
            - id: user-service
              uri: lb://user-service    # 从 Nacos 获取 user-service 的实例列表
              predicates:
                - Path=/api/user/**     # 匹配的路径
              filters:
                - StripPrefix=1         # 去掉路径的第一段 /api

            - id: order-service
              uri: lb://order-service
              predicates:
                - Path=/api/order/**
              filters:
                - StripPrefix=1
```

- id：路由唯一标识
- uri：目标地址，`lb://服务名`表示走注册中心负载均衡
- predicates：断言，满足条件才匹配这条路由
- filters：过滤器，转发前后对请求/响应做加工

## 启动

1. 启动Nacos
2. 启动业务服务
3. 启动`gateway-service`