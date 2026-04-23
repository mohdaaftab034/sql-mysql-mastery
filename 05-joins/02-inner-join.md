# 02. INNER JOIN

## 🔍 What is it?
`INNER JOIN` returns only rows that match in both tables.

## 🤔 Why do we need it?
We use it when we only care about records that exist on both sides, such as orders that belong to real customers.

## 🏠 Real-life analogy
It is like a Venn diagram overlap. Only the shared part stays.

## ⚙️ How does it work?
1. Compare the join columns.
2. Keep rows that match.
3. Drop rows that do not match.
4. Return the combined result.

```mermaid
flowchart LR
  A[Table 1] --> C[Match only]
  B[Table 2] --> C
  C --> D[Inner join result]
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
-- WRONG: this returns all rows from both tables and is not an inner join
SELECT * FROM customers, orders;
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

-- Only matching rows stay
SELECT
    orders.id,
    customers.customer_name,
    orders.total
FROM orders
INNER JOIN customers ON orders.customer_id = customers.id;
```

### Expected output
| id | customer_name | total |
|---:|---|---:|
| 10 | Asha | 100.00 |

## 🔴 Common Mistakes
- Forgetting that non-matching rows disappear.
- Writing the wrong `ON` condition.
- Thinking `JOIN` and `INNER JOIN` are different.
- Expecting rows with no match to show up.

## ✅ Best Practices
- Use `INNER JOIN` for only matched data.
- Add aliases to keep queries readable.
- Check the join key carefully.
- Start with small sample data.

## 🧠 When to use it?
Use `INNER JOIN` when both tables must have a matching record.

## 🔗 Related concepts
- [What are joins?](01-what-are-joins.md)
- [Left join](03-left-join.md)
- [Multiple joins](08-multiple-joins.md)

## 📝 Quick Revision
- `INNER JOIN` keeps only matches.
- `JOIN` means `INNER JOIN` in MySQL.
- Non-matching rows are dropped.
- It is the most common join type.
- Use it when both sides matter.

## 🎯 Interview Questions
1. What does `INNER JOIN` return? - Only matching rows.
2. Is `JOIN` the same as `INNER JOIN`? - Yes, in MySQL.
3. What happens to non-matching rows? - They are removed from the result.
4. When should we use it? - When we need records that exist in both tables.
