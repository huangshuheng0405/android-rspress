---
title: DML
description: MySQL DML 数据操作语言笔记：INSERT 插入、UPDATE 更新、DELETE 删除、事务与常见坑。
---

# DML

DML 全称 **Data Manipulation Language（数据操作语言）**，用来操作表里的**数据（行）**：增、改、删。

| 语句 | 作用 | 对应操作 |
| ---- | ---- | -------- |
| `INSERT` | 插入新行 | 增 |
| `UPDATE` | 修改已有行 | 改 |
| `DELETE` | 删除已有行 | 删 |
| `SELECT` | 查询行 | 查（通常单独算 DQL，但常和 DML 一起讲） |

> 和 DDL 的区别：DDL 改**表结构**（`CREATE`/`ALTER`/`DROP`），DML 改**表里的行**。DML 在事务里可以回滚，DDL 不能。

练习用表（接 DDL 那篇的 `users`）：

```sql
CREATE TABLE users (
  id          BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  username    VARCHAR(50)     NOT NULL,
  password    VARCHAR(255)    NOT NULL,
  email       VARCHAR(100)    DEFAULT NULL,
  age         TINYINT UNSIGNED DEFAULT NULL,
  status      TINYINT         NOT NULL DEFAULT 1,
  created_at  DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at  DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uk_username (username)
);
```

---

## 1. INSERT 插入

### 单行插入

```sql
-- 指定列名（推荐）：列顺序随便写，没写的列走默认值
INSERT INTO users (username, password, email, age)
VALUES ('alice', 'hashed_pwd', 'alice@example.com', 18);

-- 不写列名：必须按建表顺序给所有列，没值的写 NULL / DEFAULT，id 自增写 NULL
INSERT INTO users VALUES (NULL, 'bob', 'hashed_pwd', 'bob@example.com', 20, 1, NOW(), NOW());
```

> **永远推荐写列名**：表结构加列、调整列顺序后，不写列名的 SQL 会直接报错或把值插错位置。

### 多行插入（批量）

```sql
INSERT INTO users (username, password, age) VALUES
  ('carol', 'pwd1', 22),
  ('dave',  'pwd2', 25),
  ('eve',   'pwd3', 19);
```

> 一条 `INSERT` 插多行比循环执行多条 `INSERT` 快得多（只走一次网络、一次解析）。批量太大时分批，每批几百到一千行。

### 插入查询结果

```sql
-- 把另一张表查出来的数据插进来（列数、类型要对应）
INSERT INTO users_bak (username, email)
SELECT username, email FROM users WHERE status = 1;
```

### 插入时处理冲突

```sql
-- 1. 主键/唯一键冲突就忽略这条（不报错，返回 warning）
INSERT IGNORE INTO users (username, password) VALUES ('alice', 'pwd');

-- 2. 冲突就更新指定列（常用！前提：冲突列上必须有唯一索引/主键）
INSERT INTO users (username, password, age)
VALUES ('alice', 'new_pwd', 19)
ON DUPLICATE KEY UPDATE password = VALUES(password), age = VALUES(age);

-- MySQL 8.0.20+ 推荐写法（VALUES() 函数已被标记弃用），用别名
INSERT INTO users (username, password, age)
VALUES ('alice', 'new_pwd', 19) AS new
ON DUPLICATE KEY UPDATE password = new.password, age = new.age;

-- 3. REPLACE：冲突就先删旧行再插新行（注意：没写的列会被重置成默认值/ NULL）
REPLACE INTO users (id, username, password) VALUES (1, 'alice', 'pwd2');
```

> `INSERT IGNORE` 和 `ON DUPLICATE KEY UPDATE` 都靠**唯一索引/主键**判断冲突，没有唯一索引就不会触发。

### 几个细节

- **自增 ID**：插入成功后可以用 `SELECT LAST_INSERT_ID();` 拿本次自增生成的 id（同一连接内有效）；批量插入只返回第一行的 id。
- **默认值**：不写该列、或写 `DEFAULT`，就会用 `DEFAULT` 定义的值。
- **没默认值且 `NOT NULL`** 的列不写会报错：`Field 'xxx' doesn't have a default value`。
- 想显式插入 id（比如数据迁移）可以写，但别和现有 id 撞；之后自增序号可能对不上。

