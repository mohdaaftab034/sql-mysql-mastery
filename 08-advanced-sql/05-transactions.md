# 05. Transactions

## 🔍 What is it?
A transaction is a group of SQL actions that should succeed or fail together.

## 🤔 Why do we need it?
Transactions protect data when several changes must stay consistent, like sending money from one account to another.

## 🏠 Real-life analogy
A transaction is like buying a ticket online. If payment fails, the booking should not stay half-complete.

## ⚙️ How does it work?
1. Start the transaction.
2. Run the SQL steps.
3. Commit if everything is correct.
4. Roll back if something goes wrong.

```mermaid
flowchart LR
  A[START TRANSACTION] --> B[Run steps]
  B --> C{Success?}
  C -->|Yes| D[COMMIT]
  C -->|No| E[ROLLBACK]
```

## 💻 SQL Example
### Sample data before the query
| id | account_name | balance |
|---:|---|---:|
| 1 | Asha | 1000 |
| 2 | Ben | 500 |

### Wrong query
```sql
-- WRONG: updating one account without the matching debit/credit step can break the balance
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
```

### Correct query
```sql
-- Create the table from scratch
CREATE TABLE accounts (
    id INT PRIMARY KEY,
    account_name VARCHAR(50) NOT NULL,
    balance DECIMAL(10, 2) NOT NULL
);

INSERT INTO accounts (id, account_name, balance) VALUES
(1, 'Asha', 1000.00),
(2, 'Ben', 500.00);

START TRANSACTION;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

### Expected output
| id | account_name | balance |
|---:|---|---:|
| 1 | Asha | 900.00 |
| 2 | Ben | 600.00 |

## ACID
| Letter | Meaning |
|---|---|
| A | Atomicity: all or nothing |
| C | Consistency: rules stay valid |
| I | Isolation: transactions do not interfere badly |
| D | Durability: committed work stays saved |

## 🔴 Common Mistakes
- Forgetting to commit or roll back.
- Doing half of a transfer and stopping.
- Ignoring errors inside the transaction.
- Changing data without a transaction when multiple steps are linked.

## ✅ Best Practices
- Use transactions for multi-step updates.
- Commit only when everything is correct.
- Roll back on errors.
- Keep transactions short.

## 🧠 When to use it?
Use transactions for payments, transfers, order processing, and any multi-step update that must stay consistent.

## 🔗 Related concepts
- [Stored procedures](03-stored-procedures.md)
- [Triggers](04-triggers.md)
- [Constraints](../07-database-design/06-constraints.md)

## 📝 Quick Revision
- Transactions group multiple steps.
- Use `COMMIT` to save.
- Use `ROLLBACK` to undo.
- ACID describes safe transaction behavior.
- Bank transfers are a classic example.

## 🎯 Interview Questions
1. What is a transaction? - A group of SQL steps that succeed or fail together.
2. What does `COMMIT` do? - It saves the changes.
3. What does `ROLLBACK` do? - It undoes the changes.
4. What does ACID mean? - A set of properties for reliable transactions.
