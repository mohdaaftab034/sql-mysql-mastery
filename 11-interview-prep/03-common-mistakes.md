# 03. Common Mistakes

## 1. Using `= NULL` instead of `IS NULL`
### Wrong
```sql
SELECT * FROM users WHERE email = NULL;
```
### Right
```sql
SELECT * FROM users WHERE email IS NULL;
```
### Why it matters
`NULL` means unknown, so equality checks do not work the way beginners expect.

## 2. Forgetting `WHERE` in `UPDATE`
### Wrong
```sql
UPDATE users SET active = 0;
```
### Right
```sql
UPDATE users SET active = 0 WHERE id = 5;
```
### Why it matters
Without `WHERE`, every row is changed.

## 3. Forgetting `WHERE` in `DELETE`
### Wrong
```sql
DELETE FROM orders;
```
### Right
```sql
DELETE FROM orders WHERE id = 10;
```
### Why it matters
Without `WHERE`, every row is removed.

## 4. Using `SELECT *` in production
### Wrong
```sql
SELECT * FROM users;
```
### Right
```sql
SELECT id, full_name, email FROM users;
```
### Why it matters
Selecting only needed columns is faster and clearer.

## 5. Not using indexes
### Wrong
```sql
SELECT id, email FROM users WHERE email = 'asha@example.com';
```
### Right
```sql
CREATE INDEX idx_users_email ON users(email);
SELECT id, email FROM users WHERE email = 'asha@example.com';
```
### Why it matters
Indexes can speed up search queries.

## 6. Wrong join type
### Wrong
```sql
SELECT c.customer_name, o.id
FROM customers c
INNER JOIN orders o ON c.id = o.customer_id;
```
### Right
```sql
SELECT c.customer_name, o.id
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id;
```
### Why it matters
`INNER JOIN` removes unmatched rows, while `LEFT JOIN` keeps them.

## 7. Ignoring NULL in aggregates
### Wrong
```sql
SELECT AVG(score) FROM students;
```
### Right
```sql
SELECT AVG(COALESCE(score, 0)) FROM students;
```
### Why it matters
`NULL` values are skipped by many aggregates.

## 8. Building SQL with string concatenation
### Wrong
```sql
-- Unsafe in app code
SELECT * FROM users WHERE id = '1 OR 1=1';
```
### Right
```sql
-- Use prepared statements in app code
SELECT * FROM users WHERE id = ?;
```
### Why it matters
String concatenation can lead to SQL injection.

## 9. Not grouping correctly
### Wrong
```sql
SELECT department_id, full_name, COUNT(*) FROM employees GROUP BY department_id;
```
### Right
```sql
SELECT department_id, COUNT(*) FROM employees GROUP BY department_id;
```
### Why it matters
Every selected non-aggregated column must match the grouping logic.

## 10. Forgetting aliases in derived tables
### Wrong
```sql
SELECT * FROM (SELECT department_id, COUNT(*) AS total FROM employees GROUP BY department_id);
```
### Right
```sql
SELECT * FROM (SELECT department_id, COUNT(*) AS total FROM employees GROUP BY department_id) AS t;
```
### Why it matters
MySQL requires an alias for subqueries in `FROM`.

## 📝 Quick Revision
- `NULL` needs `IS NULL`.
- `UPDATE` and `DELETE` need `WHERE`.
- `SELECT *` is usually too broad.
- Joins must match the question.
- Prepared statements are safer than string concatenation.

## 🎯 Interview Questions
1. Why is `= NULL` wrong? - Because `NULL` is not a normal value.
2. What is the biggest danger of `DELETE` without `WHERE`? - It removes every row.
3. Why avoid `SELECT *`? - It returns unnecessary data.
4. Why are prepared statements important? - They help prevent SQL injection.
