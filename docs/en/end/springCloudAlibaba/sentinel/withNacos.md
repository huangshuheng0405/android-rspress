# with Nacos

Rules configured in `sentinel-dashboard` disappear after the application restarts; use `Nacos` to persist them.

## Add dependency

```xml title="pom.xml"
<dependency>
    <groupId>com.alibaba.csp</groupId>
    <artifactId>sentinel-datasource-nacos</artifactId>
</dependency>
```

The Sentinel core package is brought in by `spring-cloud-starter-alibaba-sentinel`, but this one must be added explicitly.

## Create configuration

Nacos console -> Configuration Management -> Config List -> New Config, and fill in:

- Data ID: `sentinel-order-flow-rules` (this name corresponds to the `yml` below)
- Group: `DEFAULT_GROUP` (you can pick your own)
- Config format: JSON
- Config content (flow rules, JSON array)

Here we take a flow rule as an example:

```json
[
  {
    "resource": "order:create",
    "limitApp": "default",
    "grade": 1,
    "count": 10,
    "strategy": 0,
    "controlBehavior": 0,
    "clusterMode": false
  }
]

```

- `resource`: resource name, which **must match** `@SentinelResource(value = ...)`
- `grade`: threshold type, 1 = QPS, 0 = thread count
- `count`: standalone threshold; `count=10` means 10 per second
- `strategy`: flow control mode, 0 = direct, 1 = associated, 2 = link
- `controlBehavior`: flow control effect, 0 = fast fail, 1 = Warm Up, 2 = queueing wait
- `clusterMode`: cluster mode; `false` means non-cluster mode

## application.yaml

Attach the datasource in `application.yaml`:

```yaml title="application.yaml"
spring:
  cloud:
    sentinel:
      transport:
        dashboard: 127.0.0.1:8080   # Dashboard address, used for display and real-time push
      datasource:
        ds-flow:                     # datasource name, arbitrary but must be unique
          nacos:
            server-addr: 127.0.0.1:8848
            namespace: dev          # must match the namespace in the Nacos console
            data-id: sentinel-order-flow-rules
            group-id: DEFAULT_GROUP
            data-type: json          # always json
            rule-type: flow          # flow / degrade / system / authority / param-flow
        ds-degrade:                  # for multiple rule types, attach another one with a different data-id and rule-type
          nacos:
            server-addr: 127.0.0.1:8848
            data-id: sentinel-order-degrade-rules
            group-id: DEFAULT_GROUP
            data-type: json
            rule-type: degrade

```

:::warning

If Nacos has authentication enabled, also add `username` and `password` under `nacos:`.

:::

## Notes

- Rules changed in the Dashboard are not written back to Nacos
- **The JSON must be an array** `[...]`, otherwise parsing fails or rules come back empty
- The client must start after the config is created in Nacos, otherwise the first fetch is empty
