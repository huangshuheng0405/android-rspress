# Quick Start

## What Problem It Solves

Within a single service, one `@Transactional` makes several SQL statements either commit together or roll back together. But once the application is split into services, creating an order may require:

- Inserting an order into the **order service** database
- Calling the **inventory service** to deduct stock in its database

These are two processes and two databases, and a local transaction cannot control the other side. If the order insert succeeds but the stock deduction fails, the data becomes inconsistent.

Seata's approach: bring the whole cross-service call chain into one **global transaction**. If any step fails, the branch transactions that already ran are compensated and rolled back.

## The Three Roles

| Role | Full Name | What It Is | Responsibility |
| --- | --- | --- | --- |
| **TC** | Transaction Coordinator | Standalone `seata-server`, default port `8091` | Maintains global and branch transaction state; decides global commit or rollback |
| **TM** | Transaction Manager | The service that starts the global transaction; its entry method is annotated with `@GlobalTransactional` | Begins the global transaction, requests global commit or rollback |
| **RM** | Resource Manager | Each service and database that participates in a branch transaction | Executes the local transaction, registers the branch with TC, reports the result |

The rough flow of one global transaction:

```text
TM (order-service)                  TC (seata-server)                RM (inventory-service)
     │ 1. begin global transaction ───►│                                 │
     │ ◄──────────── returns XID ──────│                                 │
     │ 2. write order locally + remote call (carrying XID) ─────────────►│
     │                                 │ ◄──── 3. register branch by XID │
     │                                 │ ──────── returns branch ID ────►│
     │                                 │ ◄──── 4. run local SQL, write undo_log, report result
     │ 5. method ends: commit on success, rollback on exception ──►│
     │                                 │ ──── 6. notify branches to commit/rollback ───►│
```

## Transaction Modes

The quick start uses Seata's default **AT mode**: it is almost non-invasive to business code. Seata records before/after images of rows (`undo_log`) around SQL execution and restores the data from those images on rollback.

| Mode | One-line Summary | When to Use |
| --- | --- | --- |
| **AT** | Default mode; records `undo_log` automatically and compensates automatically | Inserts, updates, and deletes on relational databases — most cases |
| **TCC** | Hand-write Try / Confirm / Cancel methods | Non-database resources such as Redis or external APIs |
| **SAGA** | Split a long process into local transactions, each with a compensation action | Long-running or asynchronous processes |
| **XA** | Two-phase commit based on the database XA protocol | Strong consistency requirements, with XA-capable databases |

The rest of this page covers only AT mode.

## Step 1: Start Seata Server (TC)

Start a standalone `seata-server` with Docker:

```bash
docker run -d --name seata-server \
  -p 8091:8091 \
  -e STORE_MODE=file \
  apache/seata-server:2.6.0
```

Watch the startup logs:

```bash
docker logs -f seata-server
```

:::tip

- Clients connect to port **8091** (TC serves both RPC and HTTP API on this port).
- Before 2.4, the console was on `7091`; **since 2.4 the console moved to a separate `seata-naming-server` (port 8081)**, and `seata-server` no longer uses 7091. You do not need the console for a quick local test.
- `STORE_MODE=file` is standalone file storage, enough for local development. Production usually uses `db` mode with a cluster to avoid a single point of failure.

:::

## Step 2: Create the `undo_log` Table

In AT mode, **every database that participates in a global transaction** needs an `undo_log` table (both the order database and the inventory database). For MySQL, the SQL comes from Seata's official script `script/client/at/db/mysql.sql`:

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

> If any database is missing `undo_log`, its branch cannot roll back, and the global rollback will fail.

## Step 3: Add the Dependency

Add this to the `pom.xml` of **every service that participates in the global transaction** (order service, inventory service, etc.):

```xml title="pom.xml"
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-seata</artifactId>
</dependency>
```

The version is managed by the Spring Cloud Alibaba BOM, so no explicit version is needed.

:::tip

If you manually upgrade the Seata version in your project, exclude the old `seata-spring-boot-starter` pulled in transitively by the starter and declare the new version explicitly to avoid dependency conflicts:

