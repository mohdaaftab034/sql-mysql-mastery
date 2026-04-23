# 04. SQL Cheatsheet

## DDL Commands
| Command | Purpose |
|---|---|
| `CREATE` | Make a database object |
| `ALTER` | Change a database object |
| `DROP` | Remove a database object |
| `TRUNCATE` | Remove all rows from a table fast |

## DML Commands
| Command | Purpose |
|---|---|
| `SELECT` | Read data |
| `INSERT` | Add data |
| `UPDATE` | Change data |
| `DELETE` | Remove data |

## Core Clauses
| Clause | Purpose |
|---|---|
| `WHERE` | Filter rows |
| `GROUP BY` | Group rows |
| `HAVING` | Filter groups |
| `ORDER BY` | Sort rows |
| `LIMIT` | Limit row count |

## Join Types
| Join | One-line Description |
|---|---|
| `INNER JOIN` | Only matching rows from both tables |
| `LEFT JOIN` | All rows from left table plus matches |
| `RIGHT JOIN` | All rows from right table plus matches |
| `CROSS JOIN` | Every row with every row |
| `SELF JOIN` | A table joins with itself |

## Aggregate Functions
| Function | Meaning |
|---|---|
| `COUNT` | Count rows or values |
| `SUM` | Add values |
| `AVG` | Average values |
| `MIN` | Smallest value |
| `MAX` | Largest value |

## Common String Functions
| Function | Meaning |
|---|---|
| `CONCAT` | Join strings |
| `CONCAT_WS` | Join with separator |
| `LENGTH` | Length in bytes |
| `CHAR_LENGTH` | Number of characters |
| `UPPER` | Uppercase text |
| `LOWER` | Lowercase text |
| `TRIM` | Remove spaces |
| `SUBSTRING` | Get part of a string |
| `LEFT` | Get left part |
| `RIGHT` | Get right part |
| `REPLACE` | Replace text |
| `INSTR` | Find text position |
| `LOCATE` | Find text position |
| `FORMAT` | Format numbers |

## Common Date and Time Functions
| Function | Meaning |
|---|---|
| `NOW()` | Current date and time |
| `CURDATE()` | Current date |
| `CURTIME()` | Current time |
| `DATE()` | Get date part |
| `TIME()` | Get time part |
| `YEAR()` | Get year |
| `MONTH()` | Get month |
| `DAY()` | Get day |
| `DATE_ADD()` | Add time |
| `DATE_SUB()` | Subtract time |
| `DATEDIFF()` | Difference in days |
| `TIMESTAMPDIFF()` | Difference in units |
| `DATE_FORMAT()` | Custom date format |

## Common Numeric Functions
| Function | Meaning |
|---|---|
| `ROUND` | Round a number |
| `CEIL` | Round up |
| `FLOOR` | Round down |
| `ABS` | Absolute value |
| `MOD` | Remainder |
| `POWER` | Raise to a power |
| `SQRT` | Square root |
| `RAND` | Random number |
| `TRUNCATE` | Cut decimal places |

## Key Data Type Sizes
| Type | Typical Size | Use Case |
|---|---:|---|
| `TINYINT` | 1 byte | Small numbers, booleans |
| `INT` | 4 bytes | Normal integer values |
| `BIGINT` | 8 bytes | Very large integers |
| `DECIMAL` | Fixed precision | Money |
| `DATE` | 3 bytes | Date only |
| `DATETIME` | 8 bytes | Date and time |
| `TIMESTAMP` | 4 bytes | Time-stamped events |
| `CHAR` | Fixed length | Short fixed text |
| `VARCHAR` | Variable length | Normal text |
| `TEXT` | Large text | Long notes |

## Query Execution Order
```text
FROM -> JOIN -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> LIMIT
```

## Quick SQL Style Rules
- Use uppercase for SQL keywords.
- Use lowercase and snake_case for table and column names.
- Write comments for important clauses.
- Use prepared statements in application code.
- Show sample data and expected output when learning.

## 📝 Quick Revision
- DDL changes structure.
- DML changes data.
- Clauses control reading and sorting.
- Joins combine tables.
- Execution order matters when debugging queries.

## 🎯 Interview Questions
1. What is the difference between DDL and DML? - DDL changes structure; DML changes data.
2. Which clause filters grouped data? - `HAVING`.
3. What is the usual SQL execution order? - From join to limit, with filtering and grouping in between.
4. Why use snake_case? - It keeps names readable and consistent.
