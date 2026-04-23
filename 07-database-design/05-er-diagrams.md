# 05. ER Diagrams

## 🔍 What is it?
An ER diagram is a picture of a database that shows entities, attributes, and relationships.

## 🤔 Why do we need it?
It helps us plan the database before we start writing SQL.

## 🏠 Real-life analogy
It is like a map for a city. The streets are relationships and the buildings are tables.

## ⚙️ How does it work?
1. Draw each entity as a box.
2. List attributes inside or near the box.
3. Connect related entities with lines.
4. Show how many rows connect on each side.

```mermaid
erDiagram
  BLOG_USERS ||--o{ POSTS : writes
  POSTS ||--o{ COMMENTS : has
  BLOG_USERS ||--o{ COMMENTS : makes
```

## 💻 SQL Example
### Sample data before the query
| entity | example |
|---|---|
| users | blog readers |
| posts | articles |
| comments | replies |

### Wrong query
```sql
-- WRONG: an ER diagram is not a SQL query
SELECT * FROM users, posts, comments;
```

### Correct query
```sql
-- Example blog tables that match the diagram
CREATE TABLE users (
    id INT PRIMARY KEY,
    user_name VARCHAR(50) NOT NULL
);

CREATE TABLE posts (
    id INT PRIMARY KEY,
    user_id INT NOT NULL,
    title VARCHAR(100) NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE comments (
    id INT PRIMARY KEY,
    post_id INT NOT NULL,
    user_id INT NOT NULL,
    comment_text VARCHAR(255) NOT NULL,
    FOREIGN KEY (post_id) REFERENCES posts(id),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### Expected output
| diagram parts | meaning |
|---|---|
| entities | tables |
| attributes | columns |
| relationships | foreign-key connections |

## 🔴 Common Mistakes
- Confusing an ER diagram with SQL code.
- Forgetting cardinality.
- Not listing all entities first.
- Drawing relationships without keys.

## ✅ Best Practices
- Draw the ER diagram before coding.
- Keep entity names simple.
- Match the diagram to the SQL schema.
- Use tools like MySQL Workbench or dbdiagram.io.

## 🧠 When to use it?
Use ER diagrams when planning a new database or explaining a design to others.

## 🔗 Related concepts
- [Schema design](01-what-is-schema-design.md)
- [Relationships](03-relationships.md)
- [Constraints](06-constraints.md)

## 📝 Quick Revision
- ER diagrams are database maps.
- They show entities, attributes, and relationships.
- Cardinality tells how tables connect.
- They help before coding.
- They make design easier to discuss.

## 🎯 Interview Questions
1. What is an ER diagram? - A visual map of a database.
2. What are entities? - The main things stored, usually tables.
3. What are attributes? - The properties of an entity, usually columns.
4. Why are ER diagrams useful? - They help us plan the database clearly.
