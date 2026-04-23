# 06. Performance Tuning

## 🔍 What is it?
Performance tuning means making queries and database operations faster and more efficient.

## 🤔 Why do we need it?
Slow queries can make apps feel broken. Tuning helps keep systems responsive.

## 🏠 Real-life analogy
It is like organizing a store so customers find items quickly instead of searching every shelf.

## ⚙️ How does it work?
1. Find slow queries.
2. Check the query plan.
3. Add or improve indexes.
4. Avoid unnecessary data.

```mermaid
flowchart LR
  A[Slow query] --> B[EXPLAIN]
  B --> C[Index or query fix]
  C --> D[Faster result]
```

## 💻 SQL Example
### Sample data before the query
| id | email |
|---:|---|
| 1 | asha@example.com |

### Wrong query
```sql
-- WRONG: selecting every column and scanning without an index can be slow
SELECT * FROM users WHERE email = 'asha@example.com';
```

### Correct query
```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(100) NOT NULL,
    full_name VARCHAR(50) NOT NULL,
    INDEX idx_email (email)
);

INSERT INTO users (id, email, full_name) VALUES (1, 'asha@example.com', 'Asha');

EXPLAIN
SELECT id, email, full_name
FROM users
WHERE email = 'asha@example.com';
```

### Expected output
| optimization | benefit |
|---|---|
| index on email | faster search |
| no SELECT * | less data transferred |
| EXPLAIN | check plan before tuning |

## 🔴 Common Mistakes
- Using `SELECT *` everywhere.
- Ignoring `EXPLAIN`.
- Adding too many indexes.
- Fixing symptoms instead of the query itself.

## ✅ Best Practices
- Measure before changing things.
- Index the right columns.
- Select only needed columns.
- Watch for the N+1 query problem.

## 🧠 When to use it?
Use performance tuning when queries slow down pages, reports, or APIs.

## 🔗 Related concepts
- [Indexes](../08-advanced-sql/02-indexes.md)
- [Workbench](01-mysql-workbench.md)
- [Backup and restore](03-backup-and-restore.md)

## 📝 Quick Revision
- Tuning makes MySQL faster.
- `EXPLAIN` shows the query plan.
- Indexes help a lot, but not everywhere.
- Avoid `SELECT *` in production.
- Measure before and after changes.

## 🎯 Interview Questions
1. What is performance tuning? - Improving query and database speed.
2. What does `EXPLAIN` do? - It shows how MySQL will run a query.
3. Why avoid `SELECT *`? - It returns extra data.
4. What is the N+1 problem? - Many small queries instead of one efficient query.
