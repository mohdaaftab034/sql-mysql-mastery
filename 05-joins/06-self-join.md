# 06. SELF JOIN

## 🔍 What is it?
A self join is when a table joins with itself.

## 🤔 Why do we need it?
We use it for hierarchical data like employees and managers or categories and parent categories.

## 🏠 Real-life analogy
It is like comparing people in the same family tree. The same list is used in two roles.

## ⚙️ How does it work?
1. Use the same table twice.
2. Give each copy a different alias.
3. Match one row to another row inside the same table.

```mermaid
flowchart LR
  A[employees as e] --> C[self join]
  B[employees as m] --> C
  C --> D[employee and manager]
```

## 💻 SQL Example
### Sample data before the query
| id | employee_name | manager_id |
|---:|---|---:|
| 1 | Asha | NULL |
| 2 | Ben | 1 |
| 3 | Carlos | 1 |

### Wrong query
```sql
-- WRONG: using the same table without aliases becomes confusing
SELECT * FROM employees e JOIN employees ON e.manager_id = employees.id;
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE employees (
    id INT PRIMARY KEY,
    employee_name VARCHAR(50) NOT NULL,
    manager_id INT NULL
);

-- Insert rows
INSERT INTO employees (id, employee_name, manager_id) VALUES
(1, 'Asha', NULL),
(2, 'Ben', 1),
(3, 'Carlos', 1);

-- Match employees to their managers
SELECT
    e.employee_name AS employee,
    m.employee_name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

### Expected output
| employee | manager |
|---|---|
| Asha | NULL |
| Ben | Asha |
| Carlos | Asha |

## 🔴 Common Mistakes
- Forgetting to use aliases.
- Confusing the two copies of the table.
- Using `INNER JOIN` when you need to keep top-level rows.
- Joining on the wrong column.

## ✅ Best Practices
- Always use clear aliases like `e` and `m`.
- Use self joins for hierarchical relationships.
- Keep the join condition simple.
- Think about the role of each table copy.

## 🧠 When to use it?
Use self joins for employee-manager trees, category trees, and other hierarchy-style data.

## 🔗 Related concepts
- [Relationships](../07-database-design/03-relationships.md)
- [Left join](03-left-join.md)
- [Common table expressions](../08-advanced-sql/07-common-table-expressions.md)

## 📝 Quick Revision
- A self join uses one table twice.
- Aliases are required.
- It is useful for hierarchies.
- Employee-manager data is a classic case.
- The table joins with itself.

## 🎯 Interview Questions
1. What is a self join? - A join where a table joins with itself.
2. Why do we use aliases? - To distinguish the two copies of the same table.
3. What is a common use case? - Employee and manager relationships.
4. Can a self join use `LEFT JOIN`? - Yes.
