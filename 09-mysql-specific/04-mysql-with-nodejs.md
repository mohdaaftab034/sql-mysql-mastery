# 04. MySQL with Node.js

## 🔍 What is it?
This shows how to connect MySQL to a Node.js app and run queries safely.

## 🤔 Why do we need it?
Many web apps use Node.js for the server and MySQL for the database.

## 🏠 Real-life analogy
Node.js is the receptionist and MySQL is the filing room. The receptionist asks for data and gets it back.

## ⚙️ How does it work?
1. Install `mysql2`.
2. Create a connection pool.
3. Use prepared statements.
4. Build APIs on top of the database.

```mermaid
flowchart LR
  A[Node.js app] --> B[mysql2 pool]
  B --> C[MySQL server]
```

## 💻 SQL Example
### Sample data before the query
| id | full_name |
|---:|---|
| 1 | Asha |

### Wrong query
```sql
-- WRONG: string building can lead to SQL injection
SELECT * FROM users WHERE id = '1 OR 1=1';
```

### Correct query
```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    full_name VARCHAR(50) NOT NULL
);

INSERT INTO users (id, full_name) VALUES (1, 'Asha');

-- Example safe Node.js query using a placeholder
-- const [rows] = await pool.execute('SELECT id, full_name FROM users WHERE id = ?', [1]);
```

### Expected output
| id | full_name |
|---:|---|
| 1 | Asha |

## 🔴 Common Mistakes
- Concatenating user input into SQL strings.
- Opening one connection for every request.
- Forgetting to handle errors.
- Skipping prepared statements.

## ✅ Best Practices
- Use a connection pool.
- Use placeholders like `?`.
- Keep SQL separate from business logic when possible.
- Return only the columns needed by the API.

## 🧠 When to use it?
Use this when building Express.js APIs, dashboards, or backend services in Node.js.

## 🔗 Related concepts
- [User management](02-user-management.md)
- [Backup and restore](03-backup-and-restore.md)
- [MySQL with Python](05-mysql-with-python.md)

## 📝 Quick Revision
- `mysql2` is the common Node.js package.
- Use a pool for performance.
- Prepared statements are safer.
- Never trust raw input.
- This is common in Express apps.

## 🎯 Interview Questions
1. What package is commonly used? - `mysql2`.
2. Why use prepared statements? - To reduce SQL injection risk.
3. What is a connection pool? - A reusable set of database connections.
4. Why avoid string concatenation? - It is unsafe.
