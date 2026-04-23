# 02. Query Practice Problems

## Sample Database
We will use two tables for every problem.

```sql
CREATE TABLE departments (
    id INT PRIMARY KEY,
    department_name VARCHAR(50) NOT NULL
);

CREATE TABLE employees (
    id INT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    department_id INT NOT NULL,
    salary DECIMAL(10, 2) NOT NULL,
    hire_date DATE NOT NULL,
    FOREIGN KEY (department_id) REFERENCES departments(id)
);

INSERT INTO departments VALUES
(1, 'IT'),
(2, 'HR'),
(3, 'Sales');

INSERT INTO employees VALUES
(1, 'Asha Patel', 1, 90000, '2024-01-10'),
(2, 'Ben Lee', 1, 80000, '2024-03-15'),
(3, 'Carlos Diaz', 2, 70000, '2023-11-01'),
(4, 'Dina Rao', 3, 65000, '2024-06-20'),
(5, 'Eva Park', 3, 72000, '2024-07-05');
```

## Problems 1-10

### 1. Show all employees.
- Hint: Use `SELECT *`.
- Solution:
```sql
SELECT * FROM employees;
```

### 2. Show employee names and salaries.
- Hint: Pick only two columns.
- Solution:
```sql
SELECT full_name, salary FROM employees;
```

### 3. Show employees in IT.
- Hint: Filter by `department_id = 1`.
- Solution:
```sql
SELECT full_name FROM employees WHERE department_id = 1;
```

### 4. Show employees with salary above 75000.
- Hint: Use `WHERE salary > 75000`.
- Solution:
```sql
SELECT full_name, salary FROM employees WHERE salary > 75000;
```

### 5. Show employees ordered by salary high to low.
- Hint: Use `ORDER BY salary DESC`.
- Solution:
```sql
SELECT full_name, salary FROM employees ORDER BY salary DESC;
```

### 6. Show the highest salary.
- Hint: Use `MAX`.
- Solution:
```sql
SELECT MAX(salary) AS highest_salary FROM employees;
```

### 7. Count employees per department.
- Hint: Use `GROUP BY department_id`.
- Solution:
```sql
SELECT department_id, COUNT(*) AS total_employees
FROM employees
GROUP BY department_id;
```

### 8. Show department names with employee names.
- Hint: Use `JOIN`.
- Solution:
```sql
SELECT e.full_name, d.department_name
FROM employees e
JOIN departments d ON e.department_id = d.id;
```

### 9. Show departments with more than one employee.
- Hint: Use `HAVING COUNT(*) > 1`.
- Solution:
```sql
SELECT department_id, COUNT(*) AS total_employees
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 1;
```

### 10. Show employees hired after 2024-01-01.
- Hint: Compare dates.
- Solution:
```sql
SELECT full_name, hire_date
FROM employees
WHERE hire_date > '2024-01-01';
```

## Problems 11-20

### 11. Show employees whose name starts with A.
- Hint: Use `LIKE 'A%'`.
```sql
SELECT full_name FROM employees WHERE full_name LIKE 'A%';
```

### 12. Show employees in IT or Sales.
- Hint: Use `IN`.
```sql
SELECT full_name FROM employees WHERE department_id IN (1, 3);
```

### 13. Show employees with salaries between 70000 and 90000.
- Hint: Use `BETWEEN`.
```sql
SELECT full_name, salary FROM employees WHERE salary BETWEEN 70000 AND 90000;
```

### 14. Show the average salary.
- Hint: Use `AVG`.
```sql
SELECT AVG(salary) AS average_salary FROM employees;
```

### 15. Show the number of employees hired in 2024.
- Hint: Filter by year with `YEAR(hire_date)`.
```sql
SELECT COUNT(*) AS hired_in_2024
FROM employees
WHERE YEAR(hire_date) = 2024;
```

### 16. Show department names and total salary per department.
- Hint: Join and group.
```sql
SELECT d.department_name, SUM(e.salary) AS total_salary
FROM employees e
JOIN departments d ON e.department_id = d.id
GROUP BY d.department_name;
```

### 17. Show employees with their department name and rank salary within the department.
- Hint: Use `ROW_NUMBER()`.
```sql
SELECT
    full_name,
    department_id,
    salary,
    ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY salary DESC) AS salary_rank
FROM employees;
```

### 18. Show employees who earn above their department average.
- Hint: Use a correlated subquery.
```sql
SELECT e.full_name, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

### 19. Show departments that have no employees.
- Hint: Use `LEFT JOIN` and `IS NULL`.
```sql
SELECT d.department_name
FROM departments d
LEFT JOIN employees e ON d.id = e.department_id
WHERE e.id IS NULL;
```

### 20. Show the second highest salary.
- Hint: Use `ORDER BY` with `LIMIT` and `OFFSET`.
```sql
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

## Expected Output Notes
- For each query, compare your result with the sample data.
- Try to predict the output before running it.
- Rewrite each solution without looking once you understand it.

## 📝 Quick Revision
- Practice should move from basic `SELECT` to joins and subqueries.
- Use the sample database repeatedly.
- Try each query yourself before reading the answer.
- The same data can teach many SQL ideas.
- Small exercises build strong habits.

## 🎯 Interview Questions
1. Why use a practice database? - It keeps examples consistent and easy to test.
2. What is the best way to learn SQL? - Write and run many small queries.
3. Why is join practice important? - Most real reports need joins.
4. Why practice window functions? - They are common in more advanced interviews.
