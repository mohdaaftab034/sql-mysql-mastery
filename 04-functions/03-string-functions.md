# 03. String Functions

## 🔍 What is it?
String functions help us join, clean, search, and change text.

## 🤔 Why do we need it?
Real data is messy. Names may have extra spaces, mixed case, or odd formatting, and string functions help clean it.

## 🏠 Real-life analogy
String functions are like editing text in a document. We trim extra spaces, change letters to uppercase, and replace mistakes.

## ⚙️ How does it work?
1. Pick the text value.
2. Apply a string function.
3. MySQL returns the transformed text.
4. Use the result in reports or cleanup tasks.

```mermaid
flowchart LR
  A[Messy text] --> B[String function]
  B --> C[Clean text]
```

## 💻 SQL Example
### Sample data before the query
| id | full_name | city |
|---:|---|---|
| 1 |  aSha khan  | new york |
| 2 | ben lee | london |

### Wrong query
```sql
-- WRONG: this does not clean the data
SELECT full_name FROM users;
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE users (
    id INT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    city VARCHAR(50) NOT NULL
);

-- Insert messy rows
INSERT INTO users (id, full_name, city) VALUES
(1, ' aSha khan  ', 'new york'),
(2, 'ben lee', 'london');

-- Clean and format the text
SELECT
    id,
    CONCAT(UPPER(LEFT(TRIM(full_name), 1)), LOWER(SUBSTRING(TRIM(full_name), 2))) AS fixed_name,
    UPPER(city) AS city_upper,
    LENGTH(TRIM(full_name)) AS name_length,
    REPLACE(city, 'new york', 'New York') AS city_fixed
FROM users;
```

### Expected output
| id | fixed_name | city_upper | name_length | city_fixed |
|---:|---|---|---:|---|
| 1 | Asha khan | NEW YORK | 10 | New York |
| 2 | Ben lee | LONDON | 7 | london |

## 🔴 Common Mistakes
- Forgetting `TRIM` before formatting text.
- Mixing up `LENGTH` and `CHAR_LENGTH`.
- Using the wrong substring positions.
- Replacing text without checking the exact spelling.

## ✅ Best Practices
- Use `TRIM` to remove extra spaces.
- Use `UPPER` and `LOWER` for consistent text.
- Use `CONCAT` to build full strings.
- Clean data before reporting.

## 🧠 When to use it?
Use string functions for names, addresses, product codes, labels, and cleaning imported data.

## 🔗 Related concepts
- [LIKE and wildcards](../03-filtering-and-sorting/04-like-and-wildcards.md)
- [Insert data](../02-basics/03-insert-data.md)
- [Conditional functions](06-conditional-functions.md)

## 📝 Quick Revision
- String functions work on text.
- `TRIM` removes spaces.
- `UPPER` and `LOWER` change case.
- `CONCAT` joins strings.
- They are useful for cleaning messy data.

## 🎯 Interview Questions
1. What does `TRIM` do? - It removes extra spaces.
2. What is the difference between `LENGTH` and `CHAR_LENGTH`? - `LENGTH` counts bytes; `CHAR_LENGTH` counts characters.
3. What does `CONCAT` do? - It joins text values.
4. When do we use string functions? - When cleaning or formatting text.
