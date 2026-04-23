# 02. Primary and Foreign Keys

## 🔍 What is it?
A primary key uniquely identifies each row. A foreign key points to a primary key in another table.

## 🤔 Why do we need it?
Keys keep rows unique and let tables connect in a safe way.

## 🏠 Real-life analogy
A primary key is like a passport number. A foreign key is like writing that passport number in another form to show a connection.

## ⚙️ How does it work?
1. Choose a unique ID for each table.
2. Use that ID as the primary key.
3. Store the ID in related tables as a foreign key.
4. MySQL checks that the relationship is valid.

```mermaid
flowchart LR
  A[customers.id PK] --> B[orders.customer_id FK]
```

## 💻 SQL Example
### Sample data before the query
Customers
| id | customer_name |
|---:|---|
| 1 | Asha |

Orders
| id | customer_id | total |
|---:|---:|---:|
| 10 | 1 | 100 |

### Wrong query
```sql
-- WRONG: using a foreign key value that does not exist breaks the relationship
INSERT INTO orders (id, customer_id, total) VALUES (11, 99, 200.00);
```

### Correct query
```sql
-- Create parent table
CREATE TABLE customers (
    id INT PRIMARY KEY,
    customer_name VARCHAR(50) NOT NULL
);

-- Create child table with foreign key
CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    total DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customers(id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);

-- Insert rows
INSERT INTO customers (id, customer_name) VALUES (1, 'Asha');
INSERT INTO orders (id, customer_id, total) VALUES (10, 1, 100.00);
```

### Expected output
| rule | result |
|---|---|
| primary key | unique row id |
| foreign key | valid reference to another table |

## 🔴 Common Mistakes
- Forgetting that primary keys must be unique.
- Using unrelated values in foreign key columns.
- Ignoring referential integrity.
- Choosing meaningless key names.

## ✅ Best Practices
- Use short, stable IDs.
- Add foreign keys where relationships exist.
- Use `CASCADE` carefully.
- Keep keys consistent across tables.

## 🧠 When to use it?
Use primary keys in every table and foreign keys whenever tables are related.

## 🔗 Related concepts
- [Relationships](03-relationships.md)
- [Constraints](06-constraints.md)
- [Joins](../05-joins/01-what-are-joins.md)

## 📝 Quick Revision
- Primary key uniquely identifies a row.
- Foreign key points to another table.
- Keys protect relationships.
- `CASCADE` can propagate changes.
- Every table should have a clear key strategy.

## 🎯 Interview Questions
1. What is a primary key? - A unique identifier for a row.
2. What is a foreign key? - A column that references another table’s primary key.
3. Why use foreign keys? - To keep relationships valid.
4. What does `CASCADE` do? - It passes deletes or updates to related rows.
