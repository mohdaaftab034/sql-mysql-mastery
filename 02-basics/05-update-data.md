# 05. Update Data

## 🔍 What is it?
`UPDATE` changes existing rows in a table.

## 🤔 Why do we need it?
Real data changes all the time. People move, prices change, and records need corrections.

## 🏠 Real-life analogy
Updating data is like fixing a typo in a paper form instead of throwing the whole form away.

## ⚙️ How does it work?
1. Choose the table.
2. Set the new value.
3. Add `WHERE` so only the right rows change.
4. MySQL updates the matching rows.

```mermaid
flowchart LR
  A[UPDATE table] --> B[SET new values]
  B --> C[WHERE condition]
  C --> D[Changed rows]
```

## 💻 SQL Example
### Sample data before the query
| id | product_name | price |
|---:|---|---:|
| 1 | Pen | 1.50 |
| 2 | Chair | 49.99 |
| 3 | Book | 12.00 |

### Wrong query
```sql
-- WRONG: this updates every row in the table
UPDATE products SET price = 10;
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE products (
    id INT PRIMARY KEY,
    product_name VARCHAR(50) NOT NULL,
    price DECIMAL(10, 2) NOT NULL
);

-- Insert rows
INSERT INTO products (id, product_name, price) VALUES
(1, 'Pen', 1.50),
(2, 'Chair', 49.99),
(3, 'Book', 12.00);

-- Raise the price of the chair only
UPDATE products
SET price = price * 1.10
WHERE id = 2;

SELECT id, product_name, price FROM products;
```

### Expected output
| id | product_name | price |
|---:|---|---:|
| 1 | Pen | 1.50 |
| 2 | Chair | 54.99 |
| 3 | Book | 12.00 |

## 🔴 Common Mistakes
- Forgetting `WHERE`.
- Updating the wrong table.
- Not checking how many rows changed.
- Using the wrong calculation.

## ✅ Best Practices
- Always write `WHERE` unless you truly want every row.
- Test the matching rows with a `SELECT` first.
- Make a backup before large updates.
- Use safe update mode in MySQL Workbench when learning.

## 🧠 When to use it?
Use `UPDATE` when you need to correct, improve, or recalculate existing values.

## 🔗 Related concepts
- [Insert data](03-insert-data.md)
- [Delete data](06-delete-data.md)
- [Where clause](../03-filtering-and-sorting/01-where-clause.md)

## 📝 Quick Revision
- `UPDATE` changes old data.
- Always use `WHERE`.
- You can update multiple columns.
- Calculations can be used in `SET`.
- Test first, then update.

## 🎯 Interview Questions
1. What does `UPDATE` do? - It changes existing rows.
2. Why is `WHERE` important? - It limits which rows are changed.
3. Can we update with math? - Yes, for example `price = price * 1.10`.
4. What is the danger of forgetting `WHERE`? - Every row can be changed.
