# 04. LIKE and Wildcards

## 🔍 What is it?
`LIKE` searches for text patterns. Wildcards like `%` and `_` help match partial text.

## 🤔 Why do we need it?
We do not always know the full value. Sometimes we want names that start with one letter or contain a specific word.

## 🏠 Real-life analogy
`LIKE` is like searching in a phone contact list when you remember only part of a name.

## ⚙️ How does it work?
1. Choose a text column.
2. Write a pattern.
3. Use `%` for many characters.
4. Use `_` for one character.

```mermaid
flowchart LR
  A[Text column] --> B[LIKE pattern]
  B --> C[Match rows]
```

## 💻 SQL Example
### Sample data before the query
| id | student_name |
|---:|---|
| 1 | Asha |
| 2 | Adam |
| 3 | Ben |

### Wrong query
```sql
-- WRONG: % only works inside LIKE, not with =
SELECT * FROM students WHERE student_name = 'A%';
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE students (
    id INT PRIMARY KEY,
    student_name VARCHAR(50) NOT NULL
);

-- Insert rows
INSERT INTO students (id, student_name) VALUES
(1, 'Asha'),
(2, 'Adam'),
(3, 'Ben');

-- Find names starting with A
SELECT id, student_name
FROM students
WHERE student_name LIKE 'A%';
```

### Expected output
| id | student_name |
|---:|---|
| 1 | Asha |
| 2 | Adam |

## Wildcard Guide
| Pattern | Meaning |
|---|---|
| `%` | any number of characters |
| `_` | exactly one character |

## 🔴 Common Mistakes
- Using `=` instead of `LIKE`.
- Forgetting that `%` can match zero or more characters.
- Assuming case sensitivity is always the same everywhere.
- Writing a pattern that is too broad.

## ✅ Best Practices
- Use `%` for flexible searches.
- Use `_` when the length is known.
- Keep patterns simple.
- Test with a small data set first.

## 🧠 When to use it?
Use `LIKE` when searching names, emails, codes, or any text with a known pattern.

## 🔗 Related concepts
- [WHERE clause](01-where-clause.md)
- [Comparison operators](02-comparison-operators.md)
- [REGEXP examples](../04-functions/03-string-functions.md)

## 📝 Quick Revision
- `LIKE` searches text patterns.
- `%` means many characters.
- `_` means one character.
- It helps when we only know part of a value.
- It is used with `WHERE`.

## 🎯 Interview Questions
1. What does `%` mean in `LIKE`? - Any number of characters.
2. What does `_` mean? - Exactly one character.
3. When do we use `LIKE`? - When searching by partial text.
4. Is `LIKE` the same as `=`? - No.
