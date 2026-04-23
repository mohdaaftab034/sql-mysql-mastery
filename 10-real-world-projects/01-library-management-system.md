# 01. Library Management System

## 1) Project Overview
A library system tracks books, members, loans, and fines. The goal is simple: know which books exist, who borrowed them, when they are due, and whether they are overdue.

This is a great beginner project because it uses real relationships. We get one-to-many data, joins, date checks, constraints, and summary reports all in one place.

## 2) Requirements and Entities
We need to store books, members, loans, and fines.

- Books: title, author, ISBN, category, available copies
- Members: name, email, phone, join date
- Loans: which member borrowed which book, borrow date, due date, return date
- Fines: loan, amount, paid status

```mermaid
erDiagram
  MEMBERS ||--o{ LOANS : borrows
  BOOKS ||--o{ LOANS : loaned_in
  LOANS ||--o| FINES : may_create
```

## 3) Database Design
The design keeps one fact in one table.

- A book can appear in many loans over time.
- A member can borrow many books.
- A loan belongs to one member and one book.
- A fine belongs to one loan.

## 4) CREATE TABLE Statements
```sql
CREATE TABLE books (
    id INT PRIMARY KEY,
    isbn VARCHAR(20) NOT NULL UNIQUE,
    title VARCHAR(150) NOT NULL,
    author VARCHAR(100) NOT NULL,
    category VARCHAR(50) NOT NULL,
    total_copies INT NOT NULL,
    available_copies INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE members (
    id INT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(20) NOT NULL,
    join_date DATE NOT NULL
);

CREATE TABLE loans (
    id INT PRIMARY KEY,
    book_id INT NOT NULL,
    member_id INT NOT NULL,
    borrow_date DATE NOT NULL,
    due_date DATE NOT NULL,
    return_date DATE NULL,
    FOREIGN KEY (book_id) REFERENCES books(id),
    FOREIGN KEY (member_id) REFERENCES members(id)
);

CREATE TABLE fines (
    id INT PRIMARY KEY,
    loan_id INT NOT NULL UNIQUE,
    amount DECIMAL(10, 2) NOT NULL,
    paid TINYINT(1) NOT NULL DEFAULT 0,
    FOREIGN KEY (loan_id) REFERENCES loans(id)
);
```

## 5) Sample Data
```sql
INSERT INTO books VALUES
(1, '978-0001', 'MySQL Basics', 'A. Khan', 'Databases', 5, 3, '2026-01-01 10:00:00'),
(2, '978-0002', 'Learning SQL', 'B. Lee', 'Databases', 4, 2, '2026-01-02 10:00:00'),
(3, '978-0003', 'Database Design', 'C. Smith', 'Databases', 6, 6, '2026-01-03 10:00:00');

INSERT INTO members VALUES
(1, 'Asha Patel', 'asha@example.com', '111-111', '2026-01-10'),
(2, 'Ben Lee', 'ben@example.com', '222-222', '2026-01-11'),
(3, 'Carlos Diaz', 'carlos@example.com', '333-333', '2026-01-12');

INSERT INTO loans VALUES
(1, 1, 1, '2026-02-01', '2026-02-15', '2026-02-14'),
(2, 2, 2, '2026-02-03', '2026-02-17', NULL),
(3, 3, 1, '2026-02-05', '2026-02-19', NULL);

INSERT INTO fines VALUES
(1, 2, 15.00, 0);
```

## 6) Useful Queries
### Query 1: All books with stock status
```sql
SELECT id, title, total_copies, available_copies,
       CASE WHEN available_copies > 0 THEN 'Available' ELSE 'Out of stock' END AS stock_status
FROM books;
```

### Query 2: Current active loans
```sql
SELECT l.id, m.full_name, b.title, l.borrow_date, l.due_date
FROM loans l
JOIN members m ON l.member_id = m.id
JOIN books b ON l.book_id = b.id
WHERE l.return_date IS NULL;
```

### Query 3: Overdue loans
```sql
SELECT l.id, m.full_name, b.title, l.due_date
FROM loans l
JOIN members m ON l.member_id = m.id
JOIN books b ON l.book_id = b.id
WHERE l.return_date IS NULL AND l.due_date < CURDATE();
```

### Query 4: Members who borrowed more than one book
```sql
SELECT m.full_name, COUNT(*) AS total_loans
FROM loans l
JOIN members m ON l.member_id = m.id
GROUP BY m.full_name
HAVING COUNT(*) > 1;
```

### Query 5: Total fines unpaid
```sql
SELECT SUM(amount) AS unpaid_fines
FROM fines
WHERE paid = 0;
```

### Query 6: Books never borrowed
```sql
SELECT b.title
FROM books b
LEFT JOIN loans l ON b.id = l.book_id
WHERE l.id IS NULL;
```

### Query 7: Top borrowed books
```sql
SELECT b.title, COUNT(*) AS borrow_count
FROM loans l
JOIN books b ON l.book_id = b.id
GROUP BY b.title
ORDER BY borrow_count DESC;
```

### Query 8: Latest loan per member
```sql
SELECT member_id, MAX(borrow_date) AS latest_borrow_date
FROM loans
GROUP BY member_id;
```

## 7) Complex Query Example
```sql
SELECT
    m.full_name,
    b.title,
    l.borrow_date,
    l.due_date,
    CASE
        WHEN l.return_date IS NULL AND l.due_date < CURDATE() THEN 'Overdue'
        WHEN l.return_date IS NULL THEN 'On loan'
        ELSE 'Returned'
    END AS loan_status
FROM loans l
JOIN members m ON l.member_id = m.id
JOIN books b ON l.book_id = b.id;
```

## 8) Common Reports
- Overdue books list
- Member borrowing history
- Most borrowed books
- Unpaid fines report
- Books with low availability

## 9) Why This Design Works
This schema avoids repeating member and book details in every loan row. That keeps updates simple. If a book title changes, we update one row in `books`, not hundreds of loan records.

It also makes reporting easy because joins can rebuild the full story when we need it.

## 10) Beginner Tips
- Use foreign keys so loans cannot point to missing books or members.
- Use `NULL` for `return_date` when a book has not been returned yet.
- Track fine status with a boolean-like column.
- Keep loan and fine logic separate.

## 📝 Quick Revision
- Books, members, loans, and fines are the main tables.
- Loans connect members to books.
- Foreign keys keep relationships valid.
- Joins help build reports.
- `NULL` return dates mean the book is still borrowed.

## 🎯 Interview Questions
1. Why do we need a loans table? - It records which member borrowed which book and when.
2. Why use foreign keys here? - To keep loan records linked to real books and members.
3. How do we find overdue loans? - Check `return_date IS NULL` and `due_date < CURDATE()`.
4. What report is most useful in a library? - Overdue books and borrowing history.
