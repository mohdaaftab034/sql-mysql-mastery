# 06. Conditional Functions

## 🔍 What is it?
Conditional functions return different results based on a condition.

## 🤔 Why do we need it?
They help us write SQL logic like if/else, handle missing values, and create friendly labels.

## 🏠 Real-life analogy
This is like a teacher saying, "If the score is 50 or more, pass; otherwise, fail."

## ⚙️ How does it work?
1. Check a condition.
2. Return one value if true.
3. Return another value if false.
4. Use `CASE` for more than two outcomes.

```mermaid
flowchart TB
  A[Condition] -->|true| B[Value 1]
  A -->|false| C[Value 2]
```

## 💻 SQL Example
### Sample data before the query
| id | student_name | score |
|---:|---|---:|
| 1 | Asha | 90 |
| 2 | Ben | 55 |
| 3 | Carlos | NULL |

### Wrong query
```sql
-- WRONG: this does not handle missing scores cleanly
SELECT student_name, score FROM students;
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
(2, 'Ben', 55),
(3, 'Carlos', NULL);

-- Use CASE to label grades
SELECT
    student_name,
    score,
    CASE
        WHEN score >= 80 THEN 'A'
        WHEN score >= 60 THEN 'B'
        WHEN score IS NULL THEN 'No score'
        ELSE 'C'
    END AS grade_label,
    IFNULL(score, 0) AS score_safe
FROM students;
```

### Expected output
| student_name | score | grade_label | score_safe |
|---|---:|---|---:|
| Asha | 90 | A | 90 |
| Ben | 55 | C | 55 |
| Carlos | NULL | No score | 0 |

## 🔴 Common Mistakes
- Forgetting `CASE` needs `END`.
- Using `IF` when `CASE` is clearer.
- Not handling `NULL` values.
- Writing nested conditions that are hard to read.

## ✅ Best Practices
- Use `CASE` for multiple outcomes.
- Use `IFNULL` or `COALESCE` for missing values.
- Keep conditions simple.
- Make labels easy to understand.

## 🧠 When to use it?
Use conditional functions when you need labels, fallback values, or simple decision-making in SQL.

## 🔗 Related concepts
- [Aggregate functions](01-aggregate-functions.md)
- [Data types](../02-basics/02-data-types.md)
- [NULL handling](../03-filtering-and-sorting/05-in-between-is-null.md)

## 📝 Quick Revision
- Conditional functions act like if/else.
- `CASE` handles many outcomes.
- `IFNULL` replaces missing values.
- `COALESCE` returns the first non-null value.
- They make SQL more human-friendly.

## 🎯 Interview Questions
1. What does `CASE` do? - It returns different values based on conditions.
2. What does `IFNULL` do? - It replaces NULL with a default value.
3. When should we use `CASE` instead of `IF`? - When there are multiple conditions.
4. Why handle NULLs? - To avoid missing or confusing results.
