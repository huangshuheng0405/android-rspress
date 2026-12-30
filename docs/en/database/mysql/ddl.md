---
title: DDL
description: MySQL DDL notes: databases, tables, data types, constraints, ALTER, and indexes.
---

# DDL

DDL stands for **Data Definition Language**. It defines and modifies the **structure** of a database: databases, tables, columns, constraints, indexes, and views.

SQL has four categories — know the difference first:

| Category | Purpose | Common statements |
| -------- | ------- | ----------------- |
| DDL | Define structure | `CREATE` `ALTER` `DROP` `TRUNCATE` `RENAME` |
| DML | Manipulate rows | `INSERT` `UPDATE` `DELETE` |
| DQL | Query rows | `SELECT` |
| DCL | Permissions | `GRANT` `REVOKE` |

> Key difference: **DDL changes the schema, DML changes the rows**. The classic confusion between `DELETE` and `TRUNCATE` comes from mixing these two up.

---

## 1. Database operations

```sql
CREATE DATABASE IF NOT EXISTS mydb
  DEFAULT CHARACTER SET utf8mb4
  DEFAULT COLLATE utf8mb4_0900_ai_ci;

SHOW DATABASES;
SELECT DATABASE();
SHOW CREATE DATABASE mydb;

USE mydb;

ALTER DATABASE mydb CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

DROP DATABASE IF EXISTS mydb;   -- deletes every table inside too
```

> Use `utf8mb4`, which supports emoji. The old `utf8` is actually `utf8mb3` and fails on 4-byte characters.

---

## 2. Data types

### Numeric

| Type | Notes | Use for |
| ---- | ----- | ------- |
| `TINYINT` | 1 byte, -128..127 | status flags, age, boolean (0/1) |
| `INT` | 4 bytes | auto-increment IDs, counters |
| `BIGINT` | 8 bytes | snowflake IDs, huge counters |
| `DECIMAL(M,D)` | exact decimal, `M` total digits, `D` decimals | **money (required)** |
| `FLOAT` / `DOUBLE` | approximate float | scientific values, **never money** |

> `DECIMAL(10,2)` allows 8 integer digits and 2 decimal digits. `FLOAT`/`DOUBLE` cannot represent `0.1` exactly.

### String

| Type | Notes | Use for |
| ---- | ----- | ------- |
| `CHAR(n)` | fixed length, up to 255 chars | phone numbers, IDs, hashes |
| `VARCHAR(n)` | variable length, up to 65535 bytes | names, addresses, titles |
| `TEXT` | long text | article content, remarks |
| `JSON` | JSON document, queryable via `->>` | dynamic attributes |

> The 100 in `VARCHAR(100)` counts **characters**, but the total byte size of all varchar columns in a row must stay under 65535.

### Date and time

| Type | Range | Notes |
| ---- | ----- | ----- |
| `DATE` | 1000-01-01 .. 9999-12-31 | date only |
| `DATETIME` | 1000-01-01 .. 9999-12-31 | stores what you write, no timezone conversion |
| `TIMESTAMP` | 1970-01-01 .. 2038-01-19 | timezone-aware, **ends in 2038** |
| `TIME` | -838:59:59 .. 838:59:59 | durations |

> Prefer `DATETIME` for business data; `TIMESTAMP` works well for `created_at`/`updated_at` with `DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP`.

---

## 3. Creating tables

```sql
CREATE TABLE IF NOT EXISTS users (
  id          BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT 'PK',
  username    VARCHAR(50)     NOT NULL COMMENT 'username',
  password    VARCHAR(255)    NOT NULL COMMENT 'hashed password',
  email       VARCHAR(100)    DEFAULT NULL COMMENT 'email',
  age         TINYINT UNSIGNED DEFAULT NULL COMMENT 'age',
  status      TINYINT         NOT NULL DEFAULT 1 COMMENT '1 active, 0 disabled',
  created_at  DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'created at',
  updated_at  DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP
                              ON UPDATE CURRENT_TIMESTAMP COMMENT 'updated at',
  PRIMARY KEY (id),
  UNIQUE KEY uk_username (username),
  KEY idx_email (email)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='users';
```

Breaking it down:

| Part | Meaning |
| ---- | ------- |
| `id BIGINT UNSIGNED AUTO_INCREMENT` | auto-increment unsigned bigint, safer than INT for growth |
| `NOT NULL` | no NULL allowed; prefer `NOT NULL` + a default |
| `DEFAULT ...` | value used when none is given |
| `COMMENT '...'` | column comment; document intent right in the schema |
| `PRIMARY KEY (id)` | primary key: unique + non-null; InnoDB stores rows by it |
| `UNIQUE KEY uk_username (username)` | unique index, also enforces uniqueness (`uk_` naming convention) |
| `KEY idx_email (email)` | plain index (`idx_`), only for query speed |
| `ENGINE=InnoDB` | storage engine; InnoDB supports transactions and is the default |
| `DEFAULT CHARSET=utf8mb4` | table charset |

### Common constraints

| Constraint | Meaning | Example |
| ---------- | ------- | ------- |
| `PRIMARY KEY` | unique + not null, one per table | `PRIMARY KEY (id)` |
| `NOT NULL` | value required | `username VARCHAR(50) NOT NULL` |
| `UNIQUE` | unique, multiple NULLs allowed | `UNIQUE KEY uk_email (email)` |
| `DEFAULT` | default value | `status TINYINT DEFAULT 1` |
| `AUTO_INCREMENT` | auto number, needs an index | `id BIGINT AUTO_INCREMENT` |
| `CHECK` | value condition (enforced since MySQL 8.0.16) | `CHECK (age >= 0 AND age <= 150)` |
| `FOREIGN KEY` | reference to another table | `FOREIGN KEY (dept_id) REFERENCES dept(id)` |

