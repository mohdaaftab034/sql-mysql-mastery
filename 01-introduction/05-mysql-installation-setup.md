# 05. MySQL Installation Setup

## 🔍 What is it?
This lesson shows how to install MySQL, install MySQL Workbench, log in for the first time, and run a simple query.

## 🤔 Why do we need it?
Before we practice SQL, we need a working database tool on our computer. Once setup is done, we can test every query safely.

## 🏠 Real-life analogy
Installing MySQL is like setting up a kitchen before cooking. We need the stove, pots, and ingredients ready before we can make a meal.

## ⚙️ How does it work?
1. Install MySQL Server.
2. Install MySQL Workbench.
3. Start the server.
4. Log in with the root user.
5. Create a test database.
6. Run your first `SELECT` query.

```mermaid
flowchart LR
  A[Install MySQL Server] --> B[Install Workbench]
  B --> C[Login]
  C --> D[Create database]
  D --> E[Run SELECT]
```

## 💻 SQL Example
### Sample data before the query
| id | message |
|---:|---|
| 1 | Hello MySQL |

### Wrong query
```sql
-- WRONG: you cannot query a database that does not exist yet
SELECT * FROM test_db;
```

### Correct query
```sql
-- Create a test database
CREATE DATABASE test_db;

-- Select the database we want to use
USE test_db;

-- Create a small table
CREATE TABLE greetings (
    id INT PRIMARY KEY,
    message VARCHAR(50) NOT NULL
);

-- Insert one row
INSERT INTO greetings (id, message) VALUES
(1, 'Hello MySQL');

-- Read the row
SELECT
    id,
    message
FROM greetings;
```

### Expected output
| id | message |
|---:|---|
| 1 | Hello MySQL |

## 🔴 Common Mistakes
- Forgetting to start the MySQL server.
- Mixing up the server password and Workbench password.
- Creating a database but not selecting it with `USE`.
- Typing the wrong port number.

## ✅ Best Practices
- Use MySQL Workbench for learning and visual management.
- Write down your root password safely.
- Create a test database before working on real data.
- Keep a local practice database separate from production data.

## 🧠 When to use it?
Use this setup any time you want to practice SQL locally, build a project, or connect another tool such as Node.js or Python.

## 🔗 Related concepts
- [What is MySQL?](03-what-is-mysql.md)
- [Creating databases and tables](../02-basics/01-creating-databases-and-tables.md)
- [MySQL Workbench](../09-mysql-specific/01-mysql-workbench.md)

## 📝 Quick Revision
- Install MySQL Server and Workbench.
- Log in with a valid user.
- Create a test database.
- Use `USE` before creating tables.
- Run a simple `SELECT` to confirm setup.

## 🎯 Interview Questions
1. Why do we need MySQL Workbench? - It helps us run queries and manage databases visually.
2. What is the first thing to do after setup? - Create a test database.
3. Why use `USE database_name`? - It tells MySQL which database to work in.
4. What is a good first query? - A simple `SELECT` from a test table.
