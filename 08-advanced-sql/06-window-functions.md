# 06. Window Functions

## 🔍 What is it?
Window functions calculate values across a group of related rows without collapsing them into one row.

## 🤔 Why do we need it?
We use them for ranking, running totals, and row-by-row comparisons.

## 🏠 Real-life analogy
It is like ranking students in a class while still showing each student's own score.

## ⚙️ How does it work?
1. Pick a set of rows with `OVER()`.
2. Optionally split them into groups with `PARTITION BY`.
3. Sort them with `ORDER BY` inside the window.
4. Return a result for every row.

```mermaid
flowchart LR
  A[Rows] --> B[OVER() window]
  B --> C[Rank / total / lag / lead]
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
-- WRONG: GROUP BY would collapse the rows instead of ranking each employee
SELECT department, MAX(salary) FROM employees GROUP BY department;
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

INSERT INTO employees (id, employee_name, department, salary) VALUES
(1, 'Asha', 'IT', 90000),
(2, 'Ben', 'IT', 80000),
(3, 'Carlos', 'HR', 70000);

-- Rank employees within each department
SELECT
    employee_name,
    department,
    salary,
    ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS row_num,
    RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS salary_rank
FROM employees;
```

### Expected output
| employee_name | department | salary | row_num | salary_rank |
|---|---|---:|---:|---:|
| Asha | IT | 90000 | 1 | 1 |
| Ben | IT | 80000 | 2 | 2 |
| Carlos | HR | 70000 | 1 | 1 |

## 🔴 Common Mistakes
- Confusing window functions with aggregate functions.
- Forgetting `OVER()`.
- Expecting grouped output instead of row-level output.
- Ignoring the window sort order.

## ✅ Best Practices
- Use window functions for ranking and running totals.
- Add `PARTITION BY` when grouping within the window.
- Keep the `ORDER BY` logic clear.
- Use them when you need both detail and summary.

## 🧠 When to use it?
Use window functions for rankings, running totals, moving calculations, and previous/next row comparisons.

## 🔗 Related concepts
- [GROUP BY and HAVING](../04-functions/02-group-by-and-having.md)
- [ORDER BY](../03-filtering-and-sorting/06-order-by.md)
- [CTEs](07-common-table-expressions.md)

## 📝 Quick Revision
- Window functions keep each row visible.
- `OVER()` is required.
- `PARTITION BY` splits the window.
- They are great for rankings and running totals.
- They do not collapse rows like `GROUP BY`.

## 🎯 Interview Questions
1. What is a window function? - A function that calculates across related rows while keeping each row.
2. What does `OVER()` do? - It defines the window.
3. What is `PARTITION BY`? - It splits the rows into groups for the window.
4. How is it different from `GROUP BY`? - `GROUP BY` collapses rows; window functions do not.