---

## 2. UPDATE 更新

### 基本语法

```sql
-- 改一列
UPDATE users SET status = 0 WHERE id = 1;

-- 改多列（逗号分隔，= 是赋值不是比较）
UPDATE users SET email = 'new@example.com', age = 21 WHERE username = 'alice';

-- 在原有值基础上算
UPDATE users SET age = age + 1 WHERE username = 'bob';
```

> **WHERE 是关键**：不写 `WHERE` 会更新**整张表的所有行**，线上这基本属于事故。改数据前先 `SELECT` 同样的 `WHERE` 条件确认影响范围。

### 配合 LIMIT / ORDER BY

```sql
-- 只改按条件排好序的前 10 条
UPDATE users SET status = 0 WHERE status = 1 ORDER BY created_at ASC LIMIT 10;
```

> 大批量更新建议分批（每批 `LIMIT 1000` 循环），避免长事务锁表、主从延迟。

### 使用 CASE 批量改不同值

```sql
UPDATE users
SET status = CASE id
  WHEN 1 THEN 0
  WHEN 2 THEN 2
  ELSE status
END
WHERE id IN (1, 2);
```

### 连表更新

```sql
-- 把 orders 表里每个用户的消费总额写到用户表（假设 users 有 total_amount 列）
UPDATE users u
JOIN (
  SELECT user_id, SUM(amount) AS total
  FROM orders
  GROUP BY user_id
) o ON o.user_id = u.id
SET u.total_amount = o.total;
```

> `UPDATE ... JOIN` 要小心写 `ON` 条件，条件写漏一样会更新大片行。

### 更新时的注意点

- `updated_at` 建表时写了 `ON UPDATE CURRENT_TIMESTAMP` 会自动更新，没写就要自己 `SET updated_at = NOW()`。
- 值没变化时（新旧值一样）MySQL 默认「匹配行数 > 修改行数」，影响行数可能为 0，这不是失败。
- 想"先看再改"，用事务：`BEGIN; UPDATE ...; SELECT ...;` 确认无误 `COMMIT;`，不对就 `ROLLBACK;`。

---

## 3. DELETE 删除

### 基本语法

```sql
DELETE FROM users WHERE id = 1;
DELETE FROM users WHERE status = 0;
DELETE FROM users WHERE created_at < '2024-01-01';
```

### 配合 ORDER BY / LIMIT

```sql
DELETE FROM users WHERE status = 0 ORDER BY created_at LIMIT 100;
```

### 连表删除

```sql
-- 删除没有订单的用户（注意别名写在 DELETE 后面）
DELETE u
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.id IS NULL;
```

### 物理删除 vs 逻辑删除

| | 物理删除（`DELETE`） | 逻辑删除（`UPDATE status = 0`） |
| --- | --- | --- |
| 数据还在吗 | 没了，难恢复 | 还在，只是标记 |
| 查询要改吗 | 不用 | 每次查询都要过滤 `deleted = 0` |
| 外键/审计 | 关联数据容易断 | 保留历史，方便追溯 |
| 唯一约束 | 删了可复用 | 唯一索引要考虑已删除记录冲突 |

> 业务数据一般用**逻辑删除**（加 `deleted` 字段或 `status`）；日志、测试数据用物理删除。`TRUNCATE` 是清空整表的 DDL，别和 `DELETE` 混用（详见 [DDL](./ddl.md) 的对比表）。

---

## 4. 多条 DML 与事务

MySQL 默认开启自动提交（`autocommit = 1`）：**每条 DML 语句执行完就立即生效**。

想让多条语句"要么全成功、要么全撤销"，就要显式开事务：

```sql
BEGIN;  -- 或 START TRANSACTION

-- 扣库存
UPDATE products SET stock = stock - 1 WHERE id = 100 AND stock > 0;
-- 记订单
INSERT INTO orders (user_id, product_id, amount) VALUES (1, 100, 99.00);

-- 检查上面结果都符合预期后再提交，否则 ROLLBACK
COMMIT;
-- ROLLBACK;
```

