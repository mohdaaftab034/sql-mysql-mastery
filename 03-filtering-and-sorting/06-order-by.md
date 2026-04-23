# 06. ORDER BY

## 🔍 What is it?
`ORDER BY` sorts the result set.

## 🤔 Why do we need it?
Without sorting, data may come back in any order. Sorting helps us show top scores, newest records, or alphabetical lists.

## 🏠 Real-life analogy
Sorting is like arranging books from A to Z or putting the highest exam scores at the top of a report.

## ⚙️ How does it work?
1. Choose a column.
2. Pick ascending or descending order.
3. MySQL sorts the rows.
4. You can sort by more than one column.

```mermaid
flowchart LR
  A[Rows] --> B[ORDER BY]
  B --> C[Sorted result]
```

## 💻 SQL Example
### Sample data before the query
| id | student_name | score |
|---:|---|---:|
| 1 | Asha | 90 |
| 2 | Ben | 70 |
| 3 | Carlos | 85 |

### Wrong query
```sql
-- WRONG: sorting without saying which direction can confuse beginners in reports
SELECT * FROM students ORDER BY score;
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE students (
    id INT PRIMARY KEY,
    student_name VARCHAR(50) NOT NULL,
    score INT NOT NULL
);

-- Insert rows
INSERT INTO students (id, student_name, score) VALUES
(1, 'Asha', 90),
(2, 'Ben', 70),
(3, 'Carlos', 85);

-- Sort from highest to lowest score
SELECT id, student_name, score
FROM students
ORDER BY score DESC;
```

### Expected output
| id | student_name | score |
|---:|---|---:|
| 1 | Asha | 90 |
| 3 | Carlos | 85 |
| 2 | Ben | 70 |

## 🔴 Common Mistakes
- Forgetting that ascending order is the default.
- Sorting by the wrong column.
- Assuming nulls always appear in the same place.
- Overusing sorting when it is not needed.

## ✅ Best Practices
- Use `ASC` or `DESC` clearly.
- Sort by the most useful column first.
- Add a second sort column when needed.
- Only sort when the order matters.

## 🧠 When to use it?
Use `ORDER BY` for top scores, newest records, ranking lists, and any report where order matters.

## 🔗 Related concepts
- [WHERE clause](01-where-clause.md)
- [LIMIT and OFFSET](07-limit-and-offset.md)
- [Window functions](../08-advanced-sql/06-window-functions.md)

## 📝 Quick Revision
- `ORDER BY` sorts results.
- `ASC` is ascending.
- `DESC` is descending.
- You can sort by multiple columns.
- Sorting helps reports and rankings.

## 🎯 Interview Questions
1. What does `ORDER BY` do? - It sorts rows.
2. What is the default sort direction? - Ascending.
3. Can we sort by more than one column? - Yes.
4. When should we use descending order? - For highest-first reports.
