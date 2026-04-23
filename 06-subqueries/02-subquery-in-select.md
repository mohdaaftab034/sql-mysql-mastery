# 02. Subquery in SELECT

## 🔍 What is it?
A subquery in `SELECT` calculates a value for each row in the result.

## 🤔 Why do we need it?
We use it when we want to show each row plus a related summary value.

## 🏠 Real-life analogy
It is like showing each student and the class average beside their name.

## ⚙️ How does it work?
1. The outer query reads each row.
2. The subquery computes a value.
3. The result is shown as an extra column.

```mermaid
flowchart LR
  A[Outer row] --> B[Subquery value]
  B --> C[Calculated column]
```

## 💻 SQL Example
### Sample data before the query
| id | product_name | price |
|---:|---|---:|
| 1 | Pen | 1.50 |
| 2 | Chair | 49.99 |

### Wrong query
```sql
-- WRONG: a subquery in SELECT must return a single value for each row context
SELECT product_name, (SELECT price FROM products) AS all_prices FROM products;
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
(2, 'Chair', 49.99);

-- Show each product and the average product price
SELECT
    product_name,
    price,
    (SELECT AVG(price) FROM products) AS average_price
FROM products;
```

### Expected output
| product_name | price | average_price |
|---|---:|---:|
| Pen | 1.50 | 25.75 |
| Chair | 49.99 | 25.75 |

## 🔴 Common Mistakes
- Expecting the subquery to return many rows.
- Forgetting that the same subquery result may repeat for each row.
- Using this when a join would be clearer.
- Writing an expensive subquery without need.

## ✅ Best Practices
- Use scalar subqueries in `SELECT` only when the value is truly single.
- Keep the subquery simple.
- Alias calculated columns clearly.
- Use joins if the relationship is direct.

## 🧠 When to use it?
Use it for summary values like average price, max salary, or total orders shown beside each row.

## 🔗 Related concepts
- [What is a subquery?](01-what-is-a-subquery.md)
- [Subquery in WHERE](03-subquery-in-where.md)
- [Aggregate functions](../04-functions/01-aggregate-functions.md)

## 📝 Quick Revision
- Subqueries in `SELECT` add calculated columns.
- They often return one value.
- The same result may appear for every row.
- Alias the result clearly.
- Use it for row plus summary views.

## 🎯 Interview Questions
1. What does a subquery in `SELECT` do? - It adds a calculated value column.
2. Can it return multiple rows? - Usually no, it should return one value in this context.
3. When is it useful? - When showing each row with a summary value.
4. What is a scalar subquery? - A subquery that returns one value.
