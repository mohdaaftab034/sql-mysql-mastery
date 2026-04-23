# 03. Subquery in WHERE

## 🔍 What is it?
A subquery in `WHERE` filters rows using the result from another query.

## 🤔 Why do we need it?
We use it when the filter depends on another calculation, such as finding values above average.

## 🏠 Real-life analogy
It is like asking, "Show me students who scored above the class average." We first find the average, then filter the list.

## ⚙️ How does it work?
1. Run the inner query.
2. Use its result in the outer query.
3. Return only matching rows.

```mermaid
flowchart LR
  A[Inner query result] --> B[WHERE condition]
  B --> C[Filtered rows]
```

## 💻 SQL Example
### Sample data before the query
| id | customer_name | total_spent |
|---:|---|---:|
| 1 | Asha | 300 |
| 2 | Ben | 100 |
| 3 | Carlos | 200 |

### Wrong query
```sql
-- WRONG: this compares each row to an undefined average value
SELECT customer_name FROM customers WHERE total_spent > average;
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE customers (
    id INT PRIMARY KEY,
    customer_name VARCHAR(50) NOT NULL,
    total_spent DECIMAL(10, 2) NOT NULL
);

-- Insert rows
INSERT INTO customers (id, customer_name, total_spent) VALUES
(1, 'Asha', 300.00),
(2, 'Ben', 100.00),
(3, 'Carlos', 200.00);

-- Find customers who spent more than the average
SELECT customer_name, total_spent
FROM customers
WHERE total_spent > (
    SELECT AVG(total_spent)
    FROM customers
);
```

### Expected output
| customer_name | total_spent |
|---|---:|
| Asha | 300.00 |

## 🔴 Common Mistakes
- Forgetting the inner query parentheses.
- Using the wrong aggregate.
- Rewriting the logic with too much complexity.
- Confusing the outer table with the inner one.

## ✅ Best Practices
- Make the inner query simple.
- Test the subquery result alone first.
- Use this pattern for value-based filtering.
- Use clear aliases when needed.

## 🧠 When to use it?
Use it when you need to filter one table based on a summary or list from another query.

## 🔗 Related concepts
- [What is a subquery?](01-what-is-a-subquery.md)
- [Subquery in FROM](04-subquery-in-from.md)
- [EXISTS and NOT EXISTS](06-exists-and-not-exists.md)

## 📝 Quick Revision
- Subqueries in `WHERE` filter rows.
- The inner query runs first.
- Useful for above-average or matching-list logic.
- Keep the logic simple.
- Test the inner query alone.

## 🎯 Interview Questions
1. What is a subquery in `WHERE` used for? - It filters rows using another query result.
2. Can it use aggregates? - Yes.
3. What is a common use case? - Finding values above average.
4. Should the inner query be tested first? - Yes.
