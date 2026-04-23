# 04. Numeric Functions

## 🔍 What is it?
Numeric functions work on numbers. They round, cut, compare, or calculate values.

## 🤔 Why do we need it?
We use them in money calculations, scores, discounts, and other math tasks.

## 🏠 Real-life analogy
Numeric functions are like using a calculator before writing the answer on a bill.

## ⚙️ How does it work?
1. Start with a number.
2. Apply a math function.
3. MySQL returns the result.

```mermaid
flowchart LR
  A[Number] --> B[Math function]
  B --> C[New number]
```

## 💻 SQL Example
### Sample data before the query
| id | price |
|---:|---:|
| 1 | 12.34 |
| 2 | 18.91 |

### Wrong query
```sql
-- WRONG: rounding and truncation are not the same thing
SELECT ROUND(price, 1) FROM products;
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE products (
    id INT PRIMARY KEY,
    price DECIMAL(10, 2) NOT NULL
);

-- Insert rows
INSERT INTO products (id, price) VALUES
(1, 12.34),
(2, 18.91);

-- Show different numeric functions
SELECT
    id,
    price,
    ROUND(price, 1) AS rounded_price,
    FLOOR(price) AS floor_price,
    CEIL(price) AS ceil_price,
    ABS(price - 20) AS distance_from_20,
    MOD(id, 2) AS odd_even_check
FROM products;
```

### Expected output
| id | price | rounded_price | floor_price | ceil_price | distance_from_20 | odd_even_check |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 12.34 | 12.3 | 12 | 13 | 7.66 | 1 |
| 2 | 18.91 | 18.9 | 18 | 19 | 1.09 | 0 |

## 🔴 Common Mistakes
- Confusing `ROUND` and `TRUNCATE`.
- Using floating point types for money.
- Forgetting that `MOD` is the remainder.
- Assuming every math function changes the original table.

## ✅ Best Practices
- Use `DECIMAL` for financial values.
- Choose the function that matches the business rule.
- Test rounding carefully.
- Use aliases for readability.

## 🧠 When to use it?
Use numeric functions for prices, percentages, ranking math, and quick calculations.

## 🔗 Related concepts
- [Aggregate functions](01-aggregate-functions.md)
- [Data types](../02-basics/02-data-types.md)
- [Conditional functions](06-conditional-functions.md)

## 📝 Quick Revision
- Numeric functions work on numbers.
- `ROUND` and `TRUNCATE` are different.
- `CEIL` goes up, `FLOOR` goes down.
- `MOD` gives the remainder.
- `ABS` returns the positive distance.

## 🎯 Interview Questions
1. What does `ROUND` do? - It rounds a number.
2. What does `FLOOR` do? - It rounds down.
3. What does `CEIL` do? - It rounds up.
4. What does `MOD` return? - The remainder after division.
