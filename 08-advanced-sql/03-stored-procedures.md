# 03. Stored Procedures

## 🔍 What is it?
A stored procedure is a saved set of SQL steps with a name.

## 🤔 Why do we need it?
It helps us reuse logic, reduce repeated code, and keep complex tasks in one place.

## 🏠 Real-life analogy
A stored procedure is like a recipe card in a kitchen. We follow the same steps every time.

## ⚙️ How does it work?
1. Write the procedure once.
2. Give it a name.
3. Pass parameters if needed.
4. Call it whenever you want.

```mermaid
flowchart LR
  A[CREATE PROCEDURE] --> B[CALL procedure]
  B --> C[SQL steps run]
```

## 💻 SQL Example
### Sample data before the query
| id | employee_name | salary |
|---:|---|---:|
| 1 | Asha | 90000 |
| 2 | Ben | 70000 |

### Wrong query
```sql
-- WRONG: repeating the same update logic in many places is hard to maintain
UPDATE employees SET salary = salary * 1.10 WHERE id = 1;
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE employees (
    id INT PRIMARY KEY,
    employee_name VARCHAR(50) NOT NULL,
    salary DECIMAL(10, 2) NOT NULL
);

INSERT INTO employees (id, employee_name, salary) VALUES
(1, 'Asha', 90000.00),
(2, 'Ben', 70000.00);

DELIMITER //
CREATE PROCEDURE give_raise(IN employee_id INT, IN raise_factor DECIMAL(4,2))
BEGIN
    UPDATE employees
    SET salary = salary * raise_factor
    WHERE id = employee_id;
END //
DELIMITER ;

CALL give_raise(1, 1.10);
```

### Expected output
| id | employee_name | salary |
|---:|---|---:|
| 1 | Asha | 99000.00 |
| 2 | Ben | 70000.00 |

## 🔴 Common Mistakes
- Forgetting `DELIMITER` changes when creating procedures.
- Making procedures too large.
- Using procedures when a simple query is enough.
- Not testing parameter values.

## ✅ Best Practices
- Keep procedures focused on one task.
- Use clear parameter names.
- Document the procedure purpose.
- Call the procedure instead of copying logic.

## 🧠 When to use it?
Use stored procedures for repeatable business actions like updates, report generation, or batch processing.

## 🔗 Related concepts
- [Views](01-views.md)
- [Transactions](05-transactions.md)
- [Triggers](04-triggers.md)

## 📝 Quick Revision
- A stored procedure is saved SQL logic.
- It is like a recipe.
- Parameters let us pass values in.
- `CALL` runs the procedure.
- It helps with reuse and structure.

## 🎯 Interview Questions
1. What is a stored procedure? - A named block of saved SQL logic.
2. Why use one? - For reuse and cleaner code.
3. How do we run it? - With `CALL`.
4. What is `DELIMITER` used for? - To define procedure blocks safely.
