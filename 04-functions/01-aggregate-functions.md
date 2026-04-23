# 01. Aggregate Functions

## 🔍 What is it?
Aggregate functions summarize many rows into one result, such as count, sum, average, minimum, or maximum.

## 🤔 Why do we need it?
We use aggregates when we want totals, averages, or counts instead of individual rows.

## 🏠 Real-life analogy
Aggregate functions are like a class report card. Instead of showing every test paper, we show the class total, average, best score, and lowest score.

## ⚙️ How does it work?
1. MySQL reads many rows.
2. It combines them.
3. It returns one summary value.
4. `NULL` values are handled in special ways.

```mermaid
flowchart TB
  A[Many rows] --> B[Aggregate function]
  B --> C[One summary result]
```

## 💻 SQL Example
### Sample data before the query
| id | student_name | score |
|---:|---|---:|
| 1 | Asha | 90 |
| 2 | Ben | 70 |
| 3 | Carlos | NULL |

### Wrong query
```sql
-- WRONG: COUNT(score) does not count NULL values
SELECT COUNT(score) FROM students;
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
(3, 'Carlos', NULL);

-- Use different aggregate functions
SELECT
    COUNT(*) AS total_rows,
    COUNT(score) AS scored_rows,
    SUM(score) AS total_score,
    AVG(score) AS average_score,
    MIN(score) AS lowest_score,
    MAX(score) AS highest_score
FROM students;
```

### Expected output
| total_rows | scored_rows | total_score | average_score | lowest_score | highest_score |
|---:|---:|---:|---:|---:|---:|
| 3 | 2 | 160 | 80.00 | 70 | 90 |

## 🔴 Common Mistakes
- Mixing up `COUNT(*)` and `COUNT(column)`.
- Forgetting that `NULL` values are ignored by most aggregates.
- Expecting multiple rows instead of one summary row.
- Not using aliases for readable output.

## ✅ Best Practices
- Use `COUNT(*)` when counting rows.
- Use `COUNT(column)` when counting non-null values.
- Alias aggregate results clearly.
- Check how `NULL` affects your result.

## 🧠 When to use it?
Use aggregates for totals, reports, dashboards, and summaries.

## 🔗 Related concepts
- [GROUP BY and HAVING](02-group-by-and-having.md)
- [Numeric functions](04-numeric-functions.md)
- [Conditional functions](06-conditional-functions.md)

## 📝 Quick Revision
- Aggregate functions summarize rows.
- `COUNT(*)` counts all rows.
- `COUNT(column)` ignores nulls.
- `SUM`, `AVG`, `MIN`, and `MAX` are common.
- Aliases make results easier to read.

## 🎯 Interview Questions
1. What does `COUNT(*)` do? - It counts all rows.
2. What does `COUNT(column)` do? - It counts non-null values in that column.
3. How does `AVG` handle NULL? - It ignores NULL values.
4. What are aggregate functions used for? - Summaries and reports.
