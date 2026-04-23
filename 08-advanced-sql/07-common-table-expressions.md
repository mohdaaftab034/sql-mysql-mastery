# 07. Common Table Expressions

## 🔍 What is it?
A common table expression, or CTE, is a named temporary result used inside one query.

## 🤔 Why do we need it?
CTEs make complex queries easier to read and organize.

## 🏠 Real-life analogy
A CTE is like writing a quick note on a sticky paper before using it in a bigger calculation.

## ⚙️ How does it work?
1. Write `WITH`.
2. Give the temporary result a name.
3. Use it in the main query.
4. Optionally chain more CTEs together.

```mermaid
flowchart LR
  A[WITH cte AS (...)] --> B[Main query]
  B --> C[Final result]
```

## 💻 SQL Example
### Sample data before the query
| id | department | salary |
|---:|---|---:|
| 1 | IT | 90000 |
| 2 | IT | 80000 |
| 3 | HR | 70000 |

### Wrong query
```sql
-- WRONG: repeating the same subquery makes the SQL harder to read
SELECT * FROM employees WHERE salary > (SELECT AVG(salary) FROM employees);
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE employees (
    id INT PRIMARY KEY,
    department VARCHAR(50) NOT NULL,
    salary INT NOT NULL
);

INSERT INTO employees (id, department, salary) VALUES
(1, 'IT', 90000),
(2, 'IT', 80000),
(3, 'HR', 70000);

WITH department_avg AS (
    SELECT department, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department
)
SELECT e.id, e.department, e.salary, d.avg_salary
FROM employees e
JOIN department_avg d ON e.department = d.department;
```

### Expected output
| id | department | salary | avg_salary |
|---:|---|---:|---:|
| 1 | IT | 90000 | 85000 |
| 2 | IT | 80000 | 85000 |
| 3 | HR | 70000 | 70000 |

## 🔴 Common Mistakes
- Forgetting that a CTE is temporary.
- Making the CTE name unclear.
- Using CTEs when a simple query is enough.
- Not separating complex logic into readable steps.

## ✅ Best Practices
- Use CTEs to make complex queries easier to read.
- Name them clearly.
- Use multiple CTEs when it improves clarity.
- Consider recursive CTEs for tree-like data.

## 🧠 When to use it?
Use CTEs for readable layered queries, reusable sub-results, and recursive structures like organization charts.

## 🔗 Related concepts
- [Subquery in FROM](../06-subqueries/04-subquery-in-from.md)
- [Window functions](06-window-functions.md)
- [Self join](../05-joins/06-self-join.md)

## 📝 Quick Revision
- A CTE is a named temporary result.
- It starts with `WITH`.
- It makes complex queries easier to read.
- It disappears after the query ends.
- Recursive CTEs can model hierarchies.

## 🎯 Interview Questions
1. What is a CTE? - A temporary named result used inside a query.
2. How do we define one? - With the `WITH` clause.
3. Why use it? - To make SQL easier to read and organize.
4. Is a CTE permanent? - No.
