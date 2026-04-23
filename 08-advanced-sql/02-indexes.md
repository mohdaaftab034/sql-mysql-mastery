# 02. Indexes

## 🔍 What is it?
An index is a data structure that helps MySQL find rows faster.

## 🤔 Why do we need it?
Without an index, MySQL may read many rows one by one. An index reduces search time on large tables.

## 🏠 Real-life analogy
An index is like the back of a textbook where you look up a topic and jump straight to the page.

## ⚙️ How does it work?
1. MySQL builds a lookup structure.
2. It stores sorted references to rows.
3. Queries can jump to the right place faster.
4. Too many indexes can slow writes.

```mermaid
flowchart LR
  A[Query] --> B[Index lookup]
  B --> C[Matching rows]
```

## 💻 SQL Example
### Sample data before the query
| id | email |
|---:|---|
| 1 | asha@example.com |
| 2 | ben@example.com |

### Wrong query
```sql
-- WRONG: searching a large table without an index can be slow
SELECT * FROM users WHERE email = 'asha@example.com';
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(100) NOT NULL,
    full_name VARCHAR(50) NOT NULL
);

INSERT INTO users (id, email, full_name) VALUES
(1, 'asha@example.com', 'Asha'),
(2, 'ben@example.com', 'Ben');

-- Add an index on the email column
CREATE INDEX idx_users_email ON users(email);

-- Search faster with the indexed column
SELECT id, email, full_name
FROM users
WHERE email = 'asha@example.com';
```

### Expected output
| id | email | full_name |
|---:|---|---|
| 1 | asha@example.com | Asha |

## 🔴 Common Mistakes
- Adding indexes to every column.
- Forgetting that indexes take storage.
- Using the wrong column order in composite indexes.
- Not checking whether the index is actually used.

## ✅ Best Practices
- Index columns used in search and joins.
- Keep index count reasonable.
- Use `EXPLAIN` to inspect query plans.
- Choose composite index order carefully.

## 🧠 When to use it?
Use indexes on columns that are searched, joined, or sorted often.

## 🔗 Related concepts
- [Views](01-views.md)
- [Performance tuning](../09-mysql-specific/06-performance-tuning.md)
- [Joins](../05-joins/01-what-are-joins.md)

## 📝 Quick Revision
- Indexes speed up reads.
- They help searches and joins.
- Too many indexes hurt writes.
- Composite index order matters.
- `EXPLAIN` helps check usage.

## 🎯 Interview Questions
1. What is an index? - A structure that helps MySQL find rows faster.
2. Does an index always help? - No, it can slow inserts and updates.
3. What does `EXPLAIN` do? - It shows the query plan.
4. What is a composite index? - An index on more than one column.
