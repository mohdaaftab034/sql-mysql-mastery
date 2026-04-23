# 02. Data Types

## 🔍 What is it?
A data type tells MySQL what kind of value a column can store, like a number, text, or date.

## 🤔 Why do we need it?
Correct data types save space, keep data accurate, and help MySQL work faster.

## 🏠 Real-life analogy
A data type is like choosing the right box. You would not put a bicycle in a pencil box, and you would not store a date in a money field.

## ⚙️ How does it work?
1. Pick the kind of value.
2. Choose the smallest type that fits.
3. MySQL stores and checks values using that rule.

```mermaid
flowchart TB
  A[Choose value type] --> B[Number]
  A --> C[Text]
  A --> D[Date or time]
  A --> E[Boolean-like]
```

## 💻 SQL Example
### Sample data before the query
| id | product_name | stock | price | active | created_at |
|---:|---|---:|---:|---:|---|
| 1 | Pen | 100 | 1.50 | 1 | 2026-01-01 |
| 2 | Chair | 20 | 49.99 | 1 | 2026-01-02 |

### Wrong query
```sql
-- WRONG: using a text type for a number breaks calculations later
CREATE TABLE bad_products (
    price VARCHAR(20)
);
```

### Correct query
```sql
-- Create a table with proper data types
CREATE TABLE products (
    id INT PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    stock INT NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    active TINYINT(1) NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Insert sample rows
INSERT INTO products (id, product_name, stock, price, active, created_at) VALUES
(1, 'Pen', 100, 1.50, 1, '2026-01-01 10:00:00'),
(2, 'Chair', 20, 49.99, 1, '2026-01-02 11:30:00');

-- Read the data
SELECT
    id,
    product_name,
    stock,
    price,
    active,
    created_at
FROM products;
```

### Expected output
| id | product_name | stock | price | active | created_at |
|---:|---|---:|---:|---:|---|
| 1 | Pen | 100 | 1.50 | 1 | 2026-01-01 10:00:00 |
| 2 | Chair | 20 | 49.99 | 1 | 2026-01-02 11:30:00 |

## 🔴 Common Mistakes
- Using `VARCHAR` for money or numbers.
- Choosing a very large type when a small one is enough.
- Storing dates as plain text.
- Forgetting that MySQL uses `TINYINT(1)` for boolean-like values.

## ✅ Best Practices
- Use `INT` for whole numbers.
- Use `DECIMAL` for money.
- Use `VARCHAR` for normal text.
- Use `DATE`, `DATETIME`, or `TIMESTAMP` for time data.

## 🧠 When to use it?
Use data types every time you create a table. The column type should match the real value you want to store.

## 🔗 Related concepts
- [Creating databases and tables](01-creating-databases-and-tables.md)
- [Insert data](03-insert-data.md)
- [Date and time functions](../04-functions/05-date-and-time-functions.md)

## 📝 Quick Revision
- Data types define what a column can store.
- Pick types that match the data.
- `DECIMAL` is good for money.
- `VARCHAR` is good for text.
- Dates should use date/time types, not plain text.

## 🎯 Interview Questions
1. Why use `DECIMAL` for money? - It keeps exact values better than floating point types.
2. What does `VARCHAR` store? - Variable-length text.
3. What is the MySQL boolean type? - Usually `TINYINT(1)`.
4. Why are data types important? - They save space and protect data quality.
