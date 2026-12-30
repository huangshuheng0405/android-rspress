---
title: DDL
description: MySQL DDL 数据定义语言笔记：建库建表、数据类型、约束、改表、删表与索引。
---

# DDL

DDL 全称 **Data Definition Language（数据定义语言）**，用来定义和修改**数据库里的结构**：库、表、列、约束、索引、视图。

SQL 按用途分四类，先分清：

| 分类 | 作用 | 常见语句 |
| ---- | ---- | -------- |
| DDL | 定义结构 | `CREATE` `ALTER` `DROP` `TRUNCATE` `RENAME` |
| DML | 操作数据 | `INSERT` `UPDATE` `DELETE` |
| DQL | 查询数据 | `SELECT` |
| DCL | 权限控制 | `GRANT` `REVOKE` |

> 最关键的区别：**DDL 改的是表结构，DML 改的是表里的行**。很多时候纠结 "删表用 `DELETE` 还是 `TRUNCATE`"，本质就是分不清这两类。

---

## 1. 库操作

```sql
-- 创建数据库，显式指定字符集（MySQL 8 默认 utf8mb4，可以不写）
CREATE DATABASE IF NOT EXISTS mydb
  DEFAULT CHARACTER SET utf8mb4
  DEFAULT COLLATE utf8mb4_0900_ai_ci;

-- 查看所有库 / 当前库 / 建库语句
SHOW DATABASES;
SELECT DATABASE();
SHOW CREATE DATABASE mydb;

-- 使用库
USE mydb;

-- 修改字符集
ALTER DATABASE mydb CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- 删除库（库里的所有表一起没了，不可恢复）
DROP DATABASE IF EXISTS mydb;
```

> 字符集用 `utf8mb4`，它能存 emoji；老写法 `utf8` 其实是 `utf8mb3`，存 4 字节字符会报错。

---

## 2. 数据类型

建表时每一列都要选一个类型，选错类型比写错 SQL 更麻烦（后期改类型可能锁表）。

### 数值

| 类型 | 说明 | 场景 |
| ---- | ---- | ---- |
| `TINYINT` | 1 字节，-128 ~ 127 | 状态、年龄、布尔（0/1） |
| `INT` | 4 字节 | 自增主键、计数 |
| `BIGINT` | 8 字节 | 雪花 ID、超大数量 |
| `DECIMAL(M,D)` | 精确小数，`M` 总位数、`D` 小数位 | **金额（必用）** |
| `FLOAT` / `DOUBLE` | 浮点近似值 | 坐标等科学计算，**不要存金额** |

> `DECIMAL(10,2)` 表示最大 8 位整数 + 2 位小数。`FLOAT`/`DOUBLE` 存 `0.1` 会有精度误差。

### 字符串

| 类型 | 说明 | 场景 |
| ---- | ---- | ---- |
| `CHAR(n)` | 定长，最多 255 字符 | 手机号、身份证号、MD5 等定长编码 |
| `VARCHAR(n)` | 变长，最多 65535 字节 | 姓名、地址、标题 |
| `TEXT` | 长文本 | 文章正文、备注 |
| `JSON` | JSON 文档，可用 `->>` 查询字段 | 扩展属性 |

> `VARCHAR(100)` 里的 100 是**字符数**不是字节数，但整行所有 varchar 的字节数总和不能超过 65535。

### 时间

| 类型 | 范围 | 说明 |
| ---- | ---- | ---- |
| `DATE` | 1000-01-01 ~ 9999-12-31 | 只要日期 |
| `DATETIME` | 1000-01-01 ~ 9999-12-31 | 日期时间，存的就是写的值，不随会话时区变 |
| `TIMESTAMP` | 1970-01-01 ~ 2038-01-19 | 带时区转换，**有 2038 年上限** |
| `TIME` | -838:59:59 ~ 838:59:59 | 时间段 |

> 一般业务用 `DATETIME` 更省心；`TIMESTAMP` 适合 `created_at`/`updated_at`，配合 `DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` 自动维护。

---

## 3. 建表

```sql
CREATE TABLE IF NOT EXISTS users (
  id          BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
  username    VARCHAR(50)     NOT NULL COMMENT '用户名',
  password    VARCHAR(255)    NOT NULL COMMENT '加密后的密码',
  email       VARCHAR(100)    DEFAULT NULL COMMENT '邮箱',
  age         TINYINT UNSIGNED DEFAULT NULL COMMENT '年龄',
  status      TINYINT         NOT NULL DEFAULT 1 COMMENT '1正常 0禁用',
  created_at  DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  updated_at  DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP
                              ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (id),
  UNIQUE KEY uk_username (username),
  KEY idx_email (email)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='用户表';
```

