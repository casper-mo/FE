# SQL Fundamentals: PostgreSQL / MySQL

## Why Frontend Developers Should Know SQL

Even with ORMs, understanding SQL helps you:
- Write efficient queries (ORMs can generate slow SQL)
- Debug performance issues
- Understand what your ORM is doing under the hood
- Work with raw queries when needed
- Communicate with backend/DBA teams

> [!tip] ORM vs Raw SQL
> Use an **ORM** for standard CRUD. Switch to **raw SQL** for complex queries, aggregations, and performance-critical paths.

---

## CRUD Operations

### SELECT (Read)

```sql
-- Select all columns
SELECT * FROM users;

-- Select specific columns
SELECT id, name, email FROM users;

-- With conditions
SELECT id, name, email
FROM users
WHERE role = 'admin' AND created_at > '2025-01-01';

-- Pattern matching
SELECT * FROM users WHERE name LIKE '%John%';   -- contains 'John'
SELECT * FROM users WHERE name ILIKE '%john%';   -- case-insensitive (PostgreSQL)

-- Ordering
SELECT * FROM users ORDER BY created_at DESC;

-- Limit and offset (pagination)
SELECT * FROM users ORDER BY created_at DESC LIMIT 20 OFFSET 40;

-- Distinct
SELECT DISTINCT role FROM users;

-- Count
SELECT COUNT(*) FROM users WHERE role = 'user';

-- Aggregations
SELECT role, COUNT(*) as count
FROM users
GROUP BY role
HAVING COUNT(*) > 5;
```

### INSERT (Create)

```sql
-- Insert one row
INSERT INTO users (name, email, password, role)
VALUES ('John Doe', 'john@example.com', '$2b$10$hash', 'user');

-- Insert and return the created row (PostgreSQL)
INSERT INTO users (name, email, password, role)
VALUES ('Jane Doe', 'jane@example.com', '$2b$10$hash', 'user')
RETURNING id, name, email;

-- Insert multiple rows
INSERT INTO users (name, email, password, role) VALUES
  ('Alice', 'alice@example.com', '$2b$10$hash1', 'user'),
  ('Bob', 'bob@example.com', '$2b$10$hash2', 'admin');

-- Insert or ignore on conflict (upsert)
INSERT INTO users (email, name, password, role)
VALUES ('john@example.com', 'John Updated', '$2b$10$hash', 'user')
ON CONFLICT (email) DO UPDATE SET name = EXCLUDED.name;
```

### UPDATE

```sql
-- Update single row
UPDATE users SET name = 'John Smith' WHERE id = '123';

-- Update multiple fields
UPDATE users
SET name = 'John Smith', role = 'admin', updated_at = NOW()
WHERE id = '123';

-- Update with conditions
UPDATE posts SET published = true, published_at = NOW()
WHERE author_id = '123' AND published = false;

-- Update and return (PostgreSQL)
UPDATE users SET role = 'admin' WHERE id = '123'
RETURNING *;
```

### DELETE

```sql
-- Delete specific rows
DELETE FROM users WHERE id = '123';

-- Delete with conditions
DELETE FROM posts WHERE published = false AND created_at < '2024-01-01';

-- Delete all rows (dangerous!)
DELETE FROM users;

-- Truncate (faster delete all, resets auto-increment)
TRUNCATE TABLE users CASCADE;
```

---

## JOINs

```
     INNER JOIN          LEFT JOIN           RIGHT JOIN          FULL JOIN
    ┌───┬───┐          ┌───┬───┐           ┌───┬───┐         ┌───┬───┐
    │   │███│          │███│███│           │███│███│         │███│███│
    │   │███│          │███│███│           │███│███│         │███│███│
    │   │███│          │███│███│           │███│███│         │███│███│
    └───┴───┘          └───┴───┘           └───┴───┘         └───┴───┘
   Only matching     All left +          All right +        All from both
                     matching right      matching left
```

### INNER JOIN

Returns only rows that have matches in both tables.

```sql
SELECT u.name, p.title, p.created_at
FROM users u
INNER JOIN posts p ON u.id = p.author_id
WHERE p.published = true
ORDER BY p.created_at DESC;
```

### LEFT JOIN

Returns all rows from the left table, with matched rows from the right (or NULL).

```sql
-- All users, even those without posts
SELECT u.name, COUNT(p.id) as post_count
FROM users u
LEFT JOIN posts p ON u.id = p.author_id
GROUP BY u.id, u.name
ORDER BY post_count DESC;
```

### RIGHT JOIN

Returns all rows from the right table, with matched rows from the left (or NULL). Rarely used — you can usually rewrite with LEFT JOIN.

