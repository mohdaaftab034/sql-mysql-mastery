# 04. Triggers

## 🔍 What is it?
A trigger is automatic SQL that runs when an `INSERT`, `UPDATE`, or `DELETE` happens.

## 🤔 Why do we need it?
We use triggers to automate logging, validation, and side effects without making the app do everything.

## 🏠 Real-life analogy
A trigger is like a motion sensor light. When something happens, the light turns on automatically.

## ⚙️ How does it work?
1. A data change happens.
2. The trigger fires before or after the change.
3. The trigger uses `NEW` or `OLD` row values.
4. Extra actions run automatically.

```mermaid
flowchart LR
  A[INSERT / UPDATE / DELETE] --> B[Trigger fires]
  B --> C[Automatic action]
```

## 💻 SQL Example
### Sample data before the query
| id | product_name | price |
|---:|---|---:|
| 1 | Pen | 1.50 |

### Wrong query
```sql
-- WRONG: manually logging every change is easy to forget
SELECT * FROM price_log;
```

### Correct query
```sql
-- Create the main table
CREATE TABLE products (
    id INT PRIMARY KEY,
    product_name VARCHAR(50) NOT NULL,
    price DECIMAL(10, 2) NOT NULL
);

-- Create the log table
CREATE TABLE price_log (
    id INT AUTO_INCREMENT PRIMARY KEY,
    product_id INT NOT NULL,
    old_price DECIMAL(10, 2) NOT NULL,
    new_price DECIMAL(10, 2) NOT NULL,
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO products (id, product_name, price) VALUES (1, 'Pen', 1.50);

DELIMITER //
CREATE TRIGGER before_product_price_update
BEFORE UPDATE ON products
FOR EACH ROW
BEGIN
    INSERT INTO price_log (product_id, old_price, new_price)
    VALUES (OLD.id, OLD.price, NEW.price);
END //
DELIMITER ;

UPDATE products
SET price = 2.00
WHERE id = 1;
```

### Expected output
| product_id | old_price | new_price |
|---:|---:|---:|
| 1 | 1.50 | 2.00 |

## 🔴 Common Mistakes
- Putting too much business logic in triggers.
- Forgetting `OLD` and `NEW` row references.
- Creating hidden side effects that are hard to debug.
- Using triggers when app code is enough.

## ✅ Best Practices
- Keep triggers small and clear.
- Use them for logging and simple automation.
- Document every trigger carefully.
- Test trigger behavior after changes.

## 🧠 When to use it?
Use triggers for automatic logs, audits, and simple rule enforcement.

## 🔗 Related concepts
- [Stored procedures](03-stored-procedures.md)
- [Transactions](05-transactions.md)
- [Constraints](../07-database-design/06-constraints.md)

## 📝 Quick Revision
- Triggers run automatically.
- They fire on insert, update, or delete.
- `NEW` and `OLD` hold row values.
- Keep triggers simple.
- They are useful for audit logs.

## 🎯 Interview Questions
1. What is a trigger? - Automatic SQL that runs after or before data changes.
2. What are `NEW` and `OLD`? - The new and previous row values.
3. When do triggers fire? - On insert, update, or delete.
4. Why use triggers? - For automation like logging.
