# 05. Correlated Subqueries

## 🔍 What is it?
A correlated subquery is a subquery that uses a value from the outer query.

## 🤔 Why do we need it?
It helps when each row needs its own custom comparison, such as finding the highest salary in each department.

## 🏠 Real-life analogy
It is like checking each class separately and asking, "Who is the top student in this class?"

## ⚙️ How does it work?
1. The outer query picks one row.
2. The inner query uses that row’s value.
3. The process repeats for every outer row.
4. This can be slower on large data.

```mermaid
flowchart TB
  A[Outer row] --> B[Correlated inner query]
  B --> C[Result for that row]
```

## 💻 SQL Example
### Sample data before the query
| id | employee_name | department | salary |
|---:|---|---|---:|
| 1 | Asha | IT | 90000 |
| 2 | Ben | IT | 80000 |
| 3 | Carlos | HR | 70000 |

### Wrong query
```sql
-- WRONG: this does not use the outer row, so it cannot compare by department
SELECT employee_name FROM employees WHERE salary = (SELECT MAX(salary) FROM employees);
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE employees (
    id INT PRIMARY KEY,
    employee_name VARCHAR(50) NOT NULL,
    department VARCHAR(50) NOT NULL,
    salary INT NOT NULL
);

-- Insert rows
INSERT INTO employees (id, employee_name, department, salary) VALUES
(1, 'Asha', 'IT', 90000),
(2, 'Ben', 'IT', 80000),
(3, 'Carlos', 'HR', 70000);

-- Find the highest salary in each department
SELECT e1.employee_name, e1.department, e1.salary
FROM employees e1
WHERE e1.salary = (
    SELECT MAX(e2.salary)
    FROM employees e2
    WHERE e2.department = e1.department
);
```

### Expected output
| employee_name | department | salary |
|---|---|---:|
| Asha | IT | 90000 |
| Carlos | HR | 70000 |

## 🔴 Common Mistakes
- Forgetting that it runs for each outer row.
- Using it when a join or window function is faster.
- Confusing outer and inner aliases.
- Overusing it on large tables.

## ✅ Best Practices
- Use clear aliases like `e1` and `e2`.
- Avoid correlated subqueries on very large datasets when possible.
- Prefer joins or window functions if they are easier.
- Test with small data first.

## 🧠 When to use it?
Use it when each row needs a comparison against a related group, especially in grouped maxima or minima.

## 🔗 Related concepts
- [What is a subquery?](01-what-is-a-subquery.md)
- [EXISTS and NOT EXISTS](06-exists-and-not-exists.md)
- [Window functions](../08-advanced-sql/06-window-functions.md)

## 📝 Quick Revision
- A correlated subquery depends on the outer query.
- It runs for each outer row.
- It can be slower than other methods.
- Use clear aliases.
- It is useful for per-group comparisons.

## 🎯 Interview Questions
1. What is a correlated subquery? - A subquery that uses values from the outer query.
2. Why can it be slow? - It may run once for each outer row.
3. What is a common use case? - Highest value in each group.
4. What should we use instead sometimes? - Joins or window functions.
