# 08. Multiple Joins

## 🔍 What is it?
Multiple joins combine three or more tables in one query.

## 🤔 Why do we need it?
Real systems are split into many tables, so we often need to connect a chain of related data.

## 🏠 Real-life analogy
It is like asking for an order, the customer, the product, and the category all in one report.

## ⚙️ How does it work?
1. Start with the main table.
2. Join the next related table.
3. Continue joining more tables.
4. Build the result one step at a time.

```mermaid
flowchart LR
  A[orders] --> B[order_items]
  B --> C[products]
  C --> D[categories]
```

## 💻 SQL Example
### Sample data before the query
Orders
| id | customer_name |
|---:|---|
| 1 | Asha |

Order items
| id | order_id | product_id | quantity |
|---:|---:|---:|---:|
| 10 | 1 | 100 | 2 |

Products
| id | product_name | category_id |
|---:|---|---:|
| 100 | Pen | 5 |

Categories
| id | category_name |
|---:|---|
| 5 | Stationery |

### Wrong query
```sql
-- WRONG: joining too many tables without clear aliases becomes hard to read
SELECT * FROM orders, order_items, products, categories;
```

### Correct query
```sql
-- Create tables from scratch
CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_name VARCHAR(50) NOT NULL
);

CREATE TABLE order_items (
    id INT PRIMARY KEY,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL
);

CREATE TABLE products (
    id INT PRIMARY KEY,
    product_name VARCHAR(50) NOT NULL,
    category_id INT NOT NULL
);

CREATE TABLE categories (
    id INT PRIMARY KEY,
    category_name VARCHAR(50) NOT NULL
);

-- Insert rows
INSERT INTO orders VALUES (1, 'Asha');
INSERT INTO order_items VALUES (10, 1, 100, 2);
INSERT INTO products VALUES (100, 'Pen', 5);
INSERT INTO categories VALUES (5, 'Stationery');

-- Join step by step
SELECT
    o.id AS order_id,
    o.customer_name,
    p.product_name,
    c.category_name,
    oi.quantity
FROM orders o
JOIN order_items oi ON o.id = oi.order_id
JOIN products p ON oi.product_id = p.id
JOIN categories c ON p.category_id = c.id;
```

### Expected output
| order_id | customer_name | product_name | category_name | quantity |
|---:|---|---|---|---:|
| 1 | Asha | Pen | Stationery | 2 |

## 🔴 Common Mistakes
- Joining without a clear plan.
- Forgetting aliases.
- Writing the wrong join order.
- Not checking each step separately.

## ✅ Best Practices
- Build joins one table at a time.
- Use simple aliases like `o`, `oi`, `p`, and `c`.
- Test each join before adding the next.
- Keep the selected columns focused.

## 🧠 When to use it?
Use multiple joins when a report needs data from several related tables.

## 🔗 Related concepts
- [What are joins?](01-what-are-joins.md)
- [Inner join](02-inner-join.md)
- [Subqueries](../06-subqueries/01-what-is-a-subquery.md)

## 📝 Quick Revision
- Multiple joins connect 3+ tables.
- Build them one step at a time.
- Aliases keep queries readable.
- Real systems often need several joins.
- Test each join before adding the next one.

## 🎯 Interview Questions
1. Why use multiple joins? - To combine data from many related tables.
2. What helps keep them readable? - Clear aliases.
3. Should we build them all at once? - No, step by step is safer.
4. What is a common example? - Orders, items, products, and categories.
