---
title: DQL
description: MySQL DQL 查询语言笔记：SELECT、WHERE、聚合与分组、JOIN、子查询、分页与常见坑。
---

# DQL

DQL 全称 **Data Query Language（数据查询语言）**，核心就一条语句：**`SELECT`**——从表里按条件查数据。

> DDL 管结构，DML 管增删改，DQL 管查。实际业务里 80% 的 SQL 都是 `SELECT`。

准备两张示例表（接着前两篇的 `users`，再建一张 `orders`）：

```sql
CREATE TABLE orders (
  id        BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  user_id   BIGINT UNSIGNED NOT NULL,
  amount    DECIMAL(10,2)   NOT NULL,
  status    TINYINT         NOT NULL DEFAULT 1 COMMENT '1待支付 2已支付 3已取消',
  created_at DATETIME       NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_user_id (user_id)
);
```

---

## 1. 一条 SELECT 的组成部分

```sql
SELECT   -- 查哪些列
  DISTINCT user_id,
  COUNT(*) AS cnt
FROM orders                 -- 从哪张表
WHERE status = 2            -- 过滤行
GROUP BY user_id            -- 按什么分组
HAVING cnt > 1              -- 过滤分组后的结果
ORDER BY cnt DESC           -- 排序
LIMIT 10 OFFSET 0;          -- 分页
```

**书写顺序**：`SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT`
**执行顺序**（理解这个，很多坑就通了）：

```
FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT
```

所以：
- `WHERE` 里**不能用 `SELECT` 的别名**（还没执行到 SELECT），但 `ORDER BY` 可以；
- `WHERE` 过滤的是**单行**，`HAVING` 过滤的是**聚合后的分组**；
- 先 `WHERE` 再 `GROUP BY`，被过滤掉的行不参与分组。

---

## 2. 基础查询

```sql
-- 查全部列（不推荐，真正写代码时显式列名）
SELECT * FROM users;

-- 查指定列，起别名（列名/表名都可以起别名，AS 可省略）
SELECT id, username AS name, age + 1 AS next_age FROM users;

-- 去重
SELECT DISTINCT status FROM users;

-- 常量、表达式、函数
SELECT 1 + 1 AS sum, NOW() AS now_time, UPPER('abc') AS upper_str;

-- 限制返回条数
SELECT * FROM users LIMIT 10;
SELECT * FROM users LIMIT 10 OFFSET 20;   -- 第 21~30 条
-- 或简写（offset 在前，limit 在后，别和上面搞混）
SELECT * FROM users LIMIT 20, 10;
```

> `SELECT *` 在调试时方便，但生产 SQL 建议写明确列名：避免传输无用大字段、表加列后接口数据悄悄变多、覆盖索引失效。

---

## 3. WHERE 条件过滤

```sql
-- 比较运算 = != <> > < >= <=
SELECT * FROM users WHERE age >= 18;

-- 逻辑组合：AND 优先级高于 OR，混用时加括号
SELECT * FROM users WHERE status = 1 AND (age < 18 OR age > 60);

-- 范围 / 集合
SELECT * FROM users WHERE age BETWEEN 18 AND 30;      -- 闭区间，含 18 和 30
SELECT * FROM users WHERE id IN (1, 2, 3);
SELECT * FROM users WHERE id NOT IN (1, 2, 3);

-- 模糊匹配：% 任意多个字符，_ 单个字符
SELECT * FROM users WHERE username LIKE 'a%';         -- a 开头
SELECT * FROM users WHERE username LIKE '%li%';       -- 包含 li
SELECT * FROM users WHERE email LIKE '%@example.com';

-- NULL 判断必须用 IS NULL / IS NOT NULL
SELECT * FROM users WHERE email IS NULL;
SELECT * FROM users WHERE email IS NOT NULL;

-- 否定条件
SELECT * FROM users WHERE NOT (status = 0);
```