拆开看：

| 部分 | 含义 |
| ---- | ---- |
| `id BIGINT UNSIGNED AUTO_INCREMENT` | 自增无符号大整数，不自增溢出时通常比 INT 更耐用 |
| `NOT NULL` | 不允许为 NULL；**能用 NOT NULL 就 NOT NULL + 默认值** |
| `DEFAULT ...` | 不传值时的默认值 |
| `COMMENT '...'` | 字段注释，建表时写清楚，后面看表结构不用猜 |
| `PRIMARY KEY (id)` | 主键：唯一且非空，InnoDB 按主键组织数据 |
| `UNIQUE KEY uk_username (username)` | 唯一索引，同时起约束作用（`uk_` 前缀是命名习惯） |
| `KEY idx_email (email)` | 普通索引（`idx_`），只为加速查询 |
| `ENGINE=InnoDB` | 存储引擎，InnoDB 支持事务，MySQL 5.5 后默认 |
| `DEFAULT CHARSET=utf8mb4` | 表默认字符集 |

### 常用约束

| 约束 | 作用 | 例子 |
| ---- | ---- | ---- |
| `PRIMARY KEY` | 主键，唯一 + 非空，一张表一个 | `PRIMARY KEY (id)` |
| `NOT NULL` | 不能为空 | `username VARCHAR(50) NOT NULL` |
| `UNIQUE` | 唯一，允许多个 NULL | `UNIQUE KEY uk_email (email)` |
| `DEFAULT` | 默认值 | `status TINYINT DEFAULT 1` |
| `AUTO_INCREMENT` | 自增，必须索引，通常做主键 | `id BIGINT AUTO_INCREMENT` |
| `CHECK` | 条件检查（MySQL 8.0.16+ 才真正生效） | `CHECK (age >= 0 AND age <= 150)` |
| `FOREIGN KEY` | 外键，关联另一张表 | `FOREIGN KEY (dept_id) REFERENCES dept(id)` |

外键示例（子表引用父表）：

```sql
CREATE TABLE orders (
  id        BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  user_id   BIGINT UNSIGNED NOT NULL,
  amount    DECIMAL(10,2)   NOT NULL,
  PRIMARY KEY (id),
  KEY idx_user_id (user_id),
  CONSTRAINT fk_orders_user FOREIGN KEY (user_id)
    REFERENCES users (id)
    ON DELETE CASCADE     -- 父记录删除时子记录一起删
    ON UPDATE CASCADE
);
```

> `ON DELETE` 常用值：`RESTRICT`/`NO ACTION`（默认，有引用就不让删）、`CASCADE`（跟着删）、`SET NULL`（置空）。
> 互联网项目里外键用不用有争议（逻辑外键 vs 物理外键），学习阶段先理解语法，生产上很多团队选择应用层保证。

---

## 4. 改表 ALTER

```sql
-- 加列
ALTER TABLE users ADD COLUMN phone VARCHAR(20) DEFAULT NULL COMMENT '手机号' AFTER email;
ALTER TABLE users ADD COLUMN (nickname VARCHAR(50), avatar VARCHAR(255));  -- 一次加多列

-- 改列类型 / 约束（保持列名）
ALTER TABLE users MODIFY COLUMN username VARCHAR(80) NOT NULL COMMENT '用户名';

-- 改列名 + 类型（重命名用 CHANGE）
ALTER TABLE users CHANGE COLUMN nickname nick VARCHAR(50);

-- 删列
ALTER TABLE users DROP COLUMN avatar;

-- 重命名表
ALTER TABLE users RENAME TO sys_user;

-- 加 / 删索引
ALTER TABLE users ADD UNIQUE KEY uk_phone (phone);
ALTER TABLE users ADD INDEX idx_status_created (status, created_at);
ALTER TABLE users DROP INDEX idx_email;

-- 加 / 删外键
ALTER TABLE orders ADD CONSTRAINT fk_orders_user FOREIGN KEY (user_id) REFERENCES users (id);
ALTER TABLE orders DROP FOREIGN KEY fk_orders_user;

-- 加 / 删 CHECK
ALTER TABLE users ADD CONSTRAINT chk_age CHECK (age >= 0 AND age <= 150);
ALTER TABLE users DROP CHECK chk_age;

-- 看表结构 / 建表语句
DESC users;
SHOW CREATE TABLE users;
```

