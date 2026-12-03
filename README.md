# University Course Management System – Final Project

## Description
A complete MySQL database system demonstrating CRUD operations, joins,
subqueries, aggregations, string & date manipulation, window functions,
and the CASE expression, applied to a University Course Management scenario.

## Tables
| Table | Purpose |
|-------|---------|
| Students | Student master data |
| Courses | Course catalog (FK → Departments) |
| Instructors | Instructor data (FK → Departments) |
| Enrollments | Student ↔ Course mapping (junction table) |
| Departments | Academic departments |

## Features
- Full CRUD on all 5 tables
- INNER and LEFT joins across 3 tables
- Subqueries, GROUP BY + HAVING aggregations
- Date functions: YEAR, MONTHNAME, DATEDIFF, DATE_FORMAT, CURDATE
- String functions: CONCAT, CONCAT_WS, UPPER, LOWER
- Window function: running total with SUM()/COUNT() OVER
- CASE expression for Senior/Junior classification

## Assumptions
- MySQL 8.0+ required (Window Functions).
- A `Salary` column was **added** to the Instructors table to satisfy Query 8
  (the original spec listed no salary field but required a MAX salary query).
- EnrollmentDate / BirthDate use DATE format (YYYY-MM-DD).
- Senior rule: enrollment > 4 years ago from CURDATE() → 'Senior', else 'Junior'.
- Query 12 (`HAVING COUNT > 10`) returns no rows on the sample dataset; a
  threshold of > 2 is also demonstrated to prove the pattern works.
- Sample data is fictional.

## How to Run
1. Install MySQL 8.0 or higher.
2. Open MySQL Workbench or the MySQL command line.
3. Run: `SOURCE schema.sql;`
4. Run: `SOURCE sample_data.sql;`
5. Run: `SOURCE crud_operations.sql;`
6. Execute individual queries from `queries.sql`.

## Author
[Chirag Kori]
