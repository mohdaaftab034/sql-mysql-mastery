# 06. EXISTS and NOT EXISTS

## 🔍 What is it?
`EXISTS` checks whether a subquery returns any rows. `NOT EXISTS` checks that it returns none.

## 🤔 Why do we need it?
These operators help us test whether matching records exist, which is useful for filtering parent rows.

## 🏠 Real-life analogy
It is like asking, "Does this student have any submitted homework?" If yes, we keep the student. If no, we may flag the missing work.

## ⚙️ How does it work?
1. The subquery runs.
2. If it finds at least one row, `EXISTS` is true.
3. If it finds no rows, `NOT EXISTS` is true.
4. The outer query uses that result to filter.

```mermaid
flowchart LR
  A[Subquery finds rows?] --> B{Yes or no}
  B -->|Yes| C[EXISTS = true]
  B -->|No| D[NOT EXISTS = true]
```

## 💻 SQL Example
### Sample data before the query
Customers
| id | customer_name |
|---:|---|
| 1 | Asha |
| 2 | Ben |

Orders
| id | customer_id |
|---:|---:|
| 10 | 1 |

### Wrong query
```sql
-- WRONG: IN is not always the best choice for existence checks
SELECT customer_name FROM customers WHERE id IN (SELECT customer_id FROM orders);
```

### Correct query
```sql
-- Create tables from scratch
CREATE TABLE customers (
    id INT PRIMARY KEY,
    customer_name VARCHAR(50) NOT NULL
);

CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_id INT NOT NULL
);

-- Insert rows
INSERT INTO customers (id, customer_name) VALUES
(1, 'Asha'),
(2, 'Ben');

INSERT INTO orders (id, customer_id) VALUES
(10, 1);

-- Find customers who have at least one order
SELECT customer_name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
```

### Expected output
| customer_name |
|---|
| Asha |

## 🔴 Common Mistakes
- Using `EXISTS` when `JOIN` is clearer.
- Forgetting that only existence matters, not the selected columns.
- Not understanding `NOT EXISTS` for unmatched rows.
- Assuming it always behaves like `IN`.

## ✅ Best Practices
- Use `SELECT 1` inside `EXISTS` for clarity.
- Use `NOT EXISTS` for missing related rows.
- Consider it for large sets where existence is the only question.
- Keep the correlated condition simple.

## 🧠 When to use it?
Use `EXISTS` when you only need to know whether related rows exist, especially in parent-child data.

## 🔗 Related concepts
- [Subquery in WHERE](03-subquery-in-where.md)
- [Correlated subqueries](05-correlated-subqueries.md)
- [Left join](../05-joins/03-left-join.md)

## 📝 Quick Revision
- `EXISTS` checks if rows exist.
- `NOT EXISTS` checks if rows do not exist.
- It is often used with correlated subqueries.
- `SELECT 1` is a common pattern.
- It is good for parent-child checks.

## 🎯 Interview Questions
1. What does `EXISTS` do? - It checks whether the subquery returns any rows.
2. What does `NOT EXISTS` do? - It checks that the subquery returns no rows.
3. What is a common use case? - Finding rows that have related records or do not have them.
4. Why use `SELECT 1`? - Because only existence matters.
