# 快速开始

## 它解决什么问题

单个服务里，一个 `@Transactional` 就能保证几条 SQL 要么一起成功、要么一起回滚。但服务拆分后，一次下单可能要：

- 在**订单服务**的数据库里插入一条订单
- 调用**库存服务**，在它的数据库里扣减库存

这是两个进程、两个数据库，本地事务管不到对方。如果订单写入成功、扣库存失败，数据就不一致了。

Seata 的思路是：把这一整条跨服务的调用链纳入一个**全局事务**，任何一步失败，已经执行过的分支事务都会被补偿撤销。

## 三个角色

| 角色 | 全称 | 对应什么 | 职责 |
| --- | --- | --- | --- |
| **TC** | Transaction Coordinator（事务协调者） | 独立部署的 `seata-server`，默认端口 `8091` | 维护全局事务和分支事务的状态，决定全局提交还是回滚 |
| **TM** | Transaction Manager（事务管理器） | 发起全局事务的服务，入口方法上加 `@GlobalTransactional` | 开启全局事务、发起全局提交或回滚 |
| **RM** | Resource Manager（资源管理器） | 每个参与分支事务的服务及其数据库 | 执行本地事务、向 TC 注册分支、汇报执行结果 |

一次全局事务的大致流程：

```text
TM（订单服务）                      TC（seata-server）                RM（库存服务）
     │ 1. 开启全局事务 ───────────────►│                                 │
     │ ◄──────────── 返回 XID ─────────│                                 │
     │ 2. 本地写订单 + 远程调用（携带 XID）──────────────────────────────►│
     │                                 │ ◄──── 3. 按 XID 注册分支事务 ──│
     │                                 │ ──────── 返回分支 ID ──────────►│
     │                                 │ ◄──── 4. 执行本地 SQL，记录 undo_log，汇报结果
     │ 5. 方法结束：正常则全局提交，异常则全局回滚 ──►│
     │                                 │ ──── 6. 通知各分支提交/回滚 ───►│
```

## 事务模式

快速开始使用 Seata 默认的 **AT 模式**：对业务代码基本无侵入，执行 SQL 前后由 Seata 自动记录数据前后镜像（`undo_log`），回滚时用镜像恢复数据。

| 模式 | 一句话理解 | 适用场景 |
| --- | --- | --- |
| **AT** | 默认模式，自动记录 `undo_log` 并自动补偿 | 关系型数据库的增删改，绝大多数场景 |
| **TCC** | 手写 Try / Confirm / Cancel 三个方法 | 非数据库资源（Redis、外部接口等） |
| **SAGA** | 长流程拆成多个本地事务，每个都写补偿逻辑 | 长流程、异步场景 |
| **XA** | 基于数据库 XA 协议的两阶段提交 | 对强一致要求高、数据库支持 XA |

下面只讲 AT 模式的快速上手。

## 第一步：启动 Seata Server（TC）

用 Docker 启动一个单机的 `seata-server`：

```bash
docker run -d --name seata-server \
  -p 8091:8091 \
  -e STORE_MODE=file \
  apache/seata-server:2.6.0
```

查看启动日志：

```bash
docker logs -f seata-server
```

:::tip

- 客户端连的是 **8091** 端口（TC 的 RPC 与 HTTP API 都走这个端口）。
- 2.4 之前的版本控制台在 `7091`；**2.4 起控制台拆到了独立的 `seata-naming-server`（端口 8081）**，`seata-server` 不再使用 7091。快速验证用不到控制台。
- `STORE_MODE=file` 是单机文件存储，本地开发够用；生产一般用 `db` 模式并部署集群，避免单点。

:::

## 第二步：业务库建 `undo_log` 表

AT 模式下，**每个参与全局事务的数据库**都要建 `undo_log` 表（订单库、库存库都要）。以 MySQL 为例，SQL 来自 Seata 官方脚本 `script/client/at/db/mysql.sql`：

```sql
CREATE TABLE IF NOT EXISTS `undo_log`
(
    `branch_id`     BIGINT       NOT NULL COMMENT 'branch transaction id',
    `xid`           VARCHAR(128) NOT NULL COMMENT 'global transaction id',
    `context`       VARCHAR(128) NOT NULL COMMENT 'undo_log context,such as serialization',
    `rollback_info` LONGBLOB     NOT NULL COMMENT 'rollback info',
    `log_status`    INT(11)      NOT NULL COMMENT '0:normal status,1:defense status',
    `log_created`   DATETIME(6)  NOT NULL COMMENT 'create datetime',
    `log_modified`  DATETIME(6)  NOT NULL COMMENT 'modify datetime',
    UNIQUE KEY `ux_undo_log` (`xid`, `branch_id`)
) ENGINE = InnoDB
  AUTO_INCREMENT = 1
  DEFAULT CHARSET = utf8mb4 COMMENT ='AT transaction mode undo table';

ALTER TABLE `undo_log` ADD INDEX `ix_log_created` (`log_created`);
```

> 漏建任何一个库的 `undo_log`，对应分支就无法回滚，全局事务会回滚失败。

## 第三步：引入依赖

在**所有参与全局事务的服务**（订单服务、库存服务等）的 `pom.xml` 中引入：

```xml title="pom.xml"
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-seata</artifactId>
</dependency>
```

版本由 Spring Cloud Alibaba BOM 管理，不需要手写版本号。

