# 05. MySQL with Python

## 🔍 What is it?
This shows how to connect Python to MySQL and run queries safely.

## 🤔 Why do we need it?
Python is popular for automation, data analysis, and backend work, so connecting it to MySQL is very useful.

## 🏠 Real-life analogy
Python is the assistant and MySQL is the data cabinet. Python asks, MySQL answers.

## ⚙️ How does it work?
1. Install the connector.
2. Open a connection.
3. Use parameterized queries.
4. Read the result or update data.

```mermaid
flowchart LR
  A[Python script] --> B[Connector] --> C[MySQL]
```

## 💻 SQL Example
### Sample data before the query
| id | full_name |
|---:|---|
| 1 | Asha |

### Wrong query
```sql
-- WRONG: string interpolation is unsafe
SELECT * FROM users WHERE id = 1 OR 1=1;
```

### Correct query
```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    full_name VARCHAR(50) NOT NULL
);

INSERT INTO users (id, full_name) VALUES (1, 'Asha');

-- Example safe Python query
-- cursor.execute('SELECT id, full_name FROM users WHERE id = %s', (1,))
```

### Expected output
| id | full_name |
|---:|---|
| 1 | Asha |

## 🔴 Common Mistakes
- Building SQL strings by hand.
- Not closing connections.
- Forgetting to commit after writes.
- Using the wrong placeholder style.

## ✅ Best Practices
- Use parameterized queries.
- Close connections and cursors properly.
- Commit writes when needed.
- Use pandas only when you need analysis or reporting.

## 🧠 When to use it?
Use it for scripts, data analysis, ETL jobs, and Python backends.

## 🔗 Related concepts
- [MySQL with Node.js](04-mysql-with-nodejs.md)
- [User management](02-user-management.md)
- [Backup and restore](03-backup-and-restore.md)

## 📝 Quick Revision
- Python can connect to MySQL.
- Use parameterized queries.
- Close resources properly.
- Commit changes when needed.
- It is good for data work and automation.

## 🎯 Interview Questions
1. Which library is commonly used? - `mysql-connector-python`.
2. Why use parameterized queries? - To prevent SQL injection.
3. Why commit changes? - To save inserts and updates.
4. Where is Python + MySQL useful? - Automation, apps, and analysis.