> 常见错误：`WHERE email = NULL`、`WHERE age != NULL` —— NULL 和任何值比较结果都是 UNKNOWN，**永远查不到行**，必须用 `IS NULL`/`IS NOT NULL`。

---

## 4. 聚合函数与分组

### 常用聚合函数

| 函数 | 作用 | 备注 |
| ---- | ---- | ---- |
| `COUNT(*)` | 统计行数 | 统计所有行，包含 NULL 行 |
| `COUNT(col)` | 统计该列非 NULL 的行数 | 和 `COUNT(*)` 可能不一样 |
| `SUM(col)` | 求和 | 忽略 NULL |
| `AVG(col)` | 平均值 | 忽略 NULL（分母是非 NULL 个数） |
| `MAX(col)` / `MIN(col)` | 最大/最小 | 忽略 NULL |
| `GROUP_CONCAT(col)` | 分组内拼成字符串 | `GROUP_CONCAT(name ORDER BY id SEPARATOR ',')` |

```sql
SELECT COUNT(*) AS total_users,
       AVG(age) AS avg_age,
       MAX(age) AS max_age
FROM users;
```

### GROUP BY

```sql
-- 每个用户下了几单、花了多少钱
SELECT user_id,
       COUNT(*)       AS order_count,
       SUM(amount)    AS total_amount
FROM orders
WHERE status = 2
GROUP BY user_id;
```

> SQL 模式 `ONLY_FULL_GROUP_BY`（MySQL 8 默认开启）：**SELECT 里出现的非聚合列必须出现在 GROUP BY 里**，否则报错。意思是"按 user_id 分组后，每组的 username 是不确定的，不能直接查"。

### HAVING：过滤分组结果

```sql
-- 消费次数大于 2 的用户
SELECT user_id, COUNT(*) AS order_count, SUM(amount) AS total_amount
FROM orders
WHERE status = 2
GROUP BY user_id
HAVING total_amount > 1000
ORDER BY total_amount DESC;

-- WHERE 和 HAVING 对比
-- WHERE  → 分组前过滤原始行，不能用聚合函数
-- HAVING → 分组后过滤，可以用聚合函数和 SELECT 别名
SELECT user_id, COUNT(*) AS cnt
FROM orders
WHERE created_at >= '2025-01-01'   -- 只算今年的订单
GROUP BY user_id
HAVING cnt >= 3;                   -- 今年下单 >= 3 次
```

---

## 5. JOIN 连接查询

JOIN 用来把多张表按关联字段拼在一起。以 `orders.user_id = users.id` 为例：

```sql
-- INNER JOIN：两边都匹配的行才出现（JOIN 默认就是 INNER）
SELECT o.id, u.username, o.amount
FROM orders o
INNER JOIN users u ON o.user_id = u.id;

-- LEFT JOIN：左表所有行都保留，右表没匹配的填 NULL
SELECT u.id, u.username, o.id AS order_id
FROM users u
LEFT JOIN orders o ON o.user_id = u.id;

-- RIGHT JOIN：反过来（实际少用，通常用 LEFT 调换表顺序代替）
SELECT u.username, o.amount
FROM orders o
RIGHT JOIN users u ON o.user_id = u.id;

-- 找没有订单的用户（LEFT JOIN + IS NULL，经典用法）
SELECT u.id, u.username
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.id IS NULL;
```

几种 JOIN 的直观区别：

| 类型 | 结果 |
| ---- | ---- |
| `INNER JOIN` | 两表匹配上的交集 |
| `LEFT JOIN` | 左表全部 + 右表匹配的，没匹配补 NULL |
| `RIGHT JOIN` | 右表全部 + 左表匹配的，没匹配补 NULL |
| `CROSS JOIN` | 笛卡尔积（每行两两组合），基本不用，漏 ON 条件可能变成它 |
| `FULL OUTER JOIN` | MySQL **不支持**，用 `LEFT JOIN UNION RIGHT JOIN` 模拟 |