- `BEGIN` 后，要么 `COMMIT` 提交，要么 `ROLLBACK` 撤销；断开连接默认会回滚未提交事务。
- 事务里的 DML 建议**尽快提交**，别在事务中间等用户输入或调远程接口，否则会长时间锁行。
- 存储引擎必须是 InnoDB（MyISAM 不支持事务）。

---

## 常见坑

**1. `UPDATE` / `DELETE` 忘了写 `WHERE`** → 全表被改/被删。先 `SELECT` 确认范围；MySQL 客户端可开 `--safe-updates`（要求走索引且带 `LIMIT`），线上可对不安全的更新做拦截/审批。

**2. 用 `=NULL` 而不是 `IS NULL`**：

```sql
DELETE FROM users WHERE email = NULL;   -- 永远删不到任何行（NULL 比较结果是 UNKNOWN）
DELETE FROM users WHERE email IS NULL;  -- 正确
```

**3. 不确定值是否变 NULL**：`UPDATE users SET deleted = 1 WHERE deleted != 1;` 对 `deleted IS NULL` 的行**不生效**，要写 `WHERE deleted != 1 OR deleted IS NULL`。

**4. 用了 `LIMIT` 的 `UPDATE`/`DELETE` 可重复执行但结果不确定**：没 `ORDER BY` 时前 N 条是随机的；按条件分批删一定写清楚 `ORDER BY`。

**5. `UPDATE` 的子查询里又查同一张表**：`You can't specify target table 'users' for update in FROM clause`（错误 1093）。

```sql
-- 错误写法
UPDATE users SET status = 0 WHERE id IN (SELECT id FROM users WHERE age < 18);
-- 正确：包一层派生表
UPDATE users SET status = 0 WHERE id IN (SELECT id FROM (SELECT id FROM users WHERE age < 18) t);
```

**6. `REPLACE INTO` 不是 `UPDATE`**：它是"删旧行 + 插新行"，**没写的列会丢掉原值**变成默认值，自增 ID 也可能变；有外键引用时删旧行会触发约束错误。用 `ON DUPLICATE KEY UPDATE` 更稳妥。

**7. `DELETE` 删不了、`TRUNCATE` 失败**：有外键被引用，先删子表数据，或者用 `SET FOREIGN_KEY_CHECKS = 0;` 临时关检查（**生产慎用**，属于双刃剑）。

**8. 字符串拼接 SQL 导致注入**：

```js
// 千万别这样
const sql = `SELECT * FROM users WHERE username = '${name}'`;
// 用参数化查询（占位符）
await db.query('SELECT * FROM users WHERE username = ?', [name]);
```

**9. `INSERT IGNORE` 吞掉真正的错误**：除了重复键，像非空约束、类型错误也会被降级成 warning 放过；只用来做"重复就跳过"时可以，但别拿它掩盖问题。

**10. 大批量 `UPDATE`/`DELETE` 卡死线上**：单条改几百万行会形成大事务、锁很多行、产生大量 binlog。分批操作（`LIMIT` 循环）、低峰执行，必要时用主从延迟监控兜底。

**11. 忘记 `COMMIT`**：开了事务（或用了客户端如 DBeaver 的非自动提交模式）后改完数据窗口一关，数据丢了。注意客户端自己的提交模式。

**12. 改完马上查对不上**：事务隔离级别（默认 RR）下自己的事务里能看到改动，别的连接要等 `COMMIT` 才看得到。

---

## 与 DDL 的配合（速记）

| 你想做 | 用 | 例子 |
| ------ | -- | ---- |
| 插入数据 | `INSERT` | `INSERT INTO t (a,b) VALUES (1,2)` |
| 改数据 | `UPDATE` | `UPDATE t SET a = 3 WHERE id = 1` |
| 删部分数据 | `DELETE` | `DELETE FROM t WHERE id = 1` |
| 清空整表 | `TRUNCATE`（DDL） | `TRUNCATE TABLE logs` |
| 删表结构 | `DROP TABLE`（DDL） | `DROP TABLE IF EXISTS t` |
| 改表结构 | `ALTER TABLE`（DDL） | `ALTER TABLE t ADD COLUMN c INT` |
