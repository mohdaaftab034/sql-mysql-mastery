# 05. FULL OUTER JOIN

## 🔍 What is it?
A full outer join returns all rows from both tables, matching rows where possible.

## 🤔 Why do we need it?
Sometimes we want every record from both sides, even when one side has no match.

## 🏠 Real-life analogy
It is like merging two guest lists and keeping every name from both lists.

## ⚙️ How does it work?
1. Match rows between tables.
2. Keep unmatched left rows.
3. Keep unmatched right rows.
4. Combine the results.

```mermaid
flowchart LR
  A[Left table] --> C[Full outer join logic]
  B[Right table] --> C
  C --> D[All rows from both tables]
```

## 💻 SQL Example
### Sample data before the query
Customers
| id | customer_name |
|---:|---|
| 1 | Asha |
| 2 | Ben |

Orders
| id | customer_id | total |
|---:|---:|---:|
| 10 | 1 | 100 |
| 11 | 3 | 250 |

### Wrong query
```sql
-- WRONG: MySQL does not support FULL OUTER JOIN directly
SELECT * FROM customers FULL OUTER JOIN orders ON customers.id = orders.customer_id;
```

### Correct query
```sql
-- Create tables
CREATE TABLE customers (
    id INT PRIMARY KEY,
    customer_name VARCHAR(50) NOT NULL
);

CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    total DECIMAL(10, 2) NOT NULL
);

-- Insert rows
INSERT INTO customers (id, customer_name) VALUES
(1, 'Asha'),
(2, 'Ben');

INSERT INTO orders (id, customer_id, total) VALUES
(10, 1, 100.00),
(11, 3, 250.00);

-- Simulate full outer join with UNION of left and right joins
SELECT customers.id, customers.customer_name, orders.total
FROM customers
LEFT JOIN orders ON customers.id = orders.customer_id
UNION
SELECT customers.id, customers.customer_name, orders.total
FROM customers
RIGHT JOIN orders ON customers.id = orders.customer_id;
```

### Expected output
| id | customer_name | total |
|---:|---|---:|
| 1 | Asha | 100.00 |
| 2 | Ben | NULL |
| NULL | NULL | 250.00 |

## 🔴 Common Mistakes
- Assuming MySQL has a built-in full outer join.
- Forgetting to use `UNION` to combine both sides.
- Not understanding why two joins are needed.
- Expecting one simple keyword to solve it.

## ✅ Best Practices
- Use `LEFT JOIN` and `RIGHT JOIN` together when needed.
- Be clear about duplicates when combining results.
- Document the intent in the query comments.
- Check output carefully for unmatched rows.

## 🧠 When to use it?
Use this when you need every row from both tables, such as reconciliation or matching data from two sources.

## 🔗 Related concepts
- [Left join](03-left-join.md)
- [Right join](04-right-join.md)
- [Multiple joins](08-multiple-joins.md)

## 📝 Quick Revision
- MySQL does not support full outer join directly.
- Use `LEFT JOIN UNION RIGHT JOIN` to simulate it.
- It keeps all rows from both tables.
- Unmatched rows show `NULL` on one side.
- It is useful for reconciliation tasks.

## 🎯 Interview Questions
1. Does MySQL support full outer join directly? - No.
2. How can we simulate it? - With `LEFT JOIN` and `RIGHT JOIN` combined by `UNION`.
3. What rows are kept? - All rows from both tables.
4. When is it useful? - When comparing two data sources.
