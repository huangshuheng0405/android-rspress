# 介绍

关键的几个参数：

| 配置项                     | 说明                                                       | 默认值   |
| -------------------------- | ---------------------------------------------------------- | -------- |
| `nacos.standalone`         | 单机模式启动，本地开发必选，否则会尝试集群模式导致启动失败 | `false`  |
| `nacos.server.main.port`   | Server主端口（API端口）                                    | `8848`   |
| `nacos.server.contextPath` | HTTP上下文路径                                             | `/nacos` |

> 在Docker中，通常通过`-e MODE=standalone`来启用单机模式

## 鉴权

Nacos 3.3.x默认开启了**客户端API鉴权**

| 配置项 (环境变量)                                            | 说明                                                         | 3.3 默认值 |
| :----------------------------------------------------------- | :----------------------------------------------------------- | :--------- |
| `nacos.core.auth.enabled` (`NACOS_AUTH_ENABLE`)              | **Client API 鉴权总开关**，覆盖 SDK、HTTP API 和 gRPC 请求。 | **`true`** |
| `nacos.core.auth.console.enabled` (`NACOS_AUTH_CONSOLE_ENABLE`) | 控制台登录鉴权开关。                                         | `true`     |
| `nacos.core.auth.admin.enabled` (`NACOS_AUTH_ADMIN_ENABLE`)  | Admin API 鉴权开关。                                         | `true`     |
| `nacos.core.auth.server.identity.key` (`NACOS_AUTH_IDENTITY_KEY`) | 节点间通信身份 key，**开启 Client 鉴权时必须非空**。         | 空         |
| `nacos.core.auth.server.identity.value` (`NACOS_AUTH_IDENTITY_VALUE`) | 节点间通信身份 value，**开启 Client 鉴权时必须非空**。       | 空         |
| `nacos.plugin.auth.nacos.token.secret.key` (`NACOS_AUTH_TOKEN`) | Token 签名密钥，敏感信息。                                   | 空         |

数据源配置（可选）

默认单机模式使用内嵌Derby数据库。如需连接外部MySQL，需配置`nacos.plugin.datasourece-dialect.type=mysql`以及响应的URL、用户名和密码

## Spring Cloud Alibaba

Spring Boot应用需要通过`application.yaml`来配置与Nacos的连接

### 依赖引入

```xml
<!-- 配置中心 -->
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
</dependency>
<!-- 注册中心（服务发现） -->
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
```

Spring Cloud Alibaba 2025.x版本**强制使用**`spring.config.import`来导入Nacos的配置（旧的方式已废弃）

```yaml
spring:
  application:
    name: service-order # 你的服务名
  config:
    import:
      # 推荐加上 optional:，避免因配置不存在而启动失败
      - optional:nacos:${spring.application.name}.yaml
      # 也可以导入共享配置
      - optional:nacos:common.yaml

  cloud:
    nacos:
      # 通用 Nacos 地址（如果 config 和 discovery 地址相同，可以只写这里）
      server-addr: localhost:8848
      
      config:
        # 配置中心专用设置
        file-extension: yaml # 默认是 properties，如果你用 yaml 需显式指定
        # group: DEFAULT_GROUP # 默认分组
        # namespace: public # 默认命名空间
      
      discovery:
        # 注册中心专用设置（地址可继承通用的 server-addr）
        # group: DEFAULT_GROUP
        # namespace: public
```

关键点说明：

- `spring..config.import`：这是加载Nacos配置的**唯一入口**。`optional:`前缀告诉Spring如果找不到配置就跳过，不报错
- **`group` 和 `namespace`**：默认分别是 `DEFAULT_GROUP` 和 `public`。如果你的配置不在默认位置，需要在这里显式指定，且必须与 Nacos 控制台中的设置完全一致。

### 鉴权配置

当Nacos Server开启鉴权时，客户端必须在`application,yaml`中提供有效的用户名和密码

```yaml
spring:
  cloud:
    nacos:
      # 方式一：通用配置（推荐，对 config 和 discovery 都生效）
      username: nacos
      password: 你的有效密码
      
      config:
        # 方式二：为配置中心单独指定（优先级更高）
        # username: nacos
        # password: 你的有效密码
      
      discovery:
        # 方式三：为注册中心单独指定
        # username: nacos
        # password: 你的有效密码
```

:::tip

Nacos 2.4.0+已不再内置`nacos/nacos`默认密码。你需要确保`password`填写的是在Nacos控制台实际初始化或设置过的有效密码，否则会403

:::