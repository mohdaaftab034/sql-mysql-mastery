# 03. What Is MySQL?

## 🔍 What is it?
MySQL is a database management system. It is one software that understands SQL and helps us store and manage data.

## 🤔 Why do we need it?
SQL is the language, but we still need software that runs the database. MySQL is one of the most popular choices because it is free, fast, and widely supported.

## 🏠 Real-life analogy
If SQL is the language, MySQL is the office worker who knows how to read that language and fetch the right files from the cabinet.

## ⚙️ How does it work?
1. We write SQL.
2. MySQL receives the query.
3. It checks the tables and data.
4. It returns the result or makes the change.

```mermaid
flowchart LR
  A[SQL query] --> B[MySQL server]
  B --> C[Tables and indexes]
  C --> D[Result set]
```

## 💻 SQL Example
### Sample data before the query
| id | company_name | city |
|---:|---|---|
| 1 | Alpha Tech | New York |
| 2 | Bright Store | London |
| 3 | Cloud Cafe | Tokyo |

### Wrong query
```sql
-- WRONG: MySQL is not the same as SQL syntax
SELECT MySQL FROM companies;
```

### Correct query
```sql
-- Create a table from scratch
CREATE TABLE companies (
    id INT PRIMARY KEY,
    company_name VARCHAR(100) NOT NULL,
    city VARCHAR(50) NOT NULL
);

-- Insert sample rows
INSERT INTO companies (id, company_name, city) VALUES
(1, 'Alpha Tech', 'New York'),
(2, 'Bright Store', 'London'),
(3, 'Cloud Cafe', 'Tokyo');

-- Read the data
SELECT
    id,
    company_name,
    city
FROM companies;
```

### Expected output
| id | company_name | city |
|---:|---|---|
| 1 | Alpha Tech | New York |
| 2 | Bright Store | London |
| 3 | Cloud Cafe | Tokyo |

## 🔴 Common Mistakes
- Mixing up SQL and MySQL.
- Thinking MySQL is the only database that exists.
- Using reserved words as table names.
- Forgetting that MySQL is software, not just a file format.

## ✅ Best Practices
- Learn SQL first, then the MySQL-specific features.
- Use MySQL Workbench for visual management.
- Keep your schema simple when you are learning.
- Test with sample data before working on real data.

## 🧠 When to use it?
Use MySQL when you need a reliable relational database for web apps, small to medium systems, APIs, and learning SQL.

## 🔗 Related concepts
- [What is SQL?](02-what-is-sql.md)
- [SQL vs NoSQL](04-sql-vs-nosql.md)
- [MySQL installation setup](05-mysql-installation-setup.md)

## 📝 Quick Revision
- MySQL is database software.
- SQL is the language MySQL understands.
- MySQL is free, fast, and popular.
- It stores structured data in tables.
- It is widely used in real products.

## 🎯 Interview Questions
1. What is MySQL? - A database management system that understands SQL.
2. Is MySQL the same as SQL? - No, SQL is the language and MySQL is the software.
3. Why is MySQL popular? - It is free, fast, and widely used.
4. Name a company that uses MySQL. - Many companies use it, including large internet businesses.
