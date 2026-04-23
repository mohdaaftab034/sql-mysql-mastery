# 04. School Management

## 1) Project Overview
This database tracks students, teachers, courses, enrollments, grades, and attendance.

It is a classic education system design and a strong practice ground for many-to-many relationships.

## 2) Requirements and Entities
- Students
- Teachers
- Courses
- Enrollments
- Grades
- Attendance

```mermaid
erDiagram
  STUDENTS ||--o{ ENROLLMENTS : joins
  COURSES ||--o{ ENROLLMENTS : joins
  TEACHERS ||--o{ COURSES : teaches
  ENROLLMENTS ||--o{ GRADES : gets
  ENROLLMENTS ||--o{ ATTENDANCE : records
```

## 3) CREATE TABLE Statements
```sql
CREATE TABLE students (
    id INT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE teachers (
    id INT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    subject VARCHAR(50) NOT NULL
);

CREATE TABLE courses (
    id INT PRIMARY KEY,
    teacher_id INT NOT NULL,
    course_name VARCHAR(100) NOT NULL,
    FOREIGN KEY (teacher_id) REFERENCES teachers(id)
);

CREATE TABLE enrollments (
    id INT PRIMARY KEY,
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    enrollment_date DATE NOT NULL,
    FOREIGN KEY (student_id) REFERENCES students(id),
    FOREIGN KEY (course_id) REFERENCES courses(id)
);

CREATE TABLE grades (
    id INT PRIMARY KEY,
    enrollment_id INT NOT NULL UNIQUE,
    score INT NOT NULL,
    FOREIGN KEY (enrollment_id) REFERENCES enrollments(id)
);

CREATE TABLE attendance (
    id INT PRIMARY KEY,
    enrollment_id INT NOT NULL,
    attendance_date DATE NOT NULL,
    status VARCHAR(20) NOT NULL,
    FOREIGN KEY (enrollment_id) REFERENCES enrollments(id)
);
```

## 4) Sample Data
```sql
INSERT INTO students VALUES
(1, 'Asha Patel', 'asha@example.com'),
(2, 'Ben Lee', 'ben@example.com');

INSERT INTO teachers VALUES
(1, 'Mr. Khan', 'Math'),
(2, 'Ms. Smith', 'Science');

INSERT INTO courses VALUES
(1, 1, 'Algebra'),
(2, 2, 'Biology');

INSERT INTO enrollments VALUES
(1, 1, 1, '2026-01-10'),
(2, 1, 2, '2026-01-11'),
(3, 2, 1, '2026-01-12');

INSERT INTO grades VALUES
(1, 1, 90),
(2, 2, 85),
(3, 3, 70);

INSERT INTO attendance VALUES
(1, 1, '2026-02-01', 'Present'),
(2, 1, '2026-02-02', 'Absent');
```

## 5) Useful Queries
```sql
SELECT s.full_name AS student, c.course_name
FROM enrollments e
JOIN students s ON e.student_id = s.id
JOIN courses c ON e.course_id = c.id;

SELECT c.course_name, AVG(g.score) AS average_score
FROM grades g
JOIN enrollments e ON g.enrollment_id = e.id
JOIN courses c ON e.course_id = c.id
GROUP BY c.course_name;

SELECT s.full_name, COUNT(*) AS total_courses
FROM enrollments e
JOIN students s ON e.student_id = s.id
GROUP BY s.full_name;

SELECT s.full_name, c.course_name, g.score
FROM grades g
JOIN enrollments e ON g.enrollment_id = e.id
JOIN students s ON e.student_id = s.id
JOIN courses c ON e.course_id = c.id;

SELECT enrollment_id, COUNT(*) AS attendance_days
FROM attendance
GROUP BY enrollment_id;
```

## 6) Common Reports
- Student report card
- Course enrollment list
- Teacher workload
- Attendance summary
- Average score by course

## 📝 Quick Revision
- Students and courses have a many-to-many relationship.
- Enrollments connect students and courses.
- Grades and attendance link to enrollments.
- Teachers teach courses.
- This schema is a good practice database.

## 🎯 Interview Questions
1. Why do we need an enrollments table? - It connects students and courses.
2. Where do grades belong? - On enrollment records.
3. How do we calculate course averages? - With `AVG(score)` grouped by course.
4. What relationship is used for students and courses? - Many-to-many.