> **LEFT JOIN 的大坑**：对右表加过滤条件时，条件要写在 `ON` 里，不是 `WHERE` 里：
> ```sql
> -- 错：WHERE 过滤会把没订单的用户（o.status 为 NULL）也过滤掉，结果变 INNER JOIN
> SELECT * FROM users u LEFT JOIN orders o ON o.user_id = u.id WHERE o.status = 2;
> -- 对：把右表的条件放到 ON
> SELECT * FROM users u LEFT JOIN orders o ON o.user_id = u.id AND o.status = 2;
> ```

### 自连接

同一张表当两张表用（比如查员工和它的上级）：

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

### UNION 合并结果

```sql
-- 合并两个查询结果（列数、类型必须一致），UNION 会自动去重
SELECT username FROM users WHERE age < 18
UNION
SELECT username FROM users WHERE status = 0;

-- UNION ALL 不去重，性能更好；不需要去重就用它
SELECT username FROM users A
UNION ALL
SELECT username FROM users B;
```

---

## 6. 子查询

```sql
-- 标量子查询：返回一个值
SELECT * FROM users WHERE age > (SELECT AVG(age) FROM users);

-- IN 子查询：返回一列值
SELECT * FROM orders WHERE user_id IN (SELECT id FROM users WHERE status = 1);

-- EXISTS：只关心有没有（相关子查询，子查询里引用了外层的列）
SELECT * FROM users u
WHERE EXISTS (
  SELECT 1 FROM orders o WHERE o.user_id = u.id AND o.status = 2
);

-- 派生表：子查询当一张临时表用，必须有别名
SELECT u.username, t.total
FROM users u
JOIN (
  SELECT user_id, SUM(amount) AS total
  FROM orders
  GROUP BY user_id
) t ON t.user_id = u.id;
```

> `NOT IN` 子查询里如果结果包含 `NULL`，整个条件会永远不成立，改写成 `NOT EXISTS` 更安全。

---

## 7. 分页与深分页

```sql
-- 第 1 页，每页 10 条
SELECT * FROM orders ORDER BY id DESC LIMIT 10 OFFSET 0;
-- 第 3 页
SELECT * FROM orders ORDER BY id DESC LIMIT 10 OFFSET 20;
```

> 分页必须搭配 `ORDER BY`，否则每次查出来的顺序不保证。

**深分页问题**：`LIMIT 1000000, 10` 会先扫描前 100 万行再丢掉——越往后越慢。改成**游标/钥匙串分页**（按有序主键翻页）：

```sql
-- 已知上一页最后一条的 id 是 1000000
SELECT * FROM orders WHERE id > 1000000 ORDER BY id ASC LIMIT 10;
```

---

## 8. 其他常用语法

### CASE WHEN（条件分支）

```sql
SELECT username, age,
       CASE
         WHEN age < 18 THEN '未成年'
         WHEN age < 60 THEN '成年'
         ELSE '老年'
       END AS age_group
FROM users;

-- 行转列/分条件统计
SELECT
  COUNT(*)                                AS total,
  SUM(CASE WHEN status = 2 THEN 1 ELSE 0 END) AS paid_count,
  SUM(CASE WHEN status = 3 THEN 1 ELSE 0 END) AS cancelled_count
FROM orders;
```

### 窗口函数（MySQL 8+）

不合并行，直接在每行旁边算排名/累计：

```sql
-- 每个用户按金额倒序排名
SELECT user_id, amount,
       ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY amount DESC) AS rn,
       RANK()       OVER (PARTITION BY user_id ORDER BY amount DESC) AS rnk
FROM orders;

-- 累计求和、取每人的第一单
SELECT * FROM (
  SELECT o.*,
         ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at) AS rn
  FROM orders o
) t
WHERE rn = 1;
```

> `ROW_NUMBER` 序号连续；`RANK` 并列同名次但后面跳号（1,1,3）；`DENSE_RANK` 并列不跳号（1,1,2）。

### 常用函数速查

| 作用 | 函数 |
| ---- | ---- |
| 字符串 | `CONCAT(a,b)` `LENGTH(s)` `SUBSTR(s,1,3)` `TRIM(s)` `REPLACE(s,'a','b')` |
| 数值 | `ROUND(x,2)` `CEIL(x)` `FLOOR(x)` `ABS(x)` `MOD(a,b)` |
| 日期 | `NOW()` `CURDATE()` `DATE_ADD(d, INTERVAL 7 DAY)` `DATEDIFF(d1,d2)` `DATE_FORMAT(d,'%Y-%m-%d')` |
| 判空 | `IFNULL(email,'无')` `COALESCE(a,b,c)` `IF(cond,a,b)` |

---

## 常见坑

**1. `COUNT(*)` 和 `COUNT(col)` 混用** → `COUNT(col)` 不统计 NULL，统计"有邮箱的用户数"时要注意。

**2. `WHERE` 里写聚合函数** → 报错 `Invalid use of group function`，聚合条件要放 `HAVING`。

**3. `SELECT` 别名漏写或拼错** → 看起来没问题其实少了个逗号，第一列别名变成表达式，别把表达式当列名。

**4. `LEFT JOIN` 过滤条件放 `WHERE`** → 右表条件把 NULL 补出来的行过滤了，结果等价于 `INNER JOIN`，放到 `ON` 里。

**5. 漏写 `ON` 条件 / 写错连接字段** → 变成笛卡尔积，结果行数爆炸（两张 1 万行的表变 1 亿行）。

**6. `LIMIT 0, 10` 和 `LIMIT 10 OFFSET 0` 混淆** → 前者是"偏移 0 取 10"，后者是"偏移 0 取 10"，一致；但 `LIMIT 10, 10` 是偏移 10 取 10，和老写法搞混。

**7. 深分页直接 `LIMIT 100000, 10`** → 又慢又占内存，用游标分页或延迟关联（先按 id 查再回表）。

**8. 在索引列上做运算/函数** → `WHERE DATE(created_at) = '2025-01-01'` 索引失效，改范围查询 `WHERE created_at >= '2025-01-01' AND created_at < '2025-01-02'`。

**9. `LIKE '%关键字'` 前导模糊** → 索引失效，全表扫描；能接受的话用前缀匹配、全文索引或搜索服务。

**10. 隐式类型转换 / 字符串比较** → `WHERE phone = 13800138000` 如果 `phone` 是 varchar 会全表扫描且可能匹配错；数字用数字、字符串加引号。

**11. `ORDER BY` 的列不在 `SELECT`/索引里** → 大结果集排序走 `Using filesort`，慢；尽量按索引列排序或用覆盖索引。

**12. `UNION` 和 `UNION ALL` 乱用** → 只需要合并不需要去重时用 `UNION ALL`，省掉排序去重开销。

**13. `NULL` 参与运算** → `NULL + 1`、`CONCAT(NULL, 'x')` 结果都是 NULL，需要默认值时用 `IFNULL`/`COALESCE`。

---

## 一条完整查询示例

需求：统计 2025 年已支付订单中，消费金额 Top 3 的用户及其订单数和总金额。

```sql
SELECT u.id,
       u.username,
       COUNT(o.id)     AS order_count,
       SUM(o.amount)   AS total_amount
FROM users u
INNER JOIN orders o ON o.user_id = u.id
WHERE o.status = 2
  AND o.created_at >= '2025-01-01'
  AND o.created_at <  '2026-01-01'
GROUP BY u.id, u.username
HAVING total_amount > 0
ORDER BY total_amount DESC
LIMIT 3;
```

阅读顺序建议：**先看 FROM/JOIN 从哪些表拿数据 → WHERE 过掉哪些行 → 按什么分组 → 最后 SELECT 输出什么、怎么排和截断**。
