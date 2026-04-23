# 04. Subquery in FROM

## 🔍 What is it?
A subquery in `FROM` creates a temporary result set that acts like a table.

## 🤔 Why do we need it?
We use it when we want to build a smaller result first and then work with it.

## 🏠 Real-life analogy
It is like making a summary sheet first and then using that sheet in a bigger report.

## ⚙️ How does it work?
1. The subquery runs.
2. Its result becomes a temporary table.
3. The outer query reads from it.
4. The temporary table must have an alias.

```mermaid
flowchart LR
  A[Subquery result] --> B[Temp table with alias]
  B --> C[Outer query]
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
-- WRONG: a derived table in FROM must have an alias
SELECT * FROM (SELECT city, SUM(order_amount) AS total_sales FROM orders GROUP BY city);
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

-- Use a subquery as a temporary table
SELECT
    t.city,
    t.total_sales
FROM (
    SELECT city, SUM(order_amount) AS total_sales
    FROM orders
    GROUP BY city
) AS t;
```

### Expected output
| city | total_sales |
|---|---:|
| Delhi | 300.00 |
| London | 150.00 |

## 🔴 Common Mistakes
- Forgetting the alias.
- Making the subquery too complex.
- Not understanding the temporary-table idea.
- Using this when a direct query is enough.

## ✅ Best Practices
- Alias the derived table clearly.
- Use this for grouped or filtered summaries.
- Keep the subquery readable.
- Test the subquery alone before wrapping it.

## 🧠 When to use it?
Use it when you need a temporary result for later calculations or grouping.

## 🔗 Related concepts
- [What is a subquery?](01-what-is-a-subquery.md)
- [GROUP BY and HAVING](../04-functions/02-group-by-and-having.md)
- [CTEs](../08-advanced-sql/07-common-table-expressions.md)

## 📝 Quick Revision
- A subquery in `FROM` behaves like a temporary table.
- It must have an alias.
- It is useful for layered queries.
- It can make grouped logic easier.
- Test the subquery first.

## 🎯 Interview Questions
1. What is a derived table? - A subquery used in `FROM` like a temporary table.
2. Why do we need an alias? - MySQL requires it for the temporary table.
3. When is this useful? - For intermediate calculations.
4. What should we do first? - Test the subquery by itself.
