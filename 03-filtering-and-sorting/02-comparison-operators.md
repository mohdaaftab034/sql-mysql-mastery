# 02. Comparison Operators

## 🔍 What is it?
Comparison operators let us compare values in a `WHERE` clause.

## 🤔 Why do we need it?
We use comparisons to find equal values, bigger values, smaller values, and ranges.

## 🏠 Real-life analogy
Comparing values is like checking test scores against a passing mark. We ask, "Is this score greater than or equal to 50?"

## ⚙️ How does it work?
1. Choose a column.
2. Choose a comparison operator.
3. Give MySQL a value to compare.
4. MySQL returns rows that match.

```mermaid
flowchart TB
  A[Column value] --> B[Compare with operator]
  B --> C[True row stays]
  B --> D[False row skipped]
```

## 💻 SQL Example
### Sample data before the query
| id | student_name | score |
|---:|---|---:|
| 1 | Asha | 90 |
| 2 | Ben | 70 |
| 3 | Carlos | 50 |

### Wrong query
```sql
-- WRONG: using = NULL will never work the way beginners expect
SELECT * FROM students WHERE score = NULL;
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE students (
    id INT PRIMARY KEY,
    student_name VARCHAR(50) NOT NULL,
    score INT
);

-- Insert rows
INSERT INTO students (id, student_name, score) VALUES
(1, 'Asha', 90),
(2, 'Ben', 70),
(3, 'Carlos', 50),
(4, 'Dina', NULL);

-- Compare scores using different operators
SELECT id, student_name, score
FROM students
WHERE score >= 70;
```

### Expected output
| id | student_name | score |
|---:|---|---:|
| 1 | Asha | 90 |
| 2 | Ben | 70 |

## Operator Table
| Operator | Meaning | Example |
|---|---|---|
| `=` | equal to | `score = 70` |
| `!=` | not equal to | `score != 70` |
| `<>` | not equal to | `score <> 70` |
| `<` | less than | `score < 70` |
| `>` | greater than | `score > 70` |
| `<=` | less than or equal | `score <= 70` |
| `>=` | greater than or equal | `score >= 70` |

## 🔴 Common Mistakes
- Using `= NULL` instead of `IS NULL`.
- Mixing up `<` and `>`.
- Comparing numbers as text.
- Forgetting that `<>` means not equal.

## ✅ Best Practices
- Remember `IS NULL` and `IS NOT NULL` for null checks.
- Use the clearest operator for the job.
- Compare values with the correct data type.
- Read the condition out loud to check it.

## 🧠 When to use it?
Use comparison operators whenever you need exact matching, filtering by size, or checking ranges.

## 🔗 Related concepts
- [WHERE clause](01-where-clause.md)
- [Logical operators](03-logical-operators.md)
- [BETWEEN and NULL handling](05-in-between-is-null.md)

## 📝 Quick Revision
- Comparison operators compare values.
- `=` means equal, `<>` means not equal.
- `>=` and `<=` are useful for ranges.
- `IS NULL` is the correct null check.
- They are used inside `WHERE`.

## 🎯 Interview Questions
1. What does `<>` mean? - Not equal to.
2. How do we check for NULL? - Use `IS NULL`.
3. What is the difference between `!=` and `<>`? - Both mean not equal in MySQL.
4. Can comparison operators work with dates? - Yes.
