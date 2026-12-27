# with Nacos

在`sentinel-dashboard`上配置的规则，应用重启后会消失，配合`Nacos`可以做持久化

## 添加依赖

```xml title="pom.xml"
<dependency>
    <groupId>com.alibaba.csp</groupId>
    <artifactId>sentinel-datasource-nacos</artifactId>
</dependency>
```

sentinel核心包由`spring-cloud-starter-alibaba-sentinel`带进来，但是这个要显式引入

## 新建配置

Nacos控制台 -> 配置管理 -> 配置列表 -> 新建配置，填写：

- Data ID：`sentinel-order-flow-rules`（这里的名称和后面的`yml`对应）
- Group：`DEFAULT_GROUP`（也是自己取即可）
- 配置格式：JSON
- 配置内容（流控规则，JSON数组）

这里先以流控规则为例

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

- `resource`：资源名，必须和`@SentinelResource(value = ...)`**必须一致**
- `grade`：阈值类型，1=QPS、0=线程数
- `count`：单机阈值，`count=10`表示每秒10次
- `strategy`：流控模式，0=直接、1=关联、2=链路
- `controlBehavior`：流控效果，0=快速失败、1=Warn Up、2=排队等待
- `clusterMode`：集群模式，`false`表示不是集群模式

## application.yaml

在`application.yaml`挂数据源

```yaml title="application.yaml"
spring:
  cloud:
    sentinel:
      transport:
        dashboard: 127.0.0.1:8080   # Dashboard 地址，用于展示和实时推送
      datasource:
        ds-flow:                     # 数据源名字，随便起，唯一即可
          nacos:
            server-addr: 127.0.0.1:8848
            namespace: dev          # 命名空间与 Nacos 控制台一致
            data-id: sentinel-order-flow-rules
            group-id: DEFAULT_GROUP
            data-type: json          # 固定 json
            rule-type: flow          # flow / degrade / system / authority / param-flow
        ds-degrade:                  # 多条规则就再挂一个，换 data-id 和 rule-type
          nacos:
            server-addr: 127.0.0.1:8848
            data-id: sentinel-order-degrade-rules
            group-id: DEFAULT_GROUP
            data-type: json
            rule-type: degrade

```

:::warning

Nacos如果开了鉴权，还要在`nacos:`下补充`username`和`password`

:::

## 注意

- Dashboard改的规则不会进Nacos
- **JSON必须是数组**`[...]`，否则会解析失败或规则为空
- 客户端必须要在Nacos建好配置再启动，否则首次拉取为空
- 