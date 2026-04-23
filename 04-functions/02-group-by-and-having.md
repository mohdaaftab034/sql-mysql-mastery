# 02. GROUP BY and HAVING

## 🔍 What is it?
`GROUP BY` groups rows that have the same value. `HAVING` filters groups after grouping.

## 🤔 Why do we need it?
We use grouping when we want summaries by category, like sales by city or students by class.

## 🏠 Real-life analogy
`GROUP BY` is like sorting receipts by category. `HAVING` is like saying, "Show me only categories with more than five receipts."

## ⚙️ How does it work?
1. Filter rows with `WHERE` first.
2. Group matching rows.
3. Apply aggregate functions.
4. Filter grouped results with `HAVING`.

```mermaid
flowchart LR
  A[Rows] --> B[WHERE]
  B --> C[GROUP BY]
  C --> D[Aggregate]
  D --> E[HAVING]
```

## 💻 SQL Example
### Sample data before the query
| id | city | order_amount |
|---:|---|---:|
| 1 | Delhi | 100 |
| 2 | Delhi | 200 |
| 3 | London | 150 |

### Wrong query
```sql
-- WRONG: HAVING is for grouped results, not for simple row filtering
SELECT city, SUM(order_amount)
FROM orders
HAVING city = 'Delhi';
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE orders (
    id INT PRIMARY KEY,
    city VARCHAR(50) NOT NULL,
    order_amount DECIMAL(10, 2) NOT NULL
);

-- Insert rows
INSERT INTO orders (id, city, order_amount) VALUES
(1, 'Delhi', 100.00),
(2, 'Delhi', 200.00),
(3, 'London', 150.00);

-- Group by city and keep only groups with total above 150
SELECT
    city,
    SUM(order_amount) AS total_sales
FROM orders
GROUP BY city
HAVING SUM(order_amount) > 150;
```

### Expected output
| city | total_sales |
|---|---:|
| Delhi | 300.00 |
| London | 150.00 |

## WHERE vs HAVING
| Clause | Works on | Example |
|---|---|---|
| `WHERE` | rows before grouping | `WHERE city = 'Delhi'` |
| `HAVING` | groups after grouping | `HAVING SUM(order_amount) > 150` |

## 🔴 Common Mistakes
- Using `WHERE` with aggregate results.
- Forgetting `GROUP BY` when selecting non-aggregated columns.
- Confusing row filters with group filters.
- Skipping aliases for aggregate values.

## ✅ Best Practices
- Use `WHERE` for rows.
- Use `HAVING` for grouped results.
- Group by every non-aggregated selected column.
- Keep the execution order in mind.

## 🧠 When to use it?
Use `GROUP BY` and `HAVING` for reports by customer, product, city, or any category.

## 🔗 Related concepts
- [Aggregate functions](01-aggregate-functions.md)
- [Order by](../03-filtering-and-sorting/06-order-by.md)
- [Window functions](../08-advanced-sql/06-window-functions.md)

## 📝 Quick Revision
- `GROUP BY` makes groups.
- `HAVING` filters groups.
- `WHERE` filters rows before grouping.
- Aggregates work with grouped data.
- Execution order matters.

## 🎯 Interview Questions
1. What does `GROUP BY` do? - It groups rows with the same value.
2. What does `HAVING` do? - It filters groups.
3. Can `WHERE` replace `HAVING`? - No, not for aggregate results.
4. Which comes first, `WHERE` or `GROUP BY`? - `WHERE` comes first.
