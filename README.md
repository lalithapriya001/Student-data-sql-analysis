
# Student Data Analysis using SQL
## Objective
To analyze student performance data using SQL and extract meaningful insights.
## Tools Used
- MySQL / SQLite
- SQL
## Project Description
This project demonstrates how to:
- Design a relational database
- Insert and manage structured data
- Perform data analysis using SQL queries
## Key Features
- Department-wise performance analysis
- Identification of top-performing students
- Attendance-based filtering
- Use of aggregate functions and joins
## Concepts Used
- SELECT, WHERE, ORDER BY
- GROUP BY, HAVING
- INNER JOIN
- Aggregate Functions (AVG, COUNT, SUM)
## Sample Insights
- Average marks per department
- Students scoring above average
- Attendance vs performance analysis
## How to Run
1. Open MySQL / SQLite
2. Run `schema.sql`
3. Run `data.sql`
4. Execute queries from `queries.sql`.
-- STUDENT DATA ANALYSIS PROJECT (SQL)
-- 1. Create Database
CREATE DATABASE student_db;
-- 2. Use Database
USE student_db;
-- 3. Create Table
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name VARCHAR(50),
    department VARCHAR(50),
    marks INT,
    attendance INT
);
-- 4. Insert Sample Data
INSERT INTO students VALUES
(1, 'Priya', 'ECE', 85, 90),
(2, 'Ravi', 'CSE', 78, 85),
(3, 'Anjali', 'ECE', 92, 95),
(4, 'Kiran', 'IT', 74, 80),
(5, 'Sneha', 'CSE', 88, 92),
(6, 'Arjun', 'ECE', 69, 75);
-- 5. DATA ANALYSIS QUERIES
-- View all students
SELECT * FROM students;
-- Average marks per department
SELECT department, AVG(marks) AS avg_marks
FROM students
GROUP BY department;
-- Top-performing students
SELECT name, marks
FROM students
WHERE marks > 85
ORDER BY marks DESC;
-- Students with high attendance
SELECT name, attendance
FROM students
WHERE attendance > 85;
-- Count students per department
SELECT department, COUNT(*) AS total_students
FROM students
GROUP BY department;
-- Students scoring above average
SELECT name, marks
FROM students
WHERE marks > (SELECT AVG(marks) FROM students);
