# 03. Insert Data

## 🔍 What is it?
`INSERT INTO` adds new rows into a table.

## 🤔 Why do we need it?
A table is empty until we put data into it. Inserting data is how we start using the database.

## 🏠 Real-life analogy
A table is like an attendance sheet. Inserting data is like writing student names into it one by one.

## ⚙️ How does it work?
1. Create the table.
2. List the columns you want to fill.
3. Provide matching values.
4. MySQL stores each row.

```mermaid
flowchart LR
  A[INSERT INTO] --> B[Column list]
  B --> C[Values]
  C --> D[New rows in table]
```

## 💻 SQL Example
### Sample data before the query
| id | student_name | age |
|---:|---|---:|
| 1 | Asha | 20 |
| 2 | Ben | 21 |

### Wrong query
```sql
-- WRONG: values do not match the column type and order
INSERT INTO students VALUES ('Asha', 20, 1);
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    student_name VARCHAR(50) NOT NULL,
    age INT NOT NULL
);

-- Insert one row
INSERT INTO students (student_name, age) VALUES
('Asha', 20);

-- Insert multiple rows
INSERT INTO students (student_name, age) VALUES
('Ben', 21),
('Carlos', 19),
('Dina', 22);

-- Copy rows from another table
CREATE TABLE new_students LIKE students;
INSERT INTO new_students (student_name, age)
SELECT student_name, age FROM students WHERE age > 20;

SELECT id, student_name, age FROM students;
```

### Expected output
| id | student_name | age |
|---:|---|---:|
| 1 | Asha | 20 |
| 2 | Ben | 21 |
| 3 | Carlos | 19 |
| 4 | Dina | 22 |

## 🔴 Common Mistakes
- Forgetting to match values to the right columns.
- Trying to insert text into a number column.
- Leaving out a required column with `NOT NULL`.
- Not understanding `AUTO_INCREMENT`.

## ✅ Best Practices
- Always list column names in `INSERT`.
- Insert multiple rows together when possible.
- Let `AUTO_INCREMENT` handle IDs.
- Check data types before inserting.

## 🧠 When to use it?
Use `INSERT` whenever you add new users, products, orders, or any other record.

## 🔗 Related concepts
- [Creating databases and tables](01-creating-databases-and-tables.md)
- [Select queries](04-select-queries.md)
- [Update data](05-update-data.md)

## 📝 Quick Revision
- `INSERT INTO` adds rows.
- List columns to keep order clear.
- You can insert many rows at once.
- `AUTO_INCREMENT` creates IDs automatically.
- `INSERT ... SELECT` copies data from another query.

## 🎯 Interview Questions
1. What does `INSERT INTO` do? - It adds new rows to a table.
2. Why list column names? - It avoids mistakes when column order changes.
3. What is `AUTO_INCREMENT`? - A MySQL feature that generates a new number automatically.
4. Can we insert many rows at once? - Yes, by listing multiple value groups.
