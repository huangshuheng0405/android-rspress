---
title: DQL
description: MySQL DQL notes: SELECT, WHERE, aggregation and grouping, JOIN, subqueries, pagination, and common pitfalls.
---

# DQL

DQL stands for **Data Query Language** — essentially one statement: **`SELECT`**, reading rows from tables by conditions.

> DDL defines schema, DML inserts/updates/deletes, DQL queries. In real work, about 80% of SQL is `SELECT`.

Sample tables (continuing the `users` table, plus `orders`):

```sql
CREATE TABLE orders (
  id        BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  user_id   BIGINT UNSIGNED NOT NULL,
  amount    DECIMAL(10,2)   NOT NULL,
  status    TINYINT         NOT NULL DEFAULT 1 COMMENT '1 pending, 2 paid, 3 cancelled',
  created_at DATETIME       NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_user_id (user_id)
);
```

---

## 1. Anatomy of a SELECT

```sql
SELECT DISTINCT user_id,
       COUNT(*) AS cnt
FROM orders                 -- table
WHERE status = 2            -- filter rows
GROUP BY user_id            -- group
HAVING cnt > 1              -- filter groups
ORDER BY cnt DESC           -- sort
LIMIT 10 OFFSET 0;          -- paginate
```

**Written order**: `SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT`
**Execution order** (understanding this explains most pitfalls):

```
FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT
```

