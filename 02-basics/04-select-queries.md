# 04. Select Queries

## 🔍 What is it?
`SELECT` reads data from a table.

## 🤔 Why do we need it?
Reading data is the most common database task. We use `SELECT` to view, search, compare, and report information.

## 🏠 Real-life analogy
`SELECT` is like opening a file cabinet and asking for only the pages we need instead of carrying the whole cabinet away.

## ⚙️ How does it work?
1. Tell MySQL which table to read.
2. Choose all columns or only some columns.
3. Optionally rename columns with aliases.
4. Use expressions to calculate values.

```mermaid
flowchart LR
  A[Table] --> B[SELECT columns]
  B --> C[Optional alias]
  C --> D[Result set]
```

## 💻 SQL Example
### Sample data before the query
| id | product_name | price | quantity |
|---:|---|---:|---:|
| 1 | Pen | 1.50 | 10 |
| 2 | Chair | 49.99 | 2 |
| 3 | Book | 12.00 | 5 |

### Wrong query
```sql
-- WRONG: selecting everything when we only need a few columns is wasteful
SELECT * FROM products;
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE products (
    id INT PRIMARY KEY,
    product_name VARCHAR(50) NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    quantity INT NOT NULL
);

-- Insert rows
INSERT INTO products (id, product_name, price, quantity) VALUES
(1, 'Pen', 1.50, 10),
(2, 'Chair', 49.99, 2),
(3, 'Book', 12.00, 5);

-- Select only the columns we want
SELECT
    id,
    product_name AS item_name,
    price,
    quantity,
    price * quantity AS total_value
FROM products;
```

### Expected output
| id | item_name | price | quantity | total_value |
|---:|---|---:|---:|---:|
| 1 | Pen | 1.50 | 10 | 15.00 |
| 2 | Chair | 49.99 | 2 | 99.98 |
| 3 | Book | 12.00 | 5 | 60.00 |

## 🔴 Common Mistakes
- Using `SELECT *` when only a few columns are needed.
- Forgetting aliases when the column name is unclear.
- Assuming `SELECT` changes the data.
- Forgetting that expressions can create new values.

## ✅ Best Practices
- Select only the columns you need.
- Use `AS` to make results easy to read.
- Use expressions for quick calculations.
- Keep query output small and useful.

## 🧠 When to use it?
Use `SELECT` any time you want to view data, build reports, or feed data into an app or dashboard.

## 🔗 Related concepts
- [Insert data](03-insert-data.md)
- [Where clause](../03-filtering-and-sorting/01-where-clause.md)
- [Select from multiple tables preview](../05-joins/01-what-are-joins.md)

## 📝 Quick Revision
- `SELECT` reads data.
- `*` means all columns.
- `AS` creates an alias.
- Expressions can calculate new values.
- Always choose only the columns you need.

## 🎯 Interview Questions
1. What does `SELECT` do? - It reads data from a table.
2. Why avoid `SELECT *`? - It can return unnecessary data.
3. What is an alias? - A temporary name for a column or table.
4. Can `SELECT` do calculations? - Yes, with expressions like `price * quantity`.
