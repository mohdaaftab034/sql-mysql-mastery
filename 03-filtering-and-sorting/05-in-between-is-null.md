# 05. IN, BETWEEN, and NULL

## 🔍 What is it?
`IN` checks a value against a list, `BETWEEN` checks a range, and `IS NULL` checks missing values.

## 🤔 Why do we need it?
These tools make filters shorter and easier to read than many long `OR` conditions.

## 🏠 Real-life analogy
`IN` is like choosing from a menu list. `BETWEEN` is like picking a number between two marks. `NULL` is like a blank field on a form.

## ⚙️ How does it work?
1. Use `IN` for one value from many options.
2. Use `BETWEEN` for inclusive ranges.
3. Use `IS NULL` to find missing data.

```mermaid
flowchart TB
  A[Filter need] --> B[IN list]
  A --> C[BETWEEN range]
  A --> D[IS NULL check]
```

## 💻 SQL Example
### Sample data before the query
| id | student_name | city |
|---:|---|---|
| 1 | Asha | Delhi |
| 2 | Ben | London |
| 3 | Carlos | NULL |

### Wrong query
```sql
-- WRONG: NULL should never be checked with =
SELECT * FROM students WHERE city = NULL;
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE students (
    id INT PRIMARY KEY,
    student_name VARCHAR(50) NOT NULL,
    city VARCHAR(50)
);

-- Insert rows
INSERT INTO students (id, student_name, city) VALUES
(1, 'Asha', 'Delhi'),
(2, 'Ben', 'London'),
(3, 'Carlos', NULL);

-- Find a list of cities
SELECT id, student_name, city
FROM students
WHERE city IN ('Delhi', 'London');
```

### Expected output
| id | student_name | city |
|---:|---|---|
| 1 | Asha | Delhi |
| 2 | Ben | London |

## 🔴 Common Mistakes
- Using `= NULL` instead of `IS NULL`.
- Forgetting that `BETWEEN` includes both ends.
- Using `NOT IN` with values that may contain NULL.
- Writing long chains of `OR` when `IN` is simpler.

## ✅ Best Practices
- Use `IN` for short lists.
- Use `BETWEEN` when both boundary values matter.
- Use `IS NULL` and `IS NOT NULL` for missing values.
- Use `COALESCE` when you want a fallback value.

## 🧠 When to use it?
Use these checks when filtering categories, date ranges, scores, or blank fields.

## 🔗 Related concepts
- [Comparison operators](02-comparison-operators.md)
- [Logical operators](03-logical-operators.md)
- [Conditional functions](../04-functions/06-conditional-functions.md)

## 📝 Quick Revision
- `IN` means one value from a list.
- `BETWEEN` means a range.
- `IS NULL` checks missing values.
- `BETWEEN` includes both ends.
- `NOT IN` needs careful handling of NULL.

## 🎯 Interview Questions
1. What does `IN` do? - It checks a value against a list.
2. Does `BETWEEN` include the endpoints? - Yes.
3. How do we check NULL correctly? - With `IS NULL`.
4. Why is `NOT IN` tricky? - NULL values can change the result unexpectedly.
