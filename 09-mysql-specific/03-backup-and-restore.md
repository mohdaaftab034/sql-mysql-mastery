# 03. Backup and Restore

## 🔍 What is it?
Backup saves a copy of the database. Restore brings the data back from that copy.

## 🤔 Why do we need it?
Backups protect us from mistakes, crashes, or accidental deletes.

## 🏠 Real-life analogy
A backup is like photocopying important documents before you file them away.

## ⚙️ How does it work?
1. Export the database with `mysqldump`.
2. Keep the backup file safe.
3. Restore it with the MySQL client when needed.
4. Automate backups for safety.

```mermaid
flowchart LR
  A[Database] --> B[mysqldump backup]
  B --> C[SQL file]
  C --> D[Restore later]
```

## 💻 SQL Example
### Sample data before the query
| id | item |
|---:|---|
| 1 | Important row |

### Wrong query
```sql
-- WRONG: deleting data without a backup first is risky
DELETE FROM notes;
```

### Correct query
```sql
CREATE DATABASE backup_demo;
USE backup_demo;

CREATE TABLE notes (
    id INT PRIMARY KEY,
    item VARCHAR(100) NOT NULL
);

INSERT INTO notes (id, item) VALUES (1, 'Important row');

-- Example backup command
-- mysqldump -u root -p backup_demo > backup_demo.sql

-- Example restore command
-- mysql -u root -p backup_demo < backup_demo.sql
```

### Expected output
| backup step | purpose |
|---|---|
| mysqldump | create SQL backup file |
| mysql import | restore from backup file |

## 🔴 Common Mistakes
- Backing up too rarely.
- Not testing restores.
- Storing backups in only one place.
- Forgetting about binary logs for point-in-time recovery.

## ✅ Best Practices
- Automate backups.
- Test restore procedures.
- Keep backups off the main server.
- Use binary logs when you need finer recovery.

## 🧠 When to use it?
Use backups before risky changes and as a regular part of database maintenance.

## 🔗 Related concepts
- [User management](02-user-management.md)
- [Transactions](../08-advanced-sql/05-transactions.md)
- [Performance tuning](06-performance-tuning.md)

## 📝 Quick Revision
- Backup protects data.
- Restore recovers data.
- `mysqldump` is the common backup tool.
- Test restore files often.
- Automation is important.

## 🎯 Interview Questions
1. What is `mysqldump`? - A tool for creating SQL backups.
2. What is restore? - Loading the backup back into MySQL.
3. Why test restores? - To make sure backups actually work.
4. Why automate backups? - To reduce the chance of data loss.
