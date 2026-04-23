# 03. LEFT JOIN

## 🔍 What is it?
`LEFT JOIN` returns all rows from the left table and matching rows from the right table.

## 🤔 Why do we need it?
We use it when we want to keep all main records, even if the related data is missing.

## 🏠 Real-life analogy
It is like a class list with attendance. We keep every student name, even if some students were absent.

## ⚙️ How does it work?
1. Start with the left table.
2. Match rows from the right table.
3. Put `NULL` where there is no match.
4. Return every left row.

```mermaid
flowchart LR
  A[Left table] --> C[Left join]
  B[Right table] --> C
  C --> D[All left rows + matches]
```

## 💻 SQL Example
### Sample data before the query
Customers
| id | customer_name |
|---:|---|
| 1 | Asha |
| 2 | Ben |
| 3 | Carlos |

Orders
| id | customer_id | total |
|---:|---:|---:|
| 10 | 1 | 100 |
| 11 | 2 | 200 |

### Wrong query
```sql
-- WRONG: inner join would drop customers without orders
SELECT * FROM customers JOIN orders ON customers.id = orders.customer_id;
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
(2, 'Ben'),
(3, 'Carlos');

INSERT INTO orders (id, customer_id, total) VALUES
(10, 1, 100.00),
(11, 2, 200.00);

-- Keep all customers, even without orders
SELECT
    customers.id,
    customers.customer_name,
    orders.total
FROM customers
LEFT JOIN orders ON customers.id = orders.customer_id;
```

### Expected output
| id | customer_name | total |
|---:|---|---:|
| 1 | Asha | 100.00 |
| 2 | Ben | 200.00 |
| 3 | Carlos | NULL |

## 🔴 Common Mistakes
- Using `INNER JOIN` when all left rows are needed.
- Forgetting that missing right values become `NULL`.
- Reversing the join direction in your head.
- Not using aliases.

## ✅ Best Practices
- Use `LEFT JOIN` for optional relationships.
- Use `WHERE right_table.id IS NULL` to find no-match rows.
- Read the query from the left table first.
- Check where `NULL` appears.

## 🧠 When to use it?
Use `LEFT JOIN` when the left side is the main list, like customers, products, or employees.

## 🔗 Related concepts
- [Inner join](02-inner-join.md)
- [Right join](04-right-join.md)
- [Full outer join](05-full-outer-join.md)

## 📝 Quick Revision
- `LEFT JOIN` keeps all left rows.
- Missing right data becomes `NULL`.
- It is useful for finding gaps.
- `WHERE right.id IS NULL` finds no matches.
- The left table controls the result size.

## 🎯 Interview Questions
1. What does `LEFT JOIN` return? - All rows from the left table plus matching right rows.
2. What happens when there is no match? - The right side becomes NULL.
3. How do we find rows with no match? - Use `WHERE right_table.id IS NULL`.
4. When is `LEFT JOIN` useful? - When the left table is the main list.
