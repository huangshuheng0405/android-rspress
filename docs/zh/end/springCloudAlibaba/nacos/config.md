# 配置中心

Nacos中一个配置项由Namespace -> Group -> Data ID三个字段共同标识，三者缺一不可，且必须与客户端声明逐字符匹配

| 层级          | 作用                                    | 默认值             |
| :------------ | :-------------------------------------- | :----------------- |
| **Namespace** | 环境隔离（dev / test / prod）           | `public`           |
| **Group**     | 分组，按应用、模块或业务线划分          | `DEFAULT_GROUP`    |
| **Data ID**   | 配置文件名，如 `service-order-dev.yaml` | 无默认，需显式指定 |

## 接入方式

依赖

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
</dependency>
```

```yaml
spring:
  application:
    name: service-order

  config:
    import:
      - optional:nacos:${spring.application.name}.yaml
      - optional:nacos:common.yaml

  cloud:
    nacos:
      server-addr: localhost:8848
      username: nacos
      password: 你的Nacos密码
```

`spring.config.import`是唯一入口

`optional:`前缀：找不到配置时跳过而不阻断启动