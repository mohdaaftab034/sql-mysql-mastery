# 05. Date and Time Functions

## 🔍 What is it?
Date and time functions help us read, format, and calculate with dates and times.

## 🤔 Why do we need it?
We often need recent users, monthly sales, or overdue tasks. Dates make that possible.

## 🏠 Real-life analogy
These functions are like a calendar and clock built into SQL.

## ⚙️ How does it work?
1. Store dates in date/time columns.
2. Use functions to read parts of the date.
3. Add or subtract time.
4. Format dates for reports.

```mermaid
flowchart LR
  A[Date value] --> B[Extract / add / format]
  B --> C[Useful date result]
```

## 💻 SQL Example
### Sample data before the query
| id | user_name | created_at |
|---:|---|---|
| 1 | Asha | 2026-03-01 |
| 2 | Ben | 2026-03-20 |

### Wrong query
```sql
-- WRONG: comparing dates as plain text is risky and confusing
SELECT * FROM users WHERE created_at > 'last month';
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE users (
    id INT PRIMARY KEY,
    user_name VARCHAR(50) NOT NULL,
    created_at DATE NOT NULL
);

-- Insert rows
INSERT INTO users (id, user_name, created_at) VALUES
(1, 'Asha', '2026-03-01'),
(2, 'Ben', '2026-03-20');

-- Find users created in the last 30 days
SELECT
    id,
    user_name,
    created_at,
    DATE_FORMAT(created_at, '%d %M %Y') AS pretty_date
FROM users
WHERE created_at >= DATE_SUB(CURDATE(), INTERVAL 30 DAY);
```

### Expected output
| id | user_name | created_at | pretty_date |
|---:|---|---|---|
| 1 | Asha | 2026-03-01 | 01 March 2026 |
| 2 | Ben | 2026-03-20 | 20 March 2026 |

## 🔴 Common Mistakes
- Storing dates as text.
- Using string comparison for time logic.
- Forgetting time zones when needed.
- Mixing `DATE`, `DATETIME`, and `TIMESTAMP` without a reason.

## ✅ Best Practices
- Use real date/time types.
- Format dates only when displaying them.
- Use date math functions for comparisons.
- Keep date logic consistent.

## 🧠 When to use it?
Use date and time functions for reports, deadlines, registrations, and time-based filtering.

## 🔗 Related concepts
- [Data types](../02-basics/02-data-types.md)
- [Where clause](../03-filtering-and-sorting/01-where-clause.md)
- [Conditional functions](06-conditional-functions.md)

## 📝 Quick Revision
- Date functions read and change dates.
- `CURDATE()` gets today’s date.
- `DATE_SUB()` moves a date backward.
- `DATE_FORMAT()` changes how a date looks.
- Use real date types, not text.

## 🎯 Interview Questions
1. What does `CURDATE()` return? - Today’s date.
2. What does `DATE_ADD()` do? - It adds time to a date.
3. What does `DATEDIFF()` do? - It returns the difference in days.
4. Why use date functions? - To work with time-based data.
