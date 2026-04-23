# 01. WHERE Clause

## 🔍 What is it?
`WHERE` filters rows. It tells MySQL which records should stay in the result.

## 🤔 Why do we need it?
Without `WHERE`, we get every row. Filtering helps us find only the data we actually need, like one customer, one date, or one price range.

## 🏠 Real-life analogy
`WHERE` is like an Amazon filter. We choose a brand, price range, or rating, and the site hides the rest.

## ⚙️ How does it work?
1. MySQL reads the table.
2. It checks each row against the condition.
3. Matching rows stay.
4. Non-matching rows are skipped.

```mermaid
flowchart LR
  A[Table rows] --> B[WHERE condition]
  B --> C[Keep matching rows]
  B --> D[Skip others]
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
-- WRONG: this brings every row, not just the ones we want
SELECT * FROM products;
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

-- Filter only products with price above 10
SELECT
    id,
    product_name,
    price
FROM products
WHERE price > 10;
```

### Expected output
| id | product_name | price |
|---:|---|---:|
| 2 | Chair | 49.99 |
| 3 | Book | 12.00 |

## 🔴 Common Mistakes
- Forgetting `WHERE` and getting every row.
- Using the wrong column name.
- Comparing text without quotes.
- Thinking `WHERE` changes the table.

## ✅ Best Practices
- Test your filter with a `SELECT` before using it in `UPDATE` or `DELETE`.
- Use clear conditions.
- Quote string values.
- Keep filters simple when learning.

## 🧠 When to use it?
Use `WHERE` whenever you want only certain rows, such as active users, open orders, or recent payments.

## 🔗 Related concepts
- [Comparison operators](02-comparison-operators.md)
- [Logical operators](03-logical-operators.md)
- [Order by](06-order-by.md)

## 📝 Quick Revision
- `WHERE` filters rows.
- It keeps matching rows and skips the rest.
- Use it for search conditions.
- It does not change data.
- It is one of the most important SQL clauses.

## 🎯 Interview Questions
1. What does `WHERE` do? - It filters rows by a condition.
2. Does `WHERE` change data? - No, it only filters output.
3. Can `WHERE` use numbers and text? - Yes.
4. Why is `WHERE` important in `UPDATE` and `DELETE`? - It prevents changing every row by mistake.
