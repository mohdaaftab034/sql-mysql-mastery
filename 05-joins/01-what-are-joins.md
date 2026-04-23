# 01. What Are Joins?

## 🔍 What is it?
A join combines rows from two or more tables based on a related column.

## 🤔 Why do we need it?
We split data into tables to keep it clean. Joins help us bring it back together when we need a complete answer.

## 🏠 Real-life analogy
Joining tables is like combining two spreadsheets: one has customer names, the other has orders. Together, they tell the full story.

## ⚙️ How does it work?
1. Find a shared key, like customer id.
2. Match rows from one table to another.
3. Return combined results.
4. Pick the join type that matches the question.

```mermaid
flowchart LR
  A[Table A] --> C[Join on key]
  B[Table B] --> C
  C --> D[Combined result]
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
| 11 | 2 | 200 |

### Wrong query
```sql
-- WRONG: reading two tables separately does not combine related data
SELECT * FROM customers, orders;
```

### Correct query
```sql
-- Create the tables from scratch
CREATE TABLE customers (
    id INT PRIMARY KEY,
    customer_name VARCHAR(50) NOT NULL
);

CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    total DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customers(id)
);

-- Insert sample rows
INSERT INTO customers (id, customer_name) VALUES
(1, 'Asha'),
(2, 'Ben');

INSERT INTO orders (id, customer_id, total) VALUES
(10, 1, 100.00),
(11, 2, 200.00);

-- Combine the data with a join
SELECT
    orders.id,
    customers.customer_name,
    orders.total
FROM orders
JOIN customers ON orders.customer_id = customers.id;
```

### Expected output
| id | customer_name | total |
|---:|---|---:|
| 10 | Asha | 100.00 |
| 11 | Ben | 200.00 |

## 🔴 Common Mistakes
- Joining tables without a matching key.
- Forgetting the `ON` condition.
- Using the wrong join type.
- Reading the tables as separate islands.

## ✅ Best Practices
- Know the relationship before writing the join.
- Use clear table aliases.
- Test with small sample data.
- Pick the join type based on the question.

## 🧠 When to use it?
Use joins when data is split across tables and you need a combined result.

## 🔗 Related concepts
- [Inner join](02-inner-join.md)
- [Left join](03-left-join.md)
- [Multiple joins](08-multiple-joins.md)

## 📝 Quick Revision
- Joins combine related tables.
- They use matching keys.
- The `ON` clause connects the tables.
- Different joins answer different questions.
- Joins are essential for real database work.

## 🎯 Interview Questions
1. What is a join? - A way to combine rows from related tables.
2. Why do we need joins? - To combine split data into one result.
3. What is the `ON` clause? - It tells MySQL how the tables match.
4. What key is usually used in joins? - A primary key and foreign key pair.