```xml
<dependency>
    <groupId>org.apache.seata</groupId>
    <artifactId>seata-spring-boot-starter</artifactId>
    <version>2.6.0</version>
</dependency>
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-seata</artifactId>
    <version>your-sca-version</version>
    <exclusions>
        <exclusion>
            <groupId>org.apache.seata</groupId>
            <artifactId>seata-spring-boot-starter</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

:::

## Step 4: Configure `application.yaml`

To get the flow working first, use the simplest `file` registry/config mode where the client connects directly to `8091`:

```yaml title="application.yaml"
spring:
  application:
    name: order-service          # inventory-service for the inventory service

seata:
  enabled: true
  application-id: ${spring.application.name}
  tx-service-group: my_test_tx_group   # transaction group name, choose your own

  service:
    vgroup-mapping:
      my_test_tx_group: default        # transaction group -> TC cluster name
    grouplist:
      default: 127.0.0.1:8091          # TC address, only used when registry.type=file

  registry:
    type: file
  config:
    type: file
```

What each setting means:

- `tx-service-group`: the transaction group name; choose it yourself, and it must match the key under `vgroup-mapping`.
- `vgroup-mapping.my_test_tx_group: default`: maps this transaction group to the TC cluster named `default`.
- `grouplist.default`: the actual TC address; only used when `registry.type=file`.
- `registry.type` / `config.type`: start with `file` to skip the registry and config center and get the flow working. After integrating Nacos, switch them to `nacos` and configure the address, and you no longer need `grouplist`.

## Step 5: Write the Code

### 1. Caller (order service, TM)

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

    // Entry point of the global transaction: put it on the outermost called method
    @GlobalTransactional(name = "create-order", rollbackFor = Exception.class)
    public void createOrder(Long userId, Long productId, int count) {
        Order order = new Order(userId, productId, count);
        orderMapper.insert(order);                 // Branch 1: write to the order database

        inventoryClient.deduct(productId, count); // Branch 2: deduct stock remotely

        // int i = 1 / 0; // uncomment to simulate an exception and watch the global rollback
    }
}
```

> In Seata 2.x, `@GlobalTransactional` lives in `org.apache.seata.spring.annotation.GlobalTransactional`; in 1.x it is `io.seata.spring.annotation.GlobalTransactional`. Do not import the wrong one.

### 2. Callee (inventory service, RM)

```java
@RestController
public class InventoryController {

    private final InventoryMapper inventoryMapper;

    public InventoryController(InventoryMapper inventoryMapper) {
        this.inventoryMapper = inventoryMapper;
    }

    @PostMapping("/inventory/deduct")
    public void deduct(@RequestParam Long productId, @RequestParam int count) {
        // No @GlobalTransactional needed; with an XID in the request it registers as a branch automatically
        inventoryMapper.deduct(productId, count);
    }
}
```

The downstream service does **not** need `@GlobalTransactional`: as long as the request carries the XID and its data source is proxied by Seata, the executed SQL is registered as a branch transaction automatically.

## Step 6: Verify

1. Start `seata-server`, the order service, and the inventory service.
2. **Normal call**: invoke the order API; an order row is added and stock is deducted — the global transaction commits.
3. **Simulated failure**: uncomment `int i = 1 / 0;` and call again. The API returns an error, but the new order row and the stock deduction are **both rolled back** — both sides return to their pre-call state.

## Common Pitfalls

- **Do not skip `undo_log`**: every database that participates needs the table; missing one means one branch cannot roll back.
- **Put the annotation on the entry method**: `@GlobalTransactional` must be on the outermost method invoked through the Spring proxy. Internal `this.xxx()` calls bypass the proxy, so the annotation has no effect.
- **Set `rollbackFor` for checked exceptions**: by default only `RuntimeException` and `Error` trigger rollback; for checked exceptions add `rollbackFor = Exception.class`.
- **XID must travel downstream**: OpenFeign is handled by the Spring Cloud Alibaba Seata starter, which propagates the XID automatically. If you start new threads, use a thread pool, or send MQ messages, the XID will not travel automatically — pass it manually.
- **No DDL in AT mode**: only `INSERT` / `UPDATE` / `DELETE` are supported, and hot rows are subject to global lock contention under high concurrency.
- **Do not wrap the data source twice**: the starter enables automatic data source proxying by default. Do not wrap it again with `DataSourceProxy` manually (automatic and manual proxying cannot coexist).
