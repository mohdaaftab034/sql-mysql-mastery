# 07. CROSS JOIN

## 🔍 What is it?
A cross join returns every combination of rows from the first table and the second table.

## 🤔 Why do we need it?
It is useful when we need all combinations, like size-color combinations or test data generation.

## 🏠 Real-life analogy
It is like pairing every shirt with every pair of pants to see all outfit combinations.

## ⚙️ How does it work?
1. Take every row from table A.
2. Pair it with every row from table B.
3. Return all possible combinations.
4. The row count becomes A times B.

```mermaid
flowchart LR
  A[Rows in table A] --> C[Cross join]
  B[Rows in table B] --> C
  C --> D[All combinations]
```

## 💻 SQL Example
### Sample data before the query
Sizes
| size |
|---|
| S |
| M |

Colors
| color |
|---|
| Red |
| Blue |

### Wrong query
```sql
-- WRONG: expecting a cross product from an inner join is incorrect
SELECT * FROM sizes JOIN colors ON sizes.size = colors.color;
```

### Correct query
```sql
-- Create the tables from scratch
CREATE TABLE sizes (
    size VARCHAR(2) PRIMARY KEY
);

CREATE TABLE colors (
    color VARCHAR(10) PRIMARY KEY
);

-- Insert rows
INSERT INTO sizes (size) VALUES ('S'), ('M');
INSERT INTO colors (color) VALUES ('Red'), ('Blue');

-- Generate every size-color combination
SELECT
    sizes.size,
    colors.color
FROM sizes
CROSS JOIN colors;
```

### Expected output
| size | color |
|---|---|
| S | Red |
| S | Blue |
| M | Red |
| M | Blue |

## 🔴 Common Mistakes
- Forgetting that the result grows fast.
- Using it when a matching join is needed.
- Creating too many rows accidentally.
- Not understanding the multiplication effect.

## ✅ Best Practices
- Use cross joins only when every combination is needed.
- Keep the input tables small.
- Check the row count before running it on large tables.
- Use it carefully in reporting or test data creation.

## 🧠 When to use it?
Use `CROSS JOIN` for combinations, calendars, matrix-style reports, and test data generation.

## 🔗 Related concepts
- [What are joins?](01-what-are-joins.md)
- [Inner join](02-inner-join.md)
- [Multiple joins](08-multiple-joins.md)

## 📝 Quick Revision
- `CROSS JOIN` makes every combination.
- Row count becomes A times B.
- It does not need an `ON` clause.
- It can grow very fast.
- Use it carefully.

## 🎯 Interview Questions
1. What does `CROSS JOIN` return? - Every possible pair of rows.
2. Does it need an `ON` clause? - No.
3. What is the row count formula? - Number of rows in A times number of rows in B.
4. When is it useful? - For combinations and test data.
