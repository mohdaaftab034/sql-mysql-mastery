# 04. SQL vs NoSQL

## 🔍 What is it?
SQL databases store data in tables with rows and columns. NoSQL databases store data in more flexible formats like documents, key-value pairs, or wide columns.

## 🤔 Why do we need it?
Different apps need different styles of storage. Some need strict structure. Some need flexibility and fast scaling.

## 🏠 Real-life analogy
SQL is like a strict office with forms. Every form has fixed fields. NoSQL is like a notebook where you can write different notes on different pages.

## ⚙️ How does it work?
1. SQL databases use tables and relationships.
2. NoSQL databases use document or flexible data models.
3. SQL is great for structured data and complex joins.
4. NoSQL is great when the data shape changes often.

```mermaid
flowchart TB
  A[SQL: tables, rows, columns] --> B[Good for reports and joins]
  C[NoSQL: documents, key-value, wide column] --> D[Good for flexible data and fast growth]
```

## 💻 SQL Example
### Sample data before the query
| id | product_name | category |
|---:|---|---|
| 1 | Laptop | Electronics |
| 2 | Desk | Furniture |
| 3 | Notebook | Stationery |

### Wrong query
```sql
-- WRONG: this query does not help us compare the two ideas well
SELECT * FROM data;
```

### Correct query
```sql
-- Create a table from scratch
CREATE TABLE products (
    id INT PRIMARY KEY,
    product_name VARCHAR(50) NOT NULL,
    category VARCHAR(50) NOT NULL
);

-- Insert sample rows
INSERT INTO products (id, product_name, category) VALUES
(1, 'Laptop', 'Electronics'),
(2, 'Desk', 'Furniture'),
(3, 'Notebook', 'Stationery');

-- Show the structured SQL data
SELECT
    id,
    product_name,
    category
FROM products;
```

### Expected output
| id | product_name | category |
|---:|---|---|
| 1 | Laptop | Electronics |
| 2 | Desk | Furniture |
| 3 | Notebook | Stationery |

## 🔴 Common Mistakes
- Thinking SQL is old and NoSQL is always better.
- Choosing NoSQL just because it sounds modern.
- Using SQL when the data needs strong relationships but not designing tables well.
- Using NoSQL when you need lots of joins and strict rules.

## ✅ Best Practices
- Choose the database based on the problem, not the trend.
- Use SQL for structured business data.
- Use NoSQL for flexible or document-style data.
- Keep your design simple at the start.

## 🧠 When to use it?
Use SQL when you need relationships, transactions, and reports. Use NoSQL when you need flexible document storage or rapidly changing fields.

## 🔗 Related concepts
- [What is a database?](01-what-is-a-database.md)
- [What is SQL?](02-what-is-sql.md)
- [What is MySQL?](03-what-is-mysql.md)

## 📝 Quick Revision
- SQL databases are structured and table-based.
- NoSQL databases are flexible in structure.
- SQL is strong for joins and reporting.
- NoSQL is strong for changing data shapes.
- The right choice depends on the problem.

## 🎯 Interview Questions
1. What is the main difference between SQL and NoSQL? - SQL is structured; NoSQL is more flexible.
2. When should we use SQL? - When we need relationships and strong consistency.
3. When should we use NoSQL? - When the data structure changes often or is document-based.
4. Is SQL better than NoSQL? - Not always; it depends on the use case.
