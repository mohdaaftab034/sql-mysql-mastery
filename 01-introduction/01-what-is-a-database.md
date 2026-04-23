# 01. What Is a Database?

## 🔍 What is it?
A database is an organized place to store data. Think of it like a digital filing cabinet where every folder has a clear label and every item has a home.

## 🤔 Why do we need it?
If we store data in random files, it becomes hard to search, update, and protect. A database helps us keep data neat, fast to find, and safe to use.

## 🏠 Real-life analogy
Imagine a school register. Each student has a row, each detail has a column, and the teacher can find any name quickly. That is exactly how a database helps us work with information.

## ⚙️ How does it work?
1. Data is stored in tables.
2. Each table holds one type of thing, like students, products, or orders.
3. Each row is one record.
4. Each column is one piece of information.
5. We can search, filter, update, and delete data without opening many files.

```mermaid
flowchart TB
  A[Database] --> B[Tables]
  B --> C[Rows / Records]
  B --> D[Columns / Fields]
```

## 💻 SQL Example
### Sample data before the query
| id | student_name | grade |
|---:|---|---:|
| 1 | Asha | 90 |
| 2 | Ben | 85 |
| 3 | Carlos | 92 |

### Wrong query
```sql
-- WRONG: this is not enough to create a useful table
SELECT * FROM students;
```

### Correct query
```sql
-- Create a table from scratch
CREATE TABLE students (
    id INT PRIMARY KEY,
    student_name VARCHAR(50) NOT NULL,
    grade INT NOT NULL
);

-- Insert sample rows
INSERT INTO students (id, student_name, grade) VALUES
(1, 'Asha', 90),
(2, 'Ben', 85),
(3, 'Carlos', 92);

-- Read all rows
SELECT
    id,
    student_name,
    grade
FROM students;
```

### Expected output
| id | student_name | grade |
|---:|---|---:|
| 1 | Asha | 90 |
| 2 | Ben | 85 |
| 3 | Carlos | 92 |

## 🔴 Common Mistakes
- Thinking a database is the same as a spreadsheet.
- Putting different things in one table without a clear plan.
- Copying the same data again and again.
- Forgetting that tables should have a clear purpose.

## ✅ Best Practices
- Keep one table for one main idea.
- Use clear names like `students`, `orders`, and `products`.
- Store one value in each cell.
- Add a primary key so each row is unique.

## 🧠 When to use it?
Use a database when you need data that grows, changes often, or must be searched quickly, such as users, orders, lessons, and payments.

## 🔗 Related concepts
- [What is SQL?](02-what-is-sql.md)
- [What is MySQL?](03-what-is-mysql.md)
- [SQL vs NoSQL](04-sql-vs-nosql.md)

## 📝 Quick Revision
- A database stores data in an organized way.
- Tables hold rows and columns.
- It is better than random files for search and updates.
- One table should focus on one thing.
- Clear names make databases easier to understand.

## 🎯 Interview Questions
1. What is a database? - An organized system for storing and managing data.
2. Why not use Excel for everything? - Excel is fine for small tasks, but databases are better for large, shared, and searchable data.
3. What is a table? - A structure that stores related rows and columns.
4. What is a row? - One record in a table.
