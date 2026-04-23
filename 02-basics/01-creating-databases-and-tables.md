# 01. Creating Databases and Tables

## 🔍 What is it?
`CREATE DATABASE` makes a new database. `CREATE TABLE` makes a table where we store related data in rows and columns.

## 🤔 Why do we need it?
We need databases and tables before we can store real data. Without them, there is nowhere to put students, products, customers, or orders.

## 🏠 Real-life analogy
A database is like a folder in a filing cabinet. A table is like one sheet inside that folder with a specific purpose.

## ⚙️ How does it work?
1. Create a database.
2. Tell MySQL to use that database.
3. Create a table with columns and rules.
4. Insert data later.

```mermaid
flowchart LR
  A[CREATE DATABASE] --> B[USE database]
  B --> C[CREATE TABLE]
  C --> D[INSERT data]
```

## 💻 SQL Example
### Sample data before the query
| id | first_name | last_name | age |
|---:|---|---|---:|
| 1 | Asha | Khan | 20 |
| 2 | Ben | Lee | 21 |

### Wrong query
```sql
-- WRONG: creating a table without selecting a database first can be confusing
CREATE TABLE students (id INT);
```

### Correct query
```sql
-- Create a new database
CREATE DATABASE school_db;

-- Choose the database we want to use
USE school_db;

-- Create a full table
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    age INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Check what databases and tables exist
SHOW DATABASES;
SHOW TABLES;
DESCRIBE students;
```

### Expected output
| Field | Type | Null | Key | Default | Extra |
|---|---|---|---|---|---|
| id | int | NO | PRI | NULL | auto_increment |
| first_name | varchar(50) | NO |  | NULL |  |
| last_name | varchar(50) | NO |  | NULL |  |
| age | int | NO |  | NULL |  |
| created_at | timestamp | YES |  | CURRENT_TIMESTAMP |  |

## 🔴 Common Mistakes
- Forgetting `USE school_db;` before creating tables.
- Not choosing a primary key.
- Using vague column names.
- Leaving out `NOT NULL` where data is required.

## ✅ Best Practices
- Use clear names like `students` and `orders`.
- Add `PRIMARY KEY` to every table.
- Use `AUTO_INCREMENT` for simple numeric IDs.
- Add `DEFAULT` values for timestamps.

## 🧠 When to use it?
Use this when starting a new project or building a new part of a database.

## 🔗 Related concepts
- [Data types](02-data-types.md)
- [Insert data](03-insert-data.md)
- [Drop, truncate, alter](07-drop-truncate-alter.md)

## 📝 Quick Revision
- `CREATE DATABASE` makes a database.
- `USE` selects the active database.
- `CREATE TABLE` makes a table.
- `DESCRIBE` shows column details.
- Good names and rules keep data clean.

## 🎯 Interview Questions
1. Why do we use `USE`? - To select the database we want to work in.
2. What is a primary key? - A unique identifier for each row.
3. What does `AUTO_INCREMENT` do? - It creates a new number automatically for each row.
4. Why use `NOT NULL`? - To force required data to be filled in.
