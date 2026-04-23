# 01. Views

## 🔍 What is it?
A view is a saved query with a name. It behaves like a virtual table.

## 🤔 Why do we need it?
Views help us reuse complex queries and simplify reporting.

## 🏠 Real-life analogy
A view is like a shortcut on your desktop. It points to something bigger without copying it.

## ⚙️ How does it work?
1. Write a query.
2. Save it as a view.
3. Query the view like a table.
4. Drop it when it is no longer needed.

```mermaid
flowchart LR
  A[Query] --> B[CREATE VIEW]
  B --> C[Virtual table]
  C --> D[SELECT from view]
```

## 💻 SQL Example
### Sample data before the query
| id | employee_name | department |
|---:|---|---|
| 1 | Asha | IT |
| 2 | Ben | HR |

### Wrong query
```sql
-- WRONG: repeating the same long query everywhere is hard to maintain
SELECT employee_name FROM employees WHERE department = 'IT';
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE employees (
    id INT PRIMARY KEY,
    employee_name VARCHAR(50) NOT NULL,
    department VARCHAR(50) NOT NULL
);

INSERT INTO employees (id, employee_name, department) VALUES
(1, 'Asha', 'IT'),
(2, 'Ben', 'HR');

-- Save a reporting view
CREATE VIEW it_employees AS
SELECT id, employee_name
FROM employees
WHERE department = 'IT';

-- Use the view like a table
SELECT * FROM it_employees;
```

### Expected output
| id | employee_name |
|---:|---|
| 1 | Asha |

## 🔴 Common Mistakes
- Thinking a view stores data like a real table.
- Building a view that is too complex.
- Forgetting that some views are not updatable.
- Leaving old views unused.

## ✅ Best Practices
- Use views for repeated reporting logic.
- Keep view names descriptive.
- Document what each view is for.
- Drop views you no longer need.

## 🧠 When to use it?
Use views when you want a simpler interface over a complex query.

## 🔗 Related concepts
- [Indexes](02-indexes.md)
- [Stored procedures](03-stored-procedures.md)
- [CTEs](07-common-table-expressions.md)

## 📝 Quick Revision
- A view is a saved query.
- It behaves like a virtual table.
- It helps reuse logic.
- It does not usually store data itself.
- Views simplify reporting.

## 🎯 Interview Questions
1. What is a view? - A saved query with a name.
2. Does a view store data? - Usually no, it is virtual.
3. Why use a view? - To simplify and reuse queries.
4. Can we query a view? - Yes, like a table.
