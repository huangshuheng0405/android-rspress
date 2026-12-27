# Configuration Center

In Nacos, a configuration item is uniquely identified by three fields: Namespace -> Group -> Data ID. All three are required, and they must match what the client declares character for character.

| Level         | Purpose                                                       | Default                              |
| :------------ | :------------------------------------------------------------ | :----------------------------------- |
| **Namespace** | Environment isolation (dev / test / prod)                     | `public`                             |
| **Group**     | Grouping by application, module, or business line             | `DEFAULT_GROUP`                      |
| **Data ID**   | Configuration file name, e.g. `service-order-dev.yaml`        | No default; must be specified explicitly |

## Integration

Dependency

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
      password: your-nacos-password
```

`spring.config.import` is the only entry point

The `optional:` prefix: skip the config when it is not found instead of blocking startup
