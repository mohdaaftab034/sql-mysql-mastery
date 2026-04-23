# 02. User Management

## 🔍 What is it?
User management is about creating users and controlling what they can do in MySQL.

## 🤔 Why do we need it?
Not everyone should have full control. Different users need different permissions.

## 🏠 Real-life analogy
It is like giving house keys. Guests may enter one room, but only the owner gets every key.

## ⚙️ How does it work?
1. Create a user.
2. Grant only the needed permissions.
3. Revoke permissions when necessary.
4. Keep the principle of least privilege.

```mermaid
flowchart LR
  A[Create user] --> B[Grant access]
  B --> C[Use least privilege]
  C --> D[Revoke if needed]
```

## 💻 SQL Example
### Sample data before the query
| user | privilege |
|---|---|
| app_user | SELECT |

### Wrong query
```sql
-- WRONG: giving every privilege to every user is unsafe
GRANT ALL PRIVILEGES ON *.* TO 'app_user'@'localhost';
```

### Correct query
```sql
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'StrongPassword123!';
GRANT SELECT, INSERT, UPDATE ON demo_db.* TO 'app_user'@'localhost';
FLUSH PRIVILEGES;
```

### Expected output
| user | allowed actions |
|---|---|
| app_user | SELECT, INSERT, UPDATE |

## 🔴 Common Mistakes
- Giving more access than needed.
- Forgetting to revoke old permissions.
- Using the root user in apps.
- Not checking who can do what.

## ✅ Best Practices
- Follow least privilege.
- Create separate users for apps and admins.
- Review privileges regularly.
- Use strong passwords.

## 🧠 When to use it?
Use user management whenever you need safe access control for a database.

## 🔗 Related concepts
- [Workbench](01-mysql-workbench.md)
- [Backup and restore](03-backup-and-restore.md)
- [Performance tuning](06-performance-tuning.md)

## 📝 Quick Revision
- Users need permissions.
- `GRANT` gives access.
- `REVOKE` removes access.
- Least privilege is the safest rule.
- Do not use root in apps.

## 🎯 Interview Questions
1. What does `GRANT` do? - It gives permissions.
2. What does `REVOKE` do? - It removes permissions.
3. What is least privilege? - Giving only the access that is needed.
4. Why avoid root in apps? - Because it is too powerful.
