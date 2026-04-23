# 03. Logical Operators

## 🔍 What is it?
Logical operators let us combine conditions with `AND`, `OR`, and `NOT`.

## 🤔 Why do we need it?
Real filters are often more than one rule. For example, we may want students who are active AND have a high score.

## 🏠 Real-life analogy
Logical operators are like checking more than one rule before letting someone enter a building: they need the right badge AND the right passcode.

## ⚙️ How does it work?
1. Write one condition.
2. Add another condition.
3. Connect them with `AND`, `OR`, or `NOT`.
4. Use parentheses to make the logic clear.

```mermaid
flowchart TB
  A[Condition 1] --> D[AND / OR / NOT]
  B[Condition 2] --> D
  D --> E[Final filter result]
```

## 💻 SQL Example
### Sample data before the query
| id | student_name | grade | active |
|---:|---|---:|---:|
| 1 | Asha | 90 | 1 |
| 2 | Ben | 70 | 1 |
| 3 | Carlos | 50 | 0 |

### Wrong query
```sql
-- WRONG: OR without parentheses can create confusing results
SELECT *
FROM students
WHERE grade > 80 OR active = 1 AND student_name = 'Ben';
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE students (
    id INT PRIMARY KEY,
    student_name VARCHAR(50) NOT NULL,
    grade INT NOT NULL,
    active TINYINT(1) NOT NULL
);

-- Insert rows
INSERT INTO students (id, student_name, grade, active) VALUES
(1, 'Asha', 90, 1),
(2, 'Ben', 70, 1),
(3, 'Carlos', 50, 0);

-- Find active students with grade above 80
SELECT id, student_name, grade, active
FROM students
WHERE active = 1 AND grade > 80;
```

### Expected output
| id | student_name | grade | active |
|---:|---|---:|---:|
| 1 | Asha | 90 | 1 |

## Truth Table
| A | B | A AND B | A OR B | NOT A |
|---|---|---|---|---|
| true | true | true | true | false |
| true | false | false | true | false |
| false | true | false | true | true |
| false | false | false | false | true |

## 🔴 Common Mistakes
- Forgetting that `AND` is checked before `OR`.
- Skipping parentheses.
- Writing conditions that are too broad.
- Mixing `NOT` with unclear logic.

## ✅ Best Practices
- Use parentheses when conditions are mixed.
- Read the condition in plain English.
- Keep filters small and test them.
- Use `AND` when both conditions must be true.

## 🧠 When to use it?
Use logical operators when one rule is not enough and you need combined filtering.

## 🔗 Related concepts
- [WHERE clause](01-where-clause.md)
- [Comparison operators](02-comparison-operators.md)
- [Order by](06-order-by.md)

## 📝 Quick Revision
- `AND` means both conditions must be true.
- `OR` means one or the other can be true.
- `NOT` flips the result.
- Parentheses make logic easier to read.
- Use them inside `WHERE`.

## 🎯 Interview Questions
1. What does `AND` do? - It requires both conditions to be true.
2. What does `OR` do? - It allows either condition to be true.
3. Why use parentheses? - To control the logic clearly.
4. What does `NOT` do? - It reverses a condition.
