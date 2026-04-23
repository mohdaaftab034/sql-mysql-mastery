# 01. Top 50 SQL Questions

## Basics

| # | Question | Simple Answer | Example Query |
|---:|---|---|---|
| 1 | What is SQL? | SQL is the language we use to talk to databases. | `SELECT * FROM users;` |
| 2 | What is a database? | An organized place to store data. | `CREATE DATABASE school_db;` |
| 3 | What is a table? | A structure with rows and columns. | `CREATE TABLE students (...);` |
| 4 | What is a row? | One record in a table. | `INSERT INTO students ...` |
| 5 | What is a column? | One field of data. | `SELECT first_name FROM students;` |
| 6 | What does `SELECT` do? | Reads data from a table. | `SELECT id, name FROM users;` |
| 7 | What does `INSERT` do? | Adds new rows. | `INSERT INTO users VALUES ...;` |
| 8 | What does `UPDATE` do? | Changes existing rows. | `UPDATE users SET ... WHERE ...;` |
| 9 | What does `DELETE` do? | Removes rows. | `DELETE FROM users WHERE ...;` |
|
## Joins

| # | Question | Simple Answer | Example Query |
|---:|---|---|---|
| 10 | What is a join? | A way to combine related tables. | `SELECT ... FROM a JOIN b ON ...;` |
| 11 | What is `INNER JOIN`? | Returns matching rows in both tables. | `INNER JOIN` |
| 12 | What is `LEFT JOIN`? | Returns all left rows and matching right rows. | `LEFT JOIN` |
| 13 | What is `RIGHT JOIN`? | Returns all right rows and matching left rows. | `RIGHT JOIN` |
| 14 | What is `FULL OUTER JOIN` in MySQL? | Not built in; simulate with `UNION`. | `LEFT JOIN ... UNION RIGHT JOIN ...` |
| 15 | What is a self join? | A table joining with itself. | `FROM employees e JOIN employees m ...` |
| 16 | What is a cross join? | Every row with every row. | `CROSS JOIN` |
| 17 | Why use aliases in joins? | To make table references clear. | `FROM orders o JOIN users u ...` |

## Subqueries

| # | Question | Simple Answer | Example Query |
|---:|---|---|---|
| 18 | What is a subquery? | A query inside another query. | `WHERE score > (SELECT AVG(score) ...)` |
| 19 | What is a correlated subquery? | A subquery that uses the outer query. | `WHERE e2.department = e1.department` |
| 20 | What does `EXISTS` do? | Checks whether rows exist. | `WHERE EXISTS (SELECT 1 ...)` |
| 21 | What does `NOT EXISTS` do? | Checks that no rows exist. | `WHERE NOT EXISTS (...)` |
| 22 | When use `IN`? | When checking a list of values. | `WHERE city IN ('Delhi', 'London')` |
| 23 | What does `BETWEEN` do? | Checks a value in a range. | `WHERE age BETWEEN 18 AND 25` |
| 24 | What is a derived table? | A subquery used in `FROM`. | `FROM (SELECT ...) AS t` |
| 25 | When use `JOIN` vs subquery? | Use joins for direct relationships, subqueries for nested logic. | Depends on the problem |

## Aggregates and Grouping

| # | Question | Simple Answer | Example Query |
|---:|---|---|---|
| 26 | What is `COUNT(*)`? | Counts all rows. | `SELECT COUNT(*) FROM users;` |
| 27 | What is `COUNT(column)`? | Counts non-null values. | `SELECT COUNT(email) FROM users;` |
| 28 | What does `SUM` do? | Adds values. | `SELECT SUM(price) FROM orders;` |
| 29 | What does `AVG` do? | Finds the average. | `SELECT AVG(score) FROM students;` |
| 30 | What does `MIN` do? | Finds the smallest value. | `SELECT MIN(price) FROM products;` |
| 31 | What does `MAX` do? | Finds the largest value. | `SELECT MAX(score) FROM students;` |
| 32 | What is `GROUP BY`? | Groups rows with the same value. | `GROUP BY city` |
| 33 | What is `HAVING`? | Filters groups after grouping. | `HAVING COUNT(*) > 1` |

## Design

| # | Question | Simple Answer | Example Query |
|---:|---|---|---|
| 34 | What is a primary key? | Unique ID for each row. | `PRIMARY KEY (id)` |
| 35 | What is a foreign key? | A link to another table’s key. | `FOREIGN KEY (...) REFERENCES ...` |
| 36 | What is normalization? | Organizing data to reduce duplicates. | Design concept |
| 37 | What is 1NF? | No repeating groups, atomic values. | Design concept |
| 38 | What is 3NF? | No transitive dependency. | Design concept |
| 39 | What is a junction table? | A table that connects many-to-many relationships. | `enrollments` |
| 40 | What is an ER diagram? | A visual map of tables and relationships. | Diagram concept |

## Advanced and MySQL

| # | Question | Simple Answer | Example Query |
|---:|---|---|---|
| 41 | What is a view? | A saved query. | `CREATE VIEW ... AS SELECT ...;` |
| 42 | What is an index? | A structure that speeds up reads. | `CREATE INDEX ...` |
| 43 | What is a transaction? | A group of steps that succeed or fail together. | `START TRANSACTION` |
| 44 | What does `COMMIT` do? | Saves transaction changes. | `COMMIT;` |
| 45 | What does `ROLLBACK` do? | Cancels transaction changes. | `ROLLBACK;` |
| 46 | What is a trigger? | Automatic SQL that runs on data changes. | `CREATE TRIGGER ...` |
| 47 | What is a stored procedure? | Saved SQL logic with a name. | `CALL procedure_name();` |
| 48 | What is a window function? | Calculates across related rows without collapsing them. | `ROW_NUMBER() OVER (...)` |
| 49 | What is a CTE? | A temporary named result inside a query. | `WITH cte AS (...)` |
| 50 | Why use MySQL Workbench? | It helps run queries and manage databases visually. | Tool concept |

## 📝 Quick Revision
- SQL is the language for databases.
- Joins combine related tables.
- Subqueries nest one query inside another.
- Aggregates summarize many rows.
- Advanced features help with reuse, speed, and safety.

## 🎯 Interview Questions
1. What is the difference between `COUNT(*)` and `COUNT(column)`? - `COUNT(*)` counts all rows, while `COUNT(column)` ignores `NULL` values.
2. What is the main use of `LEFT JOIN`? - To keep all rows from the left table, even when there is no match on the right.
3. Why is `EXISTS` useful? - It checks if related rows are present.
4. What is the difference between `GROUP BY` and window functions? - `GROUP BY` collapses rows; window functions keep each row visible.
5. Why are foreign keys important? - They keep table relationships valid.
