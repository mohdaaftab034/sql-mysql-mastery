# 05. Social Media Database

## 1) Project Overview
This database stores users, posts, comments, likes, followers, and messages. It models a simple social platform.

## 2) Requirements and Entities
- Users
- Posts
- Comments
- Likes
- Followers
- Messages

```mermaid
erDiagram
  USERS ||--o{ POSTS : writes
  USERS ||--o{ COMMENTS : makes
  POSTS ||--o{ COMMENTS : receives
  USERS ||--o{ LIKES : gives
  POSTS ||--o{ LIKES : gets
  USERS ||--o{ FOLLOWERS : follows
  USERS ||--o{ MESSAGES : sends
```

## 3) CREATE TABLE Statements
```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    user_name VARCHAR(50) NOT NULL UNIQUE,
    full_name VARCHAR(100) NOT NULL
);

CREATE TABLE posts (
    id INT PRIMARY KEY,
    user_id INT NOT NULL,
    post_text VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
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

CREATE TABLE likes (
    id INT PRIMARY KEY,
    user_id INT NOT NULL,
    post_id INT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (post_id) REFERENCES posts(id)
);

CREATE TABLE followers (
    follower_id INT NOT NULL,
    following_id INT NOT NULL,
    PRIMARY KEY (follower_id, following_id),
    FOREIGN KEY (follower_id) REFERENCES users(id),
    FOREIGN KEY (following_id) REFERENCES users(id)
);

CREATE TABLE messages (
    id INT PRIMARY KEY,
    sender_id INT NOT NULL,
    receiver_id INT NOT NULL,
    message_text VARCHAR(255) NOT NULL,
    sent_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (sender_id) REFERENCES users(id),
    FOREIGN KEY (receiver_id) REFERENCES users(id)
);
```

## 4) Sample Data
```sql
INSERT INTO users VALUES
(1, 'asha', 'Asha Patel'),
(2, 'ben', 'Ben Lee'),
(3, 'carlos', 'Carlos Diaz');

INSERT INTO posts VALUES
(1, 1, 'Hello world', '2026-02-01 10:00:00'),
(2, 2, 'Learning SQL', '2026-02-02 10:00:00');

INSERT INTO comments VALUES
(1, 1, 2, 'Nice post!'),
(2, 2, 1, 'Great idea!');

INSERT INTO likes VALUES
(1, 2, 1),
(2, 3, 1),
(3, 1, 2);

INSERT INTO followers VALUES
(2, 1),
(3, 1),
(1, 2);

INSERT INTO messages VALUES
(1, 1, 2, 'Hi Ben'),
(2, 2, 1, 'Hello Asha');
```

## 5) Useful Queries
```sql
SELECT p.id, u.user_name, p.post_text
FROM posts p
JOIN users u ON p.user_id = u.id;

SELECT p.post_text, COUNT(l.id) AS total_likes
FROM posts p
LEFT JOIN likes l ON p.id = l.post_id
GROUP BY p.post_text;

SELECT u.user_name AS follower, u2.user_name AS following
FROM followers f
JOIN users u ON f.follower_id = u.id
JOIN users u2 ON f.following_id = u2.id;

SELECT p.post_text, c.comment_text
FROM comments c
JOIN posts p ON c.post_id = p.id;

SELECT sender_id, receiver_id, message_text
FROM messages;
```

## 6) Common Reports
- Most liked posts
- User follower counts
- Latest posts
- Comment activity
- Direct message history

## 📝 Quick Revision
- Users create posts, comments, likes, and messages.
- Followers is a junction table.
- Posts can have many comments and likes.
- Social data is highly relational.
- Joins are essential for timeline and activity reports.

## 🎯 Interview Questions
1. Why use a followers table? - Following is a many-to-many relationship.
2. Where do likes belong? - They link users and posts.
3. How do we count likes per post? - `COUNT` with `LEFT JOIN`.
4. Why is this schema useful? - It models common social app behavior.
