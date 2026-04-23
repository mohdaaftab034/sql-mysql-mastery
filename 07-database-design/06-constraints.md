# 06. Constraints

## 🔍 What is it?
Constraints are rules that protect the data in a table.

## 🤔 Why do we need it?
They stop bad data from entering the database and keep values consistent.

## 🏠 Real-life analogy
Constraints are like school rules: a student cannot leave the field blank if a required field must be filled.

## ⚙️ How does it work?
1. Choose the rule.
2. Add it to the column or table.
3. MySQL checks every new value.
4. Invalid data is rejected.

```mermaid
flowchart LR
  A[New data] --> B[Constraint check]
  B --> C[Allowed]
  B --> D[Rejected]
```

## 💻 SQL Example
### Sample data before the query
| id | email | age |
|---:|---|---:|
| 1 | asha@example.com | 20 |

### Wrong query
```sql
-- WRONG: this duplicate email should be blocked by UNIQUE
INSERT INTO users (id, email, age) VALUES (2, 'asha@example.com', 21);
```

### Correct query
```sql
-- Create the table with constraints
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(100) NOT NULL UNIQUE,
    age INT NOT NULL CHECK (age >= 18),
    country VARCHAR(50) NOT NULL DEFAULT 'India'
);

-- Insert rows
INSERT INTO users (id, email, age) VALUES
(1, 'asha@example.com', 20);
```

### Expected output
| constraint | purpose |
|---|---|
| NOT NULL | no missing value |
| UNIQUE | no duplicate value |
| DEFAULT | automatic fallback value |
| CHECK | value must follow a rule |
| PRIMARY KEY | unique row id |
| FOREIGN KEY | valid reference |

## 🔴 Common Mistakes
- Leaving out important constraints.
- Using constraints only in the app, not the database.
- Forgetting that `NOT NULL` and `UNIQUE` solve different problems.
- Adding weak rules to production tables.

## ✅ Best Practices
- Add constraints at table creation time.
- Use `CHECK` for simple business rules.
- Use `DEFAULT` for safe fallback values.
- Let the database enforce data quality.

## 🧠 When to use it?
Use constraints whenever you want the database to protect data quality automatically.

## 🔗 Related concepts
- [Primary and foreign keys](02-primary-and-foreign-keys.md)
- [Normalization](04-normalization.md)
- [Insert data](../02-basics/03-insert-data.md)

## 📝 Quick Revision
- Constraints are rules for data.
- They prevent bad values.
- `NOT NULL`, `UNIQUE`, `DEFAULT`, and `CHECK` are common.
- Keys are also constraints.
- Good constraints save debugging time.

## 🎯 Interview Questions
1. What is a constraint? - A rule that limits what data can be stored.
2. What does `UNIQUE` do? - It prevents duplicate values.
3. What does `CHECK` do? - It enforces a condition.
4. Why use constraints in the database? - To protect data quality.