```sql
SELECT u.name, o.id as order_id, o.total
FROM orders o
RIGHT JOIN users u ON o.user_id = u.id;
```

### FULL OUTER JOIN

Returns all rows from both tables, with NULLs where there's no match.

```sql
SELECT u.name, p.title
FROM users u
FULL OUTER JOIN posts p ON u.id = p.author_id;
```

### Multiple JOINs

```sql
-- Posts with author name and comment count
SELECT
  p.title,
  u.name AS author,
  COUNT(c.id) AS comment_count
FROM posts p
INNER JOIN users u ON p.author_id = u.id
LEFT JOIN comments c ON p.id = c.post_id
WHERE p.published = true
GROUP BY p.id, p.title, u.name
ORDER BY comment_count DESC
LIMIT 10;
```

---

## Indexes and Query Optimization

```sql
-- Create index (speeds up WHERE, JOIN, ORDER BY)
CREATE INDEX idx_users_email ON users (email);
CREATE INDEX idx_posts_author ON posts (author_id);

-- Composite index
CREATE INDEX idx_posts_author_published ON posts (author_id, published);

-- Unique index (also enforces uniqueness)
CREATE UNIQUE INDEX idx_users_email_unique ON users (email);

-- Partial index (only index published posts)
CREATE INDEX idx_published_posts ON posts (created_at) WHERE published = true;

-- Check query plan
EXPLAIN ANALYZE
SELECT * FROM users WHERE email = 'john@example.com';
```

> [!warning] Index Rules
> - Index columns used in `WHERE`, `JOIN ON`, and `ORDER BY`
> - Don't over-index — each index slows down `INSERT`/`UPDATE`
> - Composite index order matters: `(author_id, published)` helps `WHERE author_id = ?` but NOT `WHERE published = true` alone
> - Use `EXPLAIN ANALYZE` to check if your indexes are being used

---

## Transactions and ACID

```sql
-- Transaction: all-or-nothing
BEGIN;

UPDATE accounts SET balance = balance - 100 WHERE id = 'sender';
UPDATE accounts SET balance = balance + 100 WHERE id = 'receiver';

-- If anything fails, rollback
-- ROLLBACK;

COMMIT;
```

> [!info] ACID Properties
> - **Atomicity** — All operations succeed or all fail
> - **Consistency** — Database remains in a valid state
> - **Isolation** — Concurrent transactions don't interfere
> - **Durability** — Committed data survives crashes

---

## Common Patterns for Frontend Devs

### Cursor Pagination in SQL

```sql
-- First page
SELECT * FROM posts
WHERE published = true
ORDER BY created_at DESC, id DESC
LIMIT 21;  -- fetch one extra to know if there's more

-- Next page (cursor = last item's created_at and id)
SELECT * FROM posts
WHERE published = true
  AND (created_at, id) < ('2025-06-15T10:00:00', 'post-123')
ORDER BY created_at DESC, id DESC
LIMIT 21;
```

### Full-Text Search (PostgreSQL)

```sql
-- Add search vector column
ALTER TABLE posts ADD COLUMN search_vector tsvector;

-- Update it
UPDATE posts SET search_vector =
  to_tsvector('english', title || ' ' || content);

-- Create GIN index
CREATE INDEX idx_posts_search ON posts USING GIN(search_vector);

-- Search
SELECT title, ts_rank(search_vector, query) AS rank
FROM posts, to_tsquery('english', 'react & typescript') query
WHERE search_vector @@ query
ORDER BY rank DESC;
```

### Common Table Expressions (CTEs)

```sql
-- Readable, composable queries
WITH active_users AS (
  SELECT id, name
  FROM users
  WHERE created_at > NOW() - INTERVAL '30 days'
),
user_posts AS (
  SELECT au.name, COUNT(p.id) as post_count
  FROM active_users au
  LEFT JOIN posts p ON au.id = p.author_id
  GROUP BY au.name
)
SELECT * FROM user_posts WHERE post_count > 0 ORDER BY post_count DESC;
```

---

## Key Takeaways

> [!abstract] Summary
> - Know the **four CRUD operations**: SELECT, INSERT, UPDATE, DELETE
> - Master **JOINs**: INNER (matching), LEFT (all left + matching right), FULL (everything)
> - Create **indexes** on columns used in WHERE, JOIN, and ORDER BY
> - Use **transactions** for multi-step operations that must be atomic
> - Use `EXPLAIN ANALYZE` to debug slow queries
> - Lean on your ORM for standard CRUD; drop to raw SQL for complex queries
> - PostgreSQL extras: `ILIKE`, `RETURNING`, full-text search, CTEs