So:
- `WHERE` **cannot use SELECT aliases** (SELECT hasn't run yet), but `ORDER BY` can;
- `WHERE` filters **rows**, `HAVING` filters **aggregated groups**;
- `WHERE` runs before `GROUP BY`, so filtered rows don't participate in grouping.

---

## 2. Basic queries

```sql
SELECT * FROM users;

SELECT id, username AS name, age + 1 AS next_age FROM users;

SELECT DISTINCT status FROM users;

SELECT 1 + 1 AS sum, NOW() AS now_time, UPPER('abc') AS upper_str;

SELECT * FROM users LIMIT 10;
SELECT * FROM users LIMIT 10 OFFSET 20;
SELECT * FROM users LIMIT 20, 10;   -- offset 20, limit 10
```

> `SELECT *` is fine while exploring, but production SQL should list columns explicitly: avoids transferring large unused fields, avoids schema changes silently altering responses, and keeps covering indexes usable.

---

## 3. WHERE

```sql
SELECT * FROM users WHERE age >= 18;

SELECT * FROM users WHERE status = 1 AND (age < 18 OR age > 60);

SELECT * FROM users WHERE age BETWEEN 18 AND 30;      -- inclusive
SELECT * FROM users WHERE id IN (1, 2, 3);
SELECT * FROM users WHERE id NOT IN (1, 2, 3);

SELECT * FROM users WHERE username LIKE 'a%';
SELECT * FROM users WHERE username LIKE '%li%';
SELECT * FROM users WHERE email LIKE '%@example.com';

SELECT * FROM users WHERE email IS NULL;
SELECT * FROM users WHERE email IS NOT NULL;

SELECT * FROM users WHERE NOT (status = 0);
```

> `= NULL` or `!= NULL` never matches anything — use `IS NULL` / `IS NOT NULL`.

---

## 4. Aggregation and grouping

| Function | Purpose | Note |
| -------- | ------- | ---- |
| `COUNT(*)` | count rows | includes rows with NULL |
| `COUNT(col)` | count non-NULL values | may differ from `COUNT(*)` |
| `SUM(col)` | sum | ignores NULL |
| `AVG(col)` | average | ignores NULL |
| `MAX(col)` / `MIN(col)` | max / min | ignores NULL |
| `GROUP_CONCAT(col)` | join values per group | supports `ORDER BY` / `SEPARATOR` |

```sql
SELECT COUNT(*) AS total_users,
       AVG(age) AS avg_age,
       MAX(age) AS max_age
FROM users;

SELECT user_id,
       COUNT(*)    AS order_count,
       SUM(amount) AS total_amount
FROM orders
WHERE status = 2
GROUP BY user_id;
```

> With `ONLY_FULL_GROUP_BY` (default in MySQL 8), non-aggregated SELECT columns must appear in `GROUP BY`.

```sql
SELECT user_id, COUNT(*) AS order_count, SUM(amount) AS total_amount
FROM orders
WHERE status = 2
GROUP BY user_id
HAVING total_amount > 1000
ORDER BY total_amount DESC;

SELECT user_id, COUNT(*) AS cnt
FROM orders
WHERE created_at >= '2025-01-01'
GROUP BY user_id
HAVING cnt >= 3;
```

> `WHERE` filters rows before grouping (no aggregates). `HAVING` filters groups after grouping (aggregates and aliases allowed).

---

## 5. JOIN

```sql
-- INNER JOIN: only matched rows
SELECT o.id, u.username, o.amount
FROM orders o
INNER JOIN users u ON o.user_id = u.id;

-- LEFT JOIN: keep all left rows, NULL for missing right side
SELECT u.id, u.username, o.id AS order_id
FROM users u
LEFT JOIN orders o ON o.user_id = u.id;

-- users without orders
SELECT u.id, u.username
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.id IS NULL;
```

| Type | Result |
| ---- | ------ |
| `INNER JOIN` | intersection |
| `LEFT JOIN` | all left + matched right, NULL otherwise |
| `RIGHT JOIN` | all right + matched left |
| `CROSS JOIN` | Cartesian product (usually accidental from a missing ON) |
| `FULL OUTER JOIN` | not supported in MySQL; emulate with `LEFT JOIN UNION RIGHT JOIN` |

> **Left join pitfall**: right-table conditions belong in `ON`, not `WHERE`:
> ```sql
> -- wrong: WHERE turns it into an inner join
> SELECT * FROM users u LEFT JOIN orders o ON o.user_id = u.id WHERE o.status = 2;
> -- right:
> SELECT * FROM users u LEFT JOIN orders o ON o.user_id = u.id AND o.status = 2;
> ```

### Self join

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

### UNION

```sql
SELECT username FROM users WHERE age < 18
UNION
SELECT username FROM users WHERE status = 0;

-- UNION ALL keeps duplicates and is faster
SELECT username FROM users A
UNION ALL
SELECT username FROM users B;
```

---

## 6. Subqueries

```sql
-- scalar
SELECT * FROM users WHERE age > (SELECT AVG(age) FROM users);

-- IN
SELECT * FROM orders WHERE user_id IN (SELECT id FROM users WHERE status = 1);

-- EXISTS (correlated)
SELECT * FROM users u
WHERE EXISTS (
  SELECT 1 FROM orders o WHERE o.user_id = u.id AND o.status = 2
);

-- derived table
SELECT u.username, t.total
FROM users u
JOIN (
  SELECT user_id, SUM(amount) AS total
  FROM orders
  GROUP BY user_id
) t ON t.user_id = u.id;
```

> If a `NOT IN` subquery yields NULL, the condition never matches. Prefer `NOT EXISTS`.

---

## 7. Pagination

```sql
SELECT * FROM orders ORDER BY id DESC LIMIT 10 OFFSET 0;
SELECT * FROM orders ORDER BY id DESC LIMIT 10 OFFSET 20;
```

> Always pair `LIMIT` with `ORDER BY`.

Deep offset `LIMIT 1000000, 10` scans and discards a million rows. Use keyset pagination:

```sql
SELECT * FROM orders WHERE id > 1000000 ORDER BY id ASC LIMIT 10;
```

---

## 8. Other syntax

### CASE WHEN

```sql
SELECT username, age,
       CASE
         WHEN age < 18 THEN 'minor'
         WHEN age < 60 THEN 'adult'
         ELSE 'senior'
       END AS age_group
FROM users;

SELECT
  COUNT(*) AS total,
  SUM(CASE WHEN status = 2 THEN 1 ELSE 0 END) AS paid_count,
  SUM(CASE WHEN status = 3 THEN 1 ELSE 0 END) AS cancelled_count
FROM orders;
```

### Window functions (MySQL 8+)

```sql
SELECT user_id, amount,
       ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY amount DESC) AS rn,
       RANK()       OVER (PARTITION BY user_id ORDER BY amount DESC) AS rnk
FROM orders;

SELECT * FROM (
  SELECT o.*,
         ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at) AS rn
  FROM orders o
) t
WHERE rn = 1;
```

> `ROW_NUMBER` sequential; `RANK` ties share a rank then skip; `DENSE_RANK` ties share a rank without skipping.

### Common functions

| Purpose | Functions |
| ------- | --------- |
| String | `CONCAT(a,b)` `LENGTH(s)` `SUBSTR(s,1,3)` `TRIM(s)` `REPLACE(s,'a','b')` |
| Numeric | `ROUND(x,2)` `CEIL(x)` `FLOOR(x)` `ABS(x)` `MOD(a,b)` |
| Date | `NOW()` `CURDATE()` `DATE_ADD(d, INTERVAL 7 DAY)` `DATEDIFF(d1,d2)` `DATE_FORMAT(d,'%Y-%m-%d')` |
| Null handling | `IFNULL(email,'none')` `COALESCE(a,b,c)` `IF(cond,a,b)` |

---

## Common pitfalls

**1. Mixing up `COUNT(*)` and `COUNT(col)`** → `COUNT(col)` excludes NULL.

**2. Aggregates in `WHERE`** → `Invalid use of group function`; move to `HAVING`.

**3. Missing aliases or commas** → silently wrong columns/aliases.

**4. Right-table filter in `WHERE` after a `LEFT JOIN`** → turns it into an inner join; put it in `ON`.

**5. Missing `ON` condition** → Cartesian product.

**6. `LIMIT` syntax confusion** → `LIMIT 10 OFFSET 20` = `LIMIT 20, 10`.

**7. Deep pagination with huge offset** → use keyset pagination or deferred join.

**8. Functions on indexed columns** → `WHERE DATE(created_at) = ...` kills the index; use range predicates.

**9. Leading wildcard `LIKE '%x'`** → no index, full scan.

**10. Implicit type conversion** → quote strings; otherwise indexes may be skipped.

**11. Sorting non-indexed columns** → `Using filesort` on large results.

**12. `UNION` when `UNION ALL` suffices** → wasted dedup cost.

**13. NULL arithmetic** → `NULL + 1` is NULL; use `IFNULL`/`COALESCE`.

---

## Full example

Top 3 users by paid amount in 2025, with order count and total:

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

Reading tip: FROM/JOIN → WHERE → GROUP BY → SELECT → ORDER BY/LIMIT.
