# 注册中心

微服务拆分后，服务实例的**IP和端口是动态的**（扩容、缩容、重启、迁移都会变）。调用方不能把地址写死在代码

注册中心承担三件事：

| 职责         | 说明                                         |
| :----------- | :------------------------------------------- |
| **服务注册** | 服务启动时把自身地址注册到注册中心           |
| **服务发现** | 调用方通过**服务名**查询可用实例列表         |
| **健康检查** | 实例不可用时自动从列表中剔除，恢复后重新加入 |

## 核心概念

- **服务**：一个逻辑上的服务名，如 `service-user`
- **实例**：该服务的一个具体运行节点，包含 `ip`、`port`、`weight`、`healthy`、`metadata` 等

一个服务可以有多个实例，调用方拿到的是**实例列表**，再由负载均衡器选一个。

## 数据模型

```
Namespace（环境隔离，默认 public）
  └── Group（分组，默认 DEFAULT_GROUP）
        └── Service（服务名）
              └── Cluster（集群，默认 DEFAULT）
                    └── Instance（实例：ip + port + metadata）
```

| 层级          | 作用                                | 默认值          |
| :------------ | :---------------------------------- | :-------------- |
| **Namespace** | 隔离 dev / test / prod              | `public`        |
| **Group**     | 按业务或团队分组                    | `DEFAULT_GROUP` |
| **Cluster**   | 同机房/同区域分组，影响负载均衡偏好 | `DEFAULT`       |

## 客户端配置

依赖

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
```

最小配置

```yaml
spring:
  application:
    name: service-user        # 服务名，注册到 Nacos 的名字

  cloud:
    nacos:
      discovery:
        server-addr: localhost:8848
        username: nacos
        password: 你的Nacos密码
        # namespace: public       # 默认 public
        # group: DEFAULT_GROUP    # 默认 DEFAULT_GROUP
```

常用可选项

| 配置项             | 说明                       | 默认值          |
| :----------------- | :------------------------- | :-------------- |
| `namespace`        | 命名空间，环境隔离         | `public`        |
| `group`            | 分组                       | `DEFAULT_GROUP` |
| `cluster-name`     | 集群名，影响负载均衡偏好   | `DEFAULT`       |
| `ephemeral`        | 是否临时实例               | `true`          |
| `weight`           | 实例权重，影响负载均衡比例 | `1.0`           |
| `metadata`         | 自定义元数据               | 空              |
| `register-enabled` | 是否注册到 Nacos           | `true`          |

