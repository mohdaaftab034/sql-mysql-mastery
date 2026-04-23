# 01. What Is Schema Design?

## 🔍 What is it?
Schema design is the plan for how a database will be organized.

## 🤔 Why do we need it?
Good planning keeps data clean, avoids duplicates, and makes future changes easier.

## 🏠 Real-life analogy
Schema design is like drawing a house plan before building the house.

## ⚙️ How does it work?
1. Decide what things you need to store.
2. Split them into tables.
3. Choose keys and relationships.
4. Add rules to protect the data.

```mermaid
flowchart TB
  A[Plan the data] --> B[Create tables]
  B --> C[Add keys and rules]
  C --> D[Maintain clean data]
```

## 💻 SQL Example
### Sample data before the query
| id | customer_name | order_total |
|---:|---|---:|
| 1 | Asha | 100 |
| 2 | Ben | 200 |

### Wrong query
```sql
-- WRONG: storing customers and orders in one messy table causes duplication
CREATE TABLE bad_schema (customer_name VARCHAR(50), order_total DECIMAL(10,2));
```

### Correct query
```sql
-- Create a better design with separate tables
CREATE TABLE customers (
    id INT PRIMARY KEY,
    customer_name VARCHAR(50) NOT NULL
);

CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_total DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customers(id)
);
```

### Expected output
| customers | orders |
|---|---|
| customer rows stored once | order rows linked by customer_id |

## 🔴 Common Mistakes
- Putting everything into one table.
- Copying the same customer data again and again.
- Not planning relationships.
- Ignoring future growth.

## ✅ Best Practices
- Design before inserting large amounts of data.
- Separate different ideas into different tables.
- Use keys to connect tables.
- Keep names clear and consistent.

## 🧠 When to use it?
Use schema design before starting a new database or when fixing a messy one.

## 🔗 Related concepts
- [Primary and foreign keys](02-primary-and-foreign-keys.md)
- [Relationships](03-relationships.md)
- [Normalization](04-normalization.md)

## 📝 Quick Revision
- Schema design is the database plan.
- Good design avoids duplicates.
- Tables should have clear purposes.
- Keys connect related tables.
- Planning saves time later.

## 🎯 Interview Questions
1. What is schema design? - The plan for organizing a database.
2. Why is it important? - It keeps data clean and easy to manage.
3. What is a common mistake? - Putting everything into one table.
4. When should we design the schema? - Before building the database.
