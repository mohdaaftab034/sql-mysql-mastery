# 02. Ecommerce Database

## 1) Project Overview
An ecommerce database stores the data behind an online shop. It tracks users, products, categories, orders, order items, payments, and reviews.

This project teaches us relationships at scale. One order can contain many products, one product can appear in many orders, and users can leave reviews and make payments.

## 2) Requirements and Entities
We need:

- Users: customer profile data
- Categories: product grouping
- Products: product details and price
- Orders: purchase header data
- Order items: line items for each order
- Payments: payment status and method
- Reviews: customer feedback

```mermaid
erDiagram
  USERS ||--o{ ORDERS : places
  ORDERS ||--o{ ORDER_ITEMS : contains
  PRODUCTS ||--o{ ORDER_ITEMS : appears_in
  CATEGORIES ||--o{ PRODUCTS : groups
  ORDERS ||--o| PAYMENTS : paid_by
  USERS ||--o{ REVIEWS : writes
  PRODUCTS ||--o{ REVIEWS : receives
```

## 3) CREATE TABLE Statements
```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE categories (
    id INT PRIMARY KEY,
    category_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE products (
    id INT PRIMARY KEY,
    category_id INT NOT NULL,
    product_name VARCHAR(100) NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    stock INT NOT NULL,
    FOREIGN KEY (category_id) REFERENCES categories(id)
);

CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT NOT NULL,
    order_date DATE NOT NULL,
    order_status VARCHAR(20) NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE order_items (
    id INT PRIMARY KEY,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);

CREATE TABLE payments (
    id INT PRIMARY KEY,
    order_id INT NOT NULL UNIQUE,
    payment_method VARCHAR(20) NOT NULL,
    payment_status VARCHAR(20) NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(id)
);

CREATE TABLE reviews (
    id INT PRIMARY KEY,
    user_id INT NOT NULL,
    product_id INT NOT NULL,
    rating INT NOT NULL,
    review_text VARCHAR(255) NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);
```

## 4) Sample Data
```sql
INSERT INTO users VALUES
(1, 'Asha Patel', 'asha@example.com', '2026-01-01 10:00:00'),
(2, 'Ben Lee', 'ben@example.com', '2026-01-02 10:00:00'),
(3, 'Carlos Diaz', 'carlos@example.com', '2026-01-03 10:00:00');

INSERT INTO categories VALUES
(1, 'Electronics'),
(2, 'Books');

INSERT INTO products VALUES
(1, 1, 'Keyboard', 25.00, 30),
(2, 1, 'Mouse', 15.00, 50),
(3, 2, 'SQL Guide', 20.00, 40);

INSERT INTO orders VALUES
(1, 1, '2026-02-01', 'PAID'),
(2, 2, '2026-02-02', 'PENDING'),
(3, 1, '2026-02-03', 'PAID');

INSERT INTO order_items VALUES
(1, 1, 1, 2, 25.00),
(2, 1, 2, 1, 15.00),
(3, 2, 3, 1, 20.00),
(4, 3, 3, 2, 20.00);

INSERT INTO payments VALUES
(1, 1, 'Card', 'SUCCESS', 65.00),
(2, 2, 'UPI', 'PENDING', 20.00),
(3, 3, 'Card', 'SUCCESS', 40.00);

INSERT INTO reviews VALUES
(1, 1, 1, 5, 'Very good keyboard'),
(2, 2, 3, 4, 'Helpful book'),
(3, 1, 2, 5, 'Smooth mouse');
```

## 5) Useful Queries
### Query 1: Product list with category name
```sql
SELECT p.id, p.product_name, c.category_name, p.price, p.stock
FROM products p
JOIN categories c ON p.category_id = c.id;
```

### Query 2: Orders with customer names
```sql
SELECT o.id, u.full_name, o.order_date, o.order_status
FROM orders o
JOIN users u ON o.user_id = u.id;
```

### Query 3: Order totals
```sql
SELECT oi.order_id, SUM(oi.quantity * oi.unit_price) AS order_total
FROM order_items oi
GROUP BY oi.order_id;
```

### Query 4: Successful payments only
```sql
SELECT order_id, payment_method, amount
FROM payments
WHERE payment_status = 'SUCCESS';
```

### Query 5: Users who placed at least one order
```sql
SELECT DISTINCT u.full_name
FROM users u
JOIN orders o ON u.id = o.user_id;
```

### Query 6: Low-stock products
```sql
SELECT product_name, stock
FROM products
WHERE stock < 40;
```

### Query 7: Product review summary
```sql
SELECT p.product_name, AVG(r.rating) AS avg_rating
FROM products p
JOIN reviews r ON p.id = r.product_id
GROUP BY p.product_name;
```

### Query 8: Orders without payment success
```sql
SELECT o.id, o.order_status, py.payment_status
FROM orders o
LEFT JOIN payments py ON o.id = py.order_id
WHERE py.payment_status <> 'SUCCESS' OR py.payment_status IS NULL;
```

### Query 9: Top customer by spending
```sql
SELECT u.full_name, SUM(oi.quantity * oi.unit_price) AS total_spent
FROM users u
JOIN orders o ON u.id = o.user_id
JOIN order_items oi ON o.id = oi.order_id
GROUP BY u.full_name
ORDER BY total_spent DESC;
```

### Query 10: Product sales count
```sql
SELECT p.product_name, SUM(oi.quantity) AS units_sold
FROM products p
JOIN order_items oi ON p.id = oi.product_id
GROUP BY p.product_name;
```

## 6) Complex Query Example
```sql
SELECT
    u.full_name,
    o.id AS order_id,
    o.order_date,
    SUM(oi.quantity * oi.unit_price) AS order_total,
    CASE
        WHEN py.payment_status = 'SUCCESS' THEN 'Paid'
        WHEN py.payment_status = 'PENDING' THEN 'Waiting for payment'
        ELSE 'Unknown'
    END AS payment_state
FROM users u
JOIN orders o ON u.id = o.user_id
JOIN order_items oi ON o.id = oi.order_id
LEFT JOIN payments py ON o.id = py.order_id
GROUP BY u.full_name, o.id, o.order_date, py.payment_status;
```

## 7) Common Reports
- Daily sales report
- Top selling products
- Unpaid orders
- Customer purchase history
- Average product rating
- Low stock report

## 8) Why This Design Works
The design avoids repeating product and customer information in every order row. It also keeps payments separate from orders, which makes status tracking easier.

This structure is common in real ecommerce systems because it is easy to query and easy to grow.

## 9) Beginner Tips
- Keep order header data in `orders` and line item data in `order_items`.
- Use `LEFT JOIN` when payment may be missing.
- Use foreign keys to protect relationships.
- Store money with `DECIMAL`, not floating-point types.

## 📝 Quick Revision
- Ecommerce systems need users, products, orders, and payments.
- `order_items` stores the products inside each order.
- Joins are the main tool for reporting.
- Foreign keys keep the design safe.
- Reviews and payments are linked to users and orders.

## 🎯 Interview Questions
1. Why do we need `order_items`? - One order can contain many products.
2. Why keep payments separate from orders? - Because payment state can change independently.
3. How do we find top customers? - Sum their order totals with joins and `GROUP BY`.
4. Why use `DECIMAL` for prices? - It is safer for money values.