:::tip

如果项目里手动升级了 Seata 版本，推荐排除 Starter 传递引入的旧版 `seata-spring-boot-starter`，显式声明新版本，避免依赖冲突：

```xml
<dependency>
    <groupId>org.apache.seata</groupId>
    <artifactId>seata-spring-boot-starter</artifactId>
    <version>2.6.0</version>
</dependency>
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-seata</artifactId>
    <version>你的 SCA 版本</version>
    <exclusions>
        <exclusion>
            <groupId>org.apache.seata</groupId>
            <artifactId>seata-spring-boot-starter</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

:::

## 第四步：配置 `application.yaml`

为了先跑通流程，用最简的 `file` 注册中心 / 配置中心模式，客户端直接连 `8091`：

```yaml title="application.yaml"
spring:
  application:
    name: order-service          # 库存服务改成 inventory-service

seata:
  enabled: true
  application-id: ${spring.application.name}
  tx-service-group: my_test_tx_group   # 事务分组名，自己起

  service:
    vgroup-mapping:
      my_test_tx_group: default        # 事务分组 -> TC 集群名
    grouplist:
      default: 127.0.0.1:8091          # TC 地址，仅 registry.type=file 时生效

  registry:
    type: file
  config:
    type: file
```

几个配置项的含义：

- `tx-service-group`：事务分组，名字自定，必须和 `vgroup-mapping` 里的 key 对得上。
- `vgroup-mapping.my_test_tx_group: default`：这个事务分组映射到名为 `default` 的 TC 集群。
- `grouplist.default`：TC 的真实地址，只有 `registry.type=file` 时使用。
- `registry.type` / `config.type`：先用 `file` 跳过注册中心和配置中心，把流程跑通；接入 Nacos 后改成 `nacos` 并配置地址，就不用再写 `grouplist` 了。

## 第五步：写代码

### 1. 调用方（订单服务，TM）

```java
@FeignClient(name = "inventory-service")
public interface InventoryClient {

    @PostMapping("/inventory/deduct")
    void deduct(@RequestParam("productId") Long productId, @RequestParam("count") int count);
}
```

```java
import org.apache.seata.spring.annotation.GlobalTransactional;

@Service
public class OrderService {

    private final OrderMapper orderMapper;
    private final InventoryClient inventoryClient;

    public OrderService(OrderMapper orderMapper, InventoryClient inventoryClient) {
        this.orderMapper = orderMapper;
        this.inventoryClient = inventoryClient;
    }

    // 全局事务入口：加在最外层被调用的方法上
    @GlobalTransactional(name = "create-order", rollbackFor = Exception.class)
    public void createOrder(Long userId, Long productId, int count) {
        Order order = new Order(userId, productId, count);
        orderMapper.insert(order);                 // 分支 1：订单库写入

        inventoryClient.deduct(productId, count); // 分支 2：远程扣库存

        // int i = 1 / 0; // 取消注释可模拟异常，观察全局回滚
    }
}
```

> `@GlobalTransactional` 在 Seata 2.x 的包名是 `org.apache.seata.spring.annotation.GlobalTransactional`；1.x 是 `io.seata.spring.annotation.GlobalTransactional`，注意别导错。

### 2. 被调用方（库存服务，RM）

```java
@RestController
public class InventoryController {

    private final InventoryMapper inventoryMapper;

    public InventoryController(InventoryMapper inventoryMapper) {
        this.inventoryMapper = inventoryMapper;
    }

    @PostMapping("/inventory/deduct")
    public void deduct(@RequestParam Long productId, @RequestParam int count) {
        // 不需要加 @GlobalTransactional，带着 XID 进来就会自动注册成分支事务
        inventoryMapper.deduct(productId, count);
    }
}
```

下游服务**不需要** `@GlobalTransactional`：只要请求里带着 XID，且数据源被 Seata 代理，执行的 SQL 就会自动注册为分支事务。

## 第六步：验证

1. 启动 `seata-server`、订单服务、库存服务。
2. **正常调用**：调用下单接口，订单表新增记录、库存被扣减，全局提交成功。
3. **模拟异常**：取消 `int i = 1 / 0;` 的注释再调用一次，接口报错，但订单记录和库存扣减**都被撤销**，两边数据回到调用前。

## 常见坑

- **`undo_log` 表不能漏**：每个参与全局事务的库都要建，少一个库就少一个能回滚的分支。
- **注解加在入口方法**：`@GlobalTransactional` 要加在最外层被 Spring 代理调用的方法上；同类内部 `this.xxx()` 调用不经过代理，注解不会生效。
- **受检异常要写 `rollbackFor`**：默认只对 `RuntimeException` 和 `Error` 回滚，抛出受检异常需要 `rollbackFor = Exception.class`。
- **XID 要能传下去**：OpenFeign 由 Spring Cloud Alibaba Seata Starter 自动透传 XID；如果自己开了新线程、用了线程池、发 MQ 消息，XID 不会自动带过去，需要手动传递。
- **AT 模式不支持 DDL**：只支持 `INSERT` / `UPDATE` / `DELETE`，而且热点行会有全局锁竞争，并发高时要留意。
- **数据源自动代理不要重复包**：Starter 默认开启数据源自动代理，不要再手动包一层 `DataSourceProxy`（自动和手动代理不能并存）。
