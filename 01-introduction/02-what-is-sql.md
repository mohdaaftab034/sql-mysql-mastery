# 02. What Is SQL?

## 🔍 What is it?
SQL means Structured Query Language. It is the language we use to ask a database for data or tell it to change data.

## 🤔 Why do we need it?
We need SQL because databases do not understand plain English. SQL gives us a simple, standard way to create, read, update, and delete data.

## 🏠 Real-life analogy
SQL is like the language we use to speak to a librarian. We ask, "Show me books about history," and the librarian brings back the right books. SQL does the same thing for data.

## ⚙️ How does it work?
1. We write a SQL statement.
2. MySQL reads the statement.
3. MySQL finds the matching data or performs the change.
4. MySQL sends the result back.

```mermaid
flowchart LR
  A[We write SQL] --> B[MySQL reads it]
  B --> C[Database works]
  C --> D[Result comes back]
```

## 💻 SQL Example
### Sample data before the query
| id | title | price |
|---:|---|---:|
| 1 | Keyboard | 25.00 |
| 2 | Mouse | 15.00 |
| 3 | Monitor | 180.00 |

### Wrong query
```sql
-- WRONG: SQL is not a database name
SELECT * FROM SQL;
```

### Correct query
```sql
-- Create a table from scratch
CREATE TABLE products (
    id INT PRIMARY KEY,
    title VARCHAR(50) NOT NULL,
    price DECIMAL(10, 2) NOT NULL
);

-- Add sample rows
INSERT INTO products (id, title, price) VALUES
(1, 'Keyboard', 25.00),
(2, 'Mouse', 15.00),
(3, 'Monitor', 180.00);

-- Read data with SQL
SELECT
    id,
    title,
    price
FROM products
WHERE price > 20;
```

### Expected output
| id | title | price |
|---:|---|---:|
| 1 | Keyboard | 25.00 |
| 3 | Monitor | 180.00 |

## 🔴 Common Mistakes
- Saying SQL is a database.
- Forgetting that SQL is a language, not software.
- Writing `select` in the wrong table without checking names.
- Skipping the `WHERE` clause when filtering data.

## ✅ Best Practices
- Use uppercase for SQL keywords like `SELECT` and `FROM`.
- Keep table and column names lowercase and snake_case.
- Test queries on small sample data first.
- Read the result before changing data.

## 🧠 When to use it?
Use SQL whenever you need to work with structured data in apps, websites, business systems, dashboards, and data analysis.

## 🔗 Related concepts
- [What is a database?](01-what-is-a-database.md)
- [What is MySQL?](03-what-is-mysql.md)
- [SQL vs NoSQL](04-sql-vs-nosql.md)

## 📝 Quick Revision
- SQL is a language for databases.
- SQL helps us create, read, update, and delete data.
- MySQL understands SQL.
- SQL keywords are usually written in uppercase.
- SQL is used in almost every data-driven system.

## 🎯 Interview Questions
1. What does SQL stand for? - Structured Query Language.
2. Is SQL a database? - No, it is a language.
3. What can SQL do? - Create, read, update, and delete data.
4. Where is SQL used? - In apps, websites, analytics, and business systems.
