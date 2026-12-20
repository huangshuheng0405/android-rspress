# Quick start

## Installation

两种下载方式

- `docker`部署
- 官方`jar`包

官方只发布jar包（在 github release 下载后运行`java -jar sentinel-dashboard.jar`），默认端口8080，没有官方镜像。不过社区有一个广泛使用的镜像`bladex/sentinel-dashboard`，有团队维护

```bash
docker run -d --name sentinel-dashboard \
  -p 8858:8858 \
  bladex/sentinel-dashboard:1.8.10
```

或者写进`docker compose.yml`：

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

如果运行`jar`包，需要改变端口，运行`java -jar sentinel-dashboard.jar --server.port=xxxx`即可

:::

默认用户名和密码都是`sentinel`。

:::warning

控制台本身**不会自动显示你的微服务**。客户端必须**先发起至少一次请求**，Sentinel 才会初始化并向控制台发送心跳，控制台左侧才会出现对应的应用

:::

## Spring Boot

在微服务`pom.xml`中引入SCA的 Sentinel starter，不需要填写版本号，由SCA BOM统一管理：

```xml title="pom.xml"
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-sentinel</artifactId>
</dependency>
```

在`application.yaml`中告诉客户端控制台的地址：

```yaml title="application.yaml"
spring:
  cloud:
    sentinel:
      transport:
        dashboard: localhost:8858   # 你部署的控制台地址
        port: 8719                  # 客户端与控制台通信的本地端口，默认 8719
      eager: true                   # 启动时立即连接控制台，不必等到第一次请求
```

**`eager: true`** 是一个很实用的开关：加上它，应用一启动就会主动向控制台注册，省去了“必须先发一次请求才能看到应用”的等待。

## @SentinelResource

在方法上使用`@SentinelResource`注解，就能把该方法声明为一个资源，并指定**被限流/熔断时**和**业务抛出异常时**分别走什么逻辑

最容易混淆的是俩个兜底方法：

| 参数           | 触发时机                                 | 处理的问题           |
| -------------- | ---------------------------------------- | -------------------- |
| `blockHandler` | Sentinel规则生效，请求被限流或熔断拦截时 | 流量治理层面的“拒绝” |
| `fallback`     | 方法内部**业务代码抛出异常**时           | 业务逻辑层面的“出错” |

```java
@RestController
public class OrderController {

    @GetMapping("/order/{id}")
    @SentinelResource(
        value = "getOrder",                    // 资源名，控制台里看到的就是它
        blockHandler = "getOrderBlocked",      // 被 Sentinel 限流/熔断时调用
        fallback = "getOrderFallback"          // 业务异常时调用
    )
    public String getOrder(@PathVariable String id) {
        if ("bad".equals(id)) {
            throw new RuntimeException("模拟业务异常");
        }
        return "order:" + id;
    }

    // 兜底方法签名：原方法参数 + BlockException
    public String getOrderBlocked(String id, BlockException ex) {
        return "请求被限流，请稍后重试";
    }

    // fallback 方法签名：与原方法参数一致（可选加 Throwable）
    public String getOrderFallback(String id, Throwable t) {
        return "查询异常，返回兜底数据";
    }
}
```

**两个兜底方法的签名规则**：`blockHandler` 必须比原方法多一个 `BlockException` 参数；`fallback` 的参数列表要么与原方法完全一致，要么在末尾多一个 `Throwable`

## config

启动微服务，访问一次接口，控制台的**“簇点链路”**中就会出现`getorder`这个资源。点击右侧的**“+流控”**即可添加规则

四种最常用的规则类型：

| 规则                   | 一句话说明                                                   | 典型场景                             |
| :--------------------- | :----------------------------------------------------------- | :----------------------------------- |
| **流控规则 (Flow)**    | 限制 QPS 或并发线程数                                        | 秒杀接口防突发流量                   |
| **熔断规则 (Degrade)** | 依赖变慢或异常率升高时**自动切断调用**，过一段时间再半开恢复 | 下游接口超时，防止调用方被拖垮       |
| **热点规则 (Param)**   | 把限流粒度细化到**方法参数值**                               | 某个爆款商品 ID 被刷，只限它不限其他 |
| **系统规则 (System)**  | 按 CPU、负载、平均 RT 等**整机指标**兜底                     | 大促时保护机器不被打挂               |

建议学习顺序：先给一个接口加一条**流控规则（QPS=2）**，用浏览器快速刷新，观察请求被`blockHandler`拦截的效果；然后加一条**熔断规则（慢调用比例）**，在业务方法里`Thread.sleep(2000)`模拟慢调用，观察熔断触发后请求直接走`fallback`的过程

## rule persistent

Sentinel 控制台的配置规则**默认只存在内存中**，微服务一重启，规则全部丢失，如果你已经配置了Nacos，可以直接配合Nacos做**规则的持久化存储**

引入数据源依赖

```xml title="pom.xml"
<dependency>
    <groupId>com.alibaba.csp</groupId>
    <artifactId>sentinel-datasource-nacos</artifactId>
</dependency>
```

