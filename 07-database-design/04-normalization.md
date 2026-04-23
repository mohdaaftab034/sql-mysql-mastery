# 04. Normalization

## 🔍 What is it?
Normalization is the process of organizing tables to reduce repeated data.

## 🤔 Why do we need it?
It helps us avoid duplicates, update problems, and confusing data.

## 🏠 Real-life analogy
Normalization is like putting each type of item in its own box instead of mixing everything in one drawer.

## ⚙️ How does it work?
1. Remove repeating groups.
2. Make values atomic.
3. Separate data that depends on different keys.
4. Remove indirect dependencies.

```mermaid
flowchart TB
  A[Messy table] --> B[1NF]
  B --> C[2NF]
  C --> D[3NF]
```

## 💻 SQL Example
### Sample data before the query
| student_name | course1 | course2 |
|---|---|---|
| Asha | Math | Science |

### Wrong query
```sql
-- WRONG: repeating columns like course1 and course2 make scaling hard
CREATE TABLE bad_students (student_name VARCHAR(50), course1 VARCHAR(50), course2 VARCHAR(50));
```

### Correct query
```sql
-- Better design with separate tables
CREATE TABLE students (
    id INT PRIMARY KEY,
    student_name VARCHAR(50) NOT NULL
);

CREATE TABLE courses (
    id INT PRIMARY KEY,
    course_name VARCHAR(50) NOT NULL
);

CREATE TABLE enrollments (
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES students(id),
    FOREIGN KEY (course_id) REFERENCES courses(id)
);
```

### Expected output
| normal form | goal |
|---|---|
| 1NF | atomic values |
| 2NF | remove partial dependency |
| 3NF | remove transitive dependency |

## 🔴 Common Mistakes
- Keeping repeating columns.
- Storing lists in one cell.
- Splitting tables too much.
- Thinking normalization means more tables forever.

## ✅ Best Practices
- Start with 1NF, then move to 2NF and 3NF.
- Keep values atomic.
- Use junction tables where needed.
- Denormalize only when you have a clear reason.

## 🧠 When to use it?
Use normalization when designing or cleaning a database that has duplicate or repeated data.

## 🔗 Related concepts
- [Schema design](01-what-is-schema-design.md)
- [Relationships](03-relationships.md)
- [Constraints](06-constraints.md)

## 📝 Quick Revision
- Normalization reduces repetition.
- 1NF means atomic values.
- 2NF removes partial dependency.
- 3NF removes transitive dependency.
- Denormalization can be okay for speed in some cases.

## 🎯 Interview Questions
1. What is normalization? - Organizing tables to reduce duplicate data.
2. What is 1NF? - Atomic values with no repeating groups.
3. What is 3NF? - No transitive dependency.
4. Is denormalization always bad? - No, sometimes it is useful for performance.
