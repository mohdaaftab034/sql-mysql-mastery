# 03. Relationships

## 🔍 What is it?
Relationships show how tables connect to each other.

## 🤔 Why do we need it?
Real data is connected. Customers place orders, students take courses, and doctors see patients.

## 🏠 Real-life analogy
A relationship is like a family tree or a school system where each person or thing has a connection.

## ⚙️ How does it work?
1. One-to-one means one row connects to one row.
2. One-to-many means one row connects to many rows.
3. Many-to-many means many rows connect to many rows through a junction table.

```mermaid
flowchart LR
  A[One-to-One] --> B[person -> passport]
  C[One-to-Many] --> D[customer -> orders]
  E[Many-to-Many] --> F[students <-> courses via enrollments]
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
| 11 | 1 | 200 |

### Wrong query
```sql
-- WRONG: many-to-many data without a junction table becomes messy
CREATE TABLE student_courses (student_name VARCHAR(50), course_name VARCHAR(50));
```

### Correct query
```sql
-- One-to-many example
CREATE TABLE customers (
    id INT PRIMARY KEY,
    customer_name VARCHAR(50) NOT NULL
);

CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    total DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customers(id)
);

INSERT INTO customers (id, customer_name) VALUES (1, 'Asha');
INSERT INTO orders (id, customer_id, total) VALUES (10, 1, 100.00), (11, 1, 200.00);
```

### Expected output
| relationship | example |
|---|---|
| one-to-one | person and passport |
| one-to-many | customer and orders |
| many-to-many | students and courses |

## 🔴 Common Mistakes
- Using the wrong relationship type.
- Storing many-to-many data without a junction table.
- Duplicating the same values in many rows.
- Ignoring optional relationships.

## ✅ Best Practices
- Model the real-world rule first.
- Use junction tables for many-to-many relationships.
- Keep one-to-many relationships simple.
- Draw the relationship before coding.

## 🧠 When to use it?
Use relationships whenever tables need to connect in a meaningful way.

## 🔗 Related concepts
- [Primary and foreign keys](02-primary-and-foreign-keys.md)
- [ER diagrams](05-er-diagrams.md)
- [Multiple joins](../05-joins/08-multiple-joins.md)

## 📝 Quick Revision
- Relationships connect tables.
- One-to-one, one-to-many, and many-to-many are the main types.
- Many-to-many needs a junction table.
- Keys make relationships work.
- Think about real-world rules first.

## 🎯 Interview Questions
1. What is a one-to-many relationship? - One row in one table relates to many rows in another.
2. What is many-to-many? - Many rows on both sides, handled with a junction table.
3. What is a junction table? - A table that connects two tables in a many-to-many relationship.
4. Which relationship is most common? - One-to-many.