Foreign key example:

```sql
CREATE TABLE orders (
  id        BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  user_id   BIGINT UNSIGNED NOT NULL,
  amount    DECIMAL(10,2)   NOT NULL,
  PRIMARY KEY (id),
  KEY idx_user_id (user_id),
  CONSTRAINT fk_orders_user FOREIGN KEY (user_id)
    REFERENCES users (id)
    ON DELETE CASCADE
    ON UPDATE CASCADE
);
```

> `ON DELETE` options: `RESTRICT`/`NO ACTION` (default, block deletion), `CASCADE` (delete children), `SET NULL`.
> Whether to use physical foreign keys is debated; many production teams enforce relations in application code. Learn the syntax first.

---

## 4. Altering tables

```sql
-- add a column
ALTER TABLE users ADD COLUMN phone VARCHAR(20) DEFAULT NULL COMMENT 'phone' AFTER email;
ALTER TABLE users ADD COLUMN (nickname VARCHAR(50), avatar VARCHAR(255));

-- change type / constraint (keep the column name)
ALTER TABLE users MODIFY COLUMN username VARCHAR(80) NOT NULL COMMENT 'username';

-- rename a column + change definition (CHANGE)
ALTER TABLE users CHANGE COLUMN nickname nick VARCHAR(50);

-- drop a column
ALTER TABLE users DROP COLUMN avatar;

-- rename the table
ALTER TABLE users RENAME TO sys_user;

-- add / drop indexes
ALTER TABLE users ADD UNIQUE KEY uk_phone (phone);
ALTER TABLE users ADD INDEX idx_status_created (status, created_at);
ALTER TABLE users DROP INDEX idx_email;

-- add / drop foreign keys
ALTER TABLE orders ADD CONSTRAINT fk_orders_user FOREIGN KEY (user_id) REFERENCES users (id);
ALTER TABLE orders DROP FOREIGN KEY fk_orders_user;

-- add / drop CHECK
ALTER TABLE users ADD CONSTRAINT chk_age CHECK (age >= 0 AND age <= 150);
ALTER TABLE users DROP CHECK chk_age;

-- inspect
DESC users;
SHOW CREATE TABLE users;
```

> `MODIFY` changes the definition but not the name; `CHANGE` takes both old and new names. When renaming, **repeat `NOT NULL`/`DEFAULT`/`COMMENT`**, otherwise they get overwritten.

---

## 5. Dropping data: DROP / TRUNCATE / DELETE

| | `DELETE FROM users` | `TRUNCATE TABLE users` | `DROP TABLE users` |
| --- | --- | --- | --- |
| Category | DML | DDL | DDL |
| What it removes | rows matching `WHERE` | all rows | the table + schema |
| Table remains? | yes | yes | no |
| Auto-increment | not reset | **reset to 1** | — |
| Rollback? | yes inside a transaction | no (implicit commit) | no |
| Speed | slow (row by row + log) | fast | fast |
| Triggers fire? | yes | no | no |

```sql
DELETE FROM users WHERE status = 0;
TRUNCATE TABLE logs;
DROP TABLE IF EXISTS users;
```

> `TRUNCATE` behaves like "recreate an empty table"; it fails if the table is referenced by a foreign key.

---

## 6. Index DDL

```sql
CREATE INDEX idx_email ON users (email);
CREATE UNIQUE INDEX uk_phone ON users (phone);
CREATE INDEX idx_status_created ON users (status, created_at);  -- leftmost prefix matters
CREATE INDEX idx_email_prefix ON users (email(20));              -- prefix index
DROP INDEX idx_email ON users;
SHOW INDEX FROM users;
```

> Indexes defined inside `CREATE TABLE` (`KEY`/`UNIQUE KEY`) are the same thing. Index design gets its own note later.

---

## 7. Views (bonus)

```sql
CREATE OR REPLACE VIEW v_active_users AS
SELECT id, username, email FROM users WHERE status = 1;

SELECT * FROM v_active_users;
DROP VIEW IF EXISTS v_active_users;
```

A view stores a `SELECT` statement, not data.

---

## Common pitfalls

**1. Using `DELETE` to empty a whole table** → auto-increment is not reset and it's slow. Use `TRUNCATE`, but remember it cannot be rolled back.

**2. Storing money in `FLOAT`/`DOUBLE`** → precision loss; use `DECIMAL(10,2)`.

**3. Using `INT` for auto-increment IDs** → overflow at scale; use `BIGINT UNSIGNED`.

**4. Leaving nullable columns that shouldn't be nullable** → `NULL` complicates comparisons, `COUNT(col)`, and index stats; prefer `NOT NULL DEFAULT ''`/`0`.

**5. Forgetting the length on `VARCHAR`** → required in MySQL 8; only `CHAR` may omit it (defaults to 1).

**6. Expecting DDL to roll back** → `ALTER`/`DROP` trigger an **implicit commit** in MySQL. Back up before altering; large tables need online schema change tools (gh-ost, pt-online-schema-change) or off-peak maintenance.

**7. Losing comments/defaults on rename** → `MODIFY`/`CHANGE` replace the whole column definition; copy the original fully.

**8. Wrong composite index order** → `(a, b)` and `(b, a)` are different; design by query patterns and put high-selectivity columns first.

**9. Foreign key blocks deletion** → `Cannot delete or update a parent row: a foreign key constraint fails`; delete child rows first or configure `ON DELETE`.
