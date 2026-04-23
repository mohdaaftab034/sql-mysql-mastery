# 07. LIMIT and OFFSET

## 🔍 What is it?
`LIMIT` controls how many rows come back. `OFFSET` skips a number of rows first.

## 🤔 Why do we need it?
We use it for top-N lists and for pagination, where a result is split across multiple pages.

## 🏠 Real-life analogy
Pagination is like reading a book one chapter at a time instead of all pages at once.

## ⚙️ How does it work?
1. Sort the rows.
2. Skip the first few rows with `OFFSET`.
3. Return only the number you want with `LIMIT`.
4. Use the page formula for navigation.

```mermaid
flowchart LR
  A[Sorted rows] --> B[OFFSET skip rows]
  B --> C[LIMIT take rows]
  C --> D[Page result]
```

## 💻 SQL Example
### Sample data before the query
| id | product_name |
|---:|---|
| 1 | Pen |
| 2 | Chair |
| 3 | Book |
| 4 | Mouse |
| 5 | Laptop |

### Wrong query
```sql
-- WRONG: forgetting ORDER BY can make pagination unstable
SELECT id, product_name
FROM products
LIMIT 2 OFFSET 2;
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE products (
    id INT PRIMARY KEY,
    product_name VARCHAR(50) NOT NULL
);

-- Insert rows
INSERT INTO products (id, product_name) VALUES
(1, 'Pen'),
(2, 'Chair'),
(3, 'Book'),
(4, 'Mouse'),
(5, 'Laptop');

-- Page size is 2, page 2 means OFFSET = (2 - 1) * 2 = 2
SELECT id, product_name
FROM products
ORDER BY id
LIMIT 2 OFFSET 2;
```

### Expected output
| id | product_name |
|---:|---|
| 3 | Book |
| 4 | Mouse |

## Pagination Formula
`OFFSET = (page - 1) * pageSize`

## 🔴 Common Mistakes
- Forgetting to sort before paginating.
- Using the wrong offset formula.
- Thinking `LIMIT 0, 10` and `LIMIT 10 OFFSET 0` are different.
- Returning unstable pages without a fixed order.

## ✅ Best Practices
- Always use `ORDER BY` with `LIMIT` and `OFFSET`.
- Keep page sizes small and consistent.
- Use indexed sort columns when possible.
- Show users clear page numbers.

## 🧠 When to use it?
Use `LIMIT` and `OFFSET` in lists, dashboards, APIs, and search results that need paging.

## 🔗 Related concepts
- [ORDER BY](06-order-by.md)
- [WHERE clause](01-where-clause.md)
- [Window functions](../08-advanced-sql/06-window-functions.md)

## 📝 Quick Revision
- `LIMIT` sets how many rows to return.
- `OFFSET` skips rows first.
- Pagination needs a stable `ORDER BY`.
- Page 1 starts with offset 0.
- The formula is simple: `(page - 1) * pageSize`.

## 🎯 Interview Questions
1. What does `LIMIT` do? - It limits the number of rows.
2. What does `OFFSET` do? - It skips rows before returning results.
3. Why do we need `ORDER BY` for pagination? - To keep results stable.
4. What is the offset formula? - `(page - 1) * pageSize`.