> `MODIFY` 只能改列定义不能改名；`CHANGE` 新旧列名都写。改列名时**记得把 `NOT NULL`/`DEFAULT`/`COMMENT` 再写一遍**，否则会被覆盖掉。

---

## 5. 删表：DROP / TRUNCATE / DELETE

三个都能"清空数据"，但完全不是一回事：

| | `DELETE FROM users` | `TRUNCATE TABLE users` | `DROP TABLE users` |
| --- | --- | --- | --- |
| 属于 | DML | DDL | DDL |
| 删什么 | 按 `WHERE` 删行 | 清空所有行 | 整张表 + 结构一起删 |
| 表还在吗 | 在 | 在 | 不在 |
| 自增 ID | 不重置 | **重置为 1** | — |
| 能否回滚 | 事务内可以 `ROLLBACK` | 不能（隐式提交） | 不能 |
| 速度 | 慢（逐行 + 日志） | 快 | 快 |
| 触发触发器 | 会 | 不会 | 不会 |

```sql
DELETE FROM users WHERE status = 0;   -- 删禁用用户
TRUNCATE TABLE logs;                  -- 清空日志表（测试环境重置数据常用）
DROP TABLE IF EXISTS users;           -- 表直接没了
```

> `TRUNCATE` 清空后 `AUTO_INCREMENT` 从 1 开始，更像"重新建了一张空表"；有外键被引用时 `TRUNCATE` 会失败。

---

## 6. 索引 DDL

索引是给列加的"目录"，查询按索引列过滤/排序会快很多，代价是写入变慢、占空间。

```sql
-- 普通索引
CREATE INDEX idx_email ON users (email);
-- 唯一索引
CREATE UNIQUE INDEX uk_phone ON users (phone);
-- 联合索引（最左前缀原则：WHERE status=1 能用，只 WHERE created_at 用不了）
CREATE INDEX idx_status_created ON users (status, created_at);
-- 前缀索引（长字符串只取前 N 个字符）
CREATE INDEX idx_email_prefix ON users (email(20));
-- 删除
DROP INDEX idx_email ON users;
-- 查看某张表的索引
SHOW INDEX FROM users;
```

> 建表时写在 `CREATE TABLE` 里的 `KEY`/`UNIQUE KEY` 和这里效果一样，只是建表时定义更集中。索引设计后面单独记一篇，这里先会语就行。

---

## 7. 视图（顺带）

```sql
CREATE OR REPLACE VIEW v_active_users AS
SELECT id, username, email FROM users WHERE status = 1;

SELECT * FROM v_active_users;
DROP VIEW IF EXISTS v_active_users;
```

视图本质是存了一条 `SELECT` 语句，查视图等于执行它，不占数据空间。

---

## 常见坑

**1. 用 `DELETE` 清空全表** → 自增 ID 不重置、速度慢；清空整表用 `TRUNCATE`，但注意不可回滚。

**2. 金额用 `FLOAT`/`DOUBLE`** → 精度丢失，必须 `DECIMAL(10,2)`。

**3. 主键自增用 `INT`** → 数据量一大就溢出；直接用 `BIGINT UNSIGNED` 省心。

**4. 该 `NOT NULL` 的列给了 `NULL`** → 查询要额外处理 `NULL`（`!=`、`COUNT(col)`、索引统计都受影响），能用 `NOT NULL DEFAULT ''`/`0` 就别留 `NULL`。

**5. 字符串不写长度**：MySQL 8 里 `VARCHAR` 必须写长度；只有 `CHAR` 可以省略（默认 1）。

**6. DDL 不能回滚**：`ALTER`/`DROP` 在 MySQL 里会**隐式提交**当前事务，生产上改表前先备份，大表改结构还要考虑锁表风险（用工具如 gh-ost、pt-online-schema-change，或低峰期操作）。

**7. 改列名/改类型时丢了注释和默认值**：`MODIFY`/`CHANGE` 是**整体替换**列定义，原定义要完整抄上再改差异部分。

**8. 联合索引顺序乱放**：索引 `(a, b)` 和 `(b, a)` 不是一回事，要按查询条件（以及区分度高的列在前）设计。

**9. 外键导致删数据失败**：`Cannot delete or update a parent row: a foreign key constraint fails`，要么先删子表数据，要么建外键时设好 `ON DELETE` 策略。
