# 06. Delete Data

## 🔍 What is it?
`DELETE` removes rows from a table.

## 🤔 Why do we need it?
Sometimes data is wrong, old, or no longer needed. Deleting helps keep tables clean.

## 🏠 Real-life analogy
Deleting a row is like throwing away one expired receipt, not burning the whole folder.

## ⚙️ How does it work?
1. Choose the table.
2. Decide which rows should go.
3. Add `WHERE`.
4. MySQL removes only matching rows.

```mermaid
flowchart LR
  A[DELETE FROM] --> B[WHERE condition]
  B --> C[Remove matching rows]
```

## 💻 SQL Example
### Sample data before the query
| id | product_name | is_deleted |
|---:|---|---:|
| 1 | Pen | 0 |
| 2 | Chair | 0 |
| 3 | Book | 0 |

### Wrong query
```sql
-- WRONG: this deletes every row in the table
DELETE FROM products;
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE products (
    id INT PRIMARY KEY,
    product_name VARCHAR(50) NOT NULL,
    is_deleted TINYINT(1) NOT NULL DEFAULT 0
);

-- Insert rows
INSERT INTO products (id, product_name, is_deleted) VALUES
(1, 'Pen', 0),
(2, 'Chair', 0),
(3, 'Book', 0);

-- Hard delete one row
DELETE FROM products
WHERE id = 3;

-- Soft delete one row instead of removing it
UPDATE products
SET is_deleted = 1
WHERE id = 2;

SELECT id, product_name, is_deleted FROM products;
```

### Expected output
| id | product_name | is_deleted |
|---:|---|---:|
| 1 | Pen | 0 |
| 2 | Chair | 1 |

## 🔴 Common Mistakes
- Forgetting `WHERE`.
- Using `DELETE` when a soft delete is safer.
- Thinking `DELETE` and `TRUNCATE` do the same thing.
- Removing rows before checking the filter.

## ✅ Best Practices
- Always test with `SELECT` first.
- Use soft delete when you may need the data later.
- Back up important tables before large deletes.
- Be careful with foreign keys.

## 🧠 When to use it?
Use `DELETE` when data is truly not needed anymore or when business rules say it should be removed.

## 🔗 Related concepts
- [Update data](05-update-data.md)
- [Drop, truncate, alter](07-drop-truncate-alter.md)
- [Constraints](../07-database-design/06-constraints.md)

## 📝 Quick Revision
- `DELETE` removes rows.
- Always use `WHERE`.
- Soft delete keeps the row but marks it inactive.
- `DELETE` is different from `TRUNCATE`.
- Test before you remove.

## 🎯 Interview Questions
1. What does `DELETE` do? - It removes rows from a table.
2. Why is `WHERE` important? - It limits which rows are removed.
3. What is soft delete? - Marking a row as deleted instead of removing it.
4. Is `DELETE` the same as `TRUNCATE`? - No, `TRUNCATE` removes all rows faster.
