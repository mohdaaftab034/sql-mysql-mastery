# 01. What Is a Subquery?

## 🔍 What is it?
A subquery is a query inside another query.

## 🤔 Why do we need it?
We use subqueries when one question depends on the answer to another question.

## 🏠 Real-life analogy
It is like asking, "Which students scored above the class average?" We first find the average, then compare each student to it.

## ⚙️ How does it work?
1. The inner query runs first.
2. Its result is used by the outer query.
3. The outer query returns the final answer.
4. Subqueries can return one value, one row, or many rows.

```mermaid
flowchart TB
  A[Inner query] --> B[Outer query]
  B --> C[Final result]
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
-- WRONG: trying to compare every row without calculating the average first
SELECT student_name FROM students WHERE score > average_score;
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
(3, 'Carlos', 50);

-- Find students above the average score
SELECT student_name, score
FROM students
WHERE score > (
    SELECT AVG(score)
    FROM students
);
```

### Expected output
| student_name | score |
|---|---:|
| Asha | 90 |

## 🔴 Common Mistakes
- Forgetting that the inner query runs first.
- Using a subquery when a join would be clearer.
- Not understanding whether the subquery returns one or many rows.
- Forgetting brackets around the inner query.

## ✅ Best Practices
- Keep subqueries small and focused.
- Use them when the logic is easier to read that way.
- Consider a join if the subquery becomes too large.
- Test the inner query by itself first.

## 🧠 When to use it?
Use subqueries when one result depends on another result, such as average-based filtering or lookup-style logic.

## 🔗 Related concepts
- [Subquery in WHERE](03-subquery-in-where.md)
- [Subquery in SELECT](02-subquery-in-select.md)
- [Joins](../05-joins/01-what-are-joins.md)

## 📝 Quick Revision
- A subquery is a query inside another query.
- Inner query first, outer query second.
- It is useful for dependent questions.
- It can return one or many rows.
- Test the inner query on its own.

## 🎯 Interview Questions
1. What is a subquery? - A query inside another query.
2. Which query runs first? - The inner query.
3. When is a subquery useful? - When one answer depends on another.
4. Can a subquery return many rows? - Yes.
