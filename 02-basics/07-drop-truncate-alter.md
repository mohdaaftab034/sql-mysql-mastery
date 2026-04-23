# 07. Drop, Truncate, Alter

## 🔍 What is it?
`DROP` removes a whole table, `TRUNCATE` removes all rows quickly, and `ALTER` changes the table structure.

## 🤔 Why do we need it?
As projects grow, we often need to rename columns, remove old columns, or reset test data.

## 🏠 Real-life analogy
`DROP` is like throwing away the whole notebook. `TRUNCATE` is like erasing every page. `ALTER` is like adding or removing pages from the notebook.

## ⚙️ How does it work?
1. Use `DROP` when the table should no longer exist.
2. Use `TRUNCATE` when the table structure stays but the rows should be cleared.
3. Use `ALTER` when the table shape needs to change.

```mermaid
flowchart TB
  A[Table changes] --> B[DROP = remove table]
  A --> C[TRUNCATE = empty rows]
  A --> D[ALTER = change structure]
```

## 💻 SQL Example
### Sample data before the query
| id | full_name | age |
|---:|---|---:|
| 1 | Asha Khan | 20 |
| 2 | Ben Lee | 21 |

### Wrong query
```sql
-- WRONG: dropping a table when you only wanted to rename a column
DROP TABLE students;
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE students (
    id INT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    age INT NOT NULL
);

-- Insert sample rows
INSERT INTO students (id, full_name, age) VALUES
(1, 'Asha Khan', 20),
(2, 'Ben Lee', 21);

-- Add a new column
ALTER TABLE students
ADD COLUMN email VARCHAR(100);

-- Rename a column
ALTER TABLE students
RENAME COLUMN full_name TO student_name;

-- Modify a column type
ALTER TABLE students
MODIFY COLUMN student_name VARCHAR(150) NOT NULL;

-- Drop a column
ALTER TABLE students
DROP COLUMN email;

-- Rename the table
RENAME TABLE students TO learners;

SELECT id, student_name, age FROM learners;
```

### Expected output
| id | student_name | age |
|---:|---|---:|
| 1 | Asha Khan | 20 |
| 2 | Ben Lee | 21 |

## 🔴 Common Mistakes
- Using `DROP` when a smaller change is enough.
- Thinking `TRUNCATE` can be rolled back the same way every time.
- Forgetting that `ALTER` changes the schema, not the data logic.
- Renaming columns without checking queries that depend on them.

## ✅ Best Practices
- Use `ALTER` for structure changes.
- Use `TRUNCATE` only when you want to empty a table fast.
- Use `DROP` only when the table is no longer needed.
- Keep a backup before destructive changes.

## 🧠 When to use it?
Use these commands when cleaning up test data, evolving table design, or removing obsolete objects.

## 🔗 Related concepts
- [Creating databases and tables](01-creating-databases-and-tables.md)
- [Insert data](03-insert-data.md)
- [Constraints](../07-database-design/06-constraints.md)

## 📝 Quick Revision
- `DROP` removes a table.
- `TRUNCATE` removes all rows quickly.
- `ALTER` changes the table structure.
- `RENAME TABLE` changes the table name.
- Destructive commands should be used carefully.

## 🎯 Interview Questions
1. What is the difference between `DROP` and `TRUNCATE`? - `DROP` removes the table, while `TRUNCATE` empties it.
2. What does `ALTER TABLE` do? - It changes the table structure.
3. When should we use `DROP`? - When the table is no longer needed.
4. Can `ALTER` add a column? - Yes.
