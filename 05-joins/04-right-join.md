# 04. RIGHT JOIN

## 🔍 What is it?
`RIGHT JOIN` returns all rows from the right table and matching rows from the left table.

## 🤔 Why do we need it?
It is useful when the right table is the main list. In practice, many people rewrite it as a `LEFT JOIN` for readability.

## 🏠 Real-life analogy
It is the same idea as `LEFT JOIN`, but we are standing on the other side of the table.

## ⚙️ How does it work?
1. Start with the right table.
2. Match rows from the left table.
3. Fill missing left values with `NULL`.
4. Return all right rows.

```mermaid
flowchart LR
  A[Left table] --> C[Right join]
  B[Right table] --> C
  C --> D[All right rows + matches]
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
-- WRONG: a left join would not keep every order row here
SELECT * FROM customers LEFT JOIN orders ON customers.id = orders.customer_id;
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

-- Keep all orders, even if no customer row matches
SELECT
    customers.customer_name,
    orders.id,
    orders.total
FROM customers
RIGHT JOIN orders ON customers.id = orders.customer_id;
```

### Expected output
| customer_name | id | total |
|---|---:|---:|
| Asha | 10 | 100.00 |
| NULL | 11 | 250.00 |

## 🔴 Common Mistakes
- Forgetting that `RIGHT JOIN` is just the mirror of `LEFT JOIN`.
- Using it when `LEFT JOIN` would read better.
- Confusing which table is preserved.
- Not checking null output.

## ✅ Best Practices
- Prefer `LEFT JOIN` when possible for consistency.
- Use `RIGHT JOIN` only when it makes the query easier to read.
- Rewrite it as `LEFT JOIN` if that helps.
- Keep join logic symmetric and clear.

## 🧠 When to use it?
Use `RIGHT JOIN` when the right table is the primary list and the left side may be missing.

## 🔗 Related concepts
- [Left join](03-left-join.md)
- [Full outer join](05-full-outer-join.md)
- [Multiple joins](08-multiple-joins.md)

## 📝 Quick Revision
- `RIGHT JOIN` keeps all right rows.
- Missing left values become `NULL`.
- It is the mirror of `LEFT JOIN`.
- Many developers prefer `LEFT JOIN` instead.
- Use the style that is easiest to read.

## 🎯 Interview Questions
1. What does `RIGHT JOIN` do? - It keeps all rows from the right table.
2. Can it be rewritten? - Yes, as a `LEFT JOIN`.
3. What happens when there is no match? - The left side becomes NULL.
4. Is `RIGHT JOIN` common? - Less common than `LEFT JOIN`.
