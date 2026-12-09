# Employee Management System (PostgreSQL)

A relational database assignment built in **PostgreSQL 18**: two related tables (`departments`, `employees`), sample data, SQL queries, practical analysis and an indexing study.

| | |
|---|---|
| **Author** | Niranjana Vijay K |
| **Database** | PostgreSQL 18 |
| **Tool used** | pgAdmin 4 (Query Tool) |
| **SQL file** | [`employee_management_system.sql`](employee_management_system.sql) |

---

## Table of Contents

1. [Project Structure](#1-project-structure)
2. [Requirements Checklist](#2-requirements-checklist)
3. [How to Run](#3-how-to-run)
4. [Database Design](#4-database-design)
5. [Setup: Tables and Data](#5-setup-tables-and-data)
6. [Section 1: PostgreSQL SQL Queries](#6-section-1-postgresql-sql-queries)
7. [Section 2: Practical SQL and Analysis](#7-section-2-practical-sql-and-analysis)
8. [Section 3: Indexes](#8-section-3-indexes)
9. [Screenshot Index](#9-screenshot-index)
10. [Submission Requirements Status](#10-submission-requirements-status)

---

## 1. Project Structure

```
employee-management-system/
├── README.md                          <- this document
├── employee_management_system.sql     <- ALL SQL in a single file (with comments)
├── results/
│   └── execution_results_log.txt      <- full text output of running the file
└── screenshots/                       <- query execution screenshots (01 to 20)
```

---

## 2. Requirements Checklist

### Setup (tables and data)

| # | Requirement | Status | Where |
|---|---|---|---|
| 1 | Create both tables with appropriate data types and constraints | Done | [Section 5](#5-setup-tables-and-data), [screenshot 01](screenshots/01_table_structure.png) |
| 2 | Relationship between Employees and Departments using a Foreign Key | Done | [Section 5](#5-setup-tables-and-data), [screenshot 02](screenshots/02_foreign_key.png) |
| 3 | Insert at least 10 departments | Done (10) | [screenshot 03](screenshots/03_departments_data.png) |
| 4 | Insert at least 15 employees in different departments | Done (19 across 9 departments) | [screenshot 04](screenshots/04_employees_data.png) |

### Section 1: SQL queries

| # | Requirement | Status | Screenshot |
|---|---|---|---|
| Q1.1 | Retrieve all employee records | Done | [05](screenshots/05_q1_1_all_employees.png) |
| Q1.2 | Employees with salary greater than 40,000 | Done | [06](screenshots/06_q1_2_salary_gt_40000.png) |
| Q1.3 | Employees ordered by salary descending | Done | [07](screenshots/07_q1_3_order_by_salary_desc.png) |
| Q1.4 | Total number of employees | Done | [08](screenshots/08_q1_4_total_employees.png) |
| Q1.5 | Average salary | Done | [09](screenshots/09_q1_5_average_salary.png) |
| Q1.6 | Employees per department using GROUP BY | Done | [10](screenshots/10_q1_6a_group_by_dept_id.png), [11](screenshots/11_q1_6b_group_by_dept_name.png) |
| Q1.7 | Employee names with department names using INNER JOIN | Done | [12](screenshots/12_q1_7_inner_join.png) |

### Section 2: Practical SQL and analysis

| # | Requirement | Status | Screenshot |
|---|---|---|---|
| Q2.1 | Increase salary of IT department by 10% | Done | [13](screenshots/13_q2_1a_it_before.png), [14](screenshots/14_q2_1b_update.png), [15](screenshots/15_q2_1c_it_after.png) |
| Q2.2 | Departments with more than 2 employees (GROUP BY + HAVING) | Done | [16](screenshots/16_q2_2_having.png) |
| Q2.3 | Employee with the highest salary | Done | [17](screenshots/17_q2_3_highest_salary.png) |

### Section 3: Theory and indexes

| # | Requirement | Status | Where |
|---|---|---|---|
| Q3.1 | What is an Index? Why is it important? | Answered | [Section 8](#8-section-3-indexes) |
| Q3.2 | Primary Key Index vs normal Index | Answered | [Section 8](#8-section-3-indexes) |
| Q3.3 | Create an index on `salary` | Done | [screenshot 18](screenshots/18_q3_3_create_index.png) |
| Q3.4 | View indexes; explain SELECT benefit and INSERT/UPDATE impact | Done | [19](screenshots/19_q3_4_view_indexes.png), [20](screenshots/20_q3_4_explain_plan.png) |

---

## 3. How to Run

**Option A: pgAdmin (used for the screenshots)**

1. Open pgAdmin and connect to the server.
2. Right-click **Databases > Create > Database...**, name it `employee_db`, click **Save**.
3. Right-click `employee_db` > **Query Tool**.
4. Open `employee_management_system.sql`, paste it into the Query Tool and press **F5**.

**Option B: psql**

```bash
psql -U postgres -c "CREATE DATABASE employee_db;"
psql -U postgres -d employee_db -f employee_management_system.sql
```

The script starts with `DROP TABLE IF EXISTS`, so it can be re-run safely from scratch.

---

## 4. Database Design

One department has many employees, and each employee belongs to one department (one-to-many). The foreign key therefore sits on the "many" side, `employees.dept_id`.

```mermaid
erDiagram
    DEPARTMENTS ||--o{ EMPLOYEES : "has"
    DEPARTMENTS {
        SERIAL dept_id PK
        VARCHAR_100 dept_name "NOT NULL, UNIQUE"
    }
    EMPLOYEES {
        SERIAL emp_id PK
        VARCHAR_100 emp_name "NOT NULL"
        VARCHAR_150 email "NOT NULL, UNIQUE"
        NUMERIC_10_2 salary "CHECK salary > 0"
        INTEGER dept_id FK
        DATE joining_date "DEFAULT CURRENT_DATE"
    }
```

**Design decisions**

| Choice | Reason |
|---|---|
| `SERIAL PRIMARY KEY` | Auto-increasing unique ID for every row |
| `NUMERIC(10,2)` for salary | Exact decimal type; FLOAT is unsafe for money |
| `NOT NULL` on names and email | These values are required |
| `UNIQUE` on `email` and `dept_name` | No duplicates allowed |
| `CHECK (salary > 0)` | The database itself rejects invalid salaries |
| `DEFAULT CURRENT_DATE` | Joining date is filled in automatically when omitted |
| `FOREIGN KEY (dept_id)` | An employee cannot reference a department that does not exist |

---

## 5. Setup: Tables and Data

### 5.1 Create the tables

```sql
CREATE TABLE departments (
    dept_id    SERIAL       PRIMARY KEY,
    dept_name  VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE employees (
    emp_id        SERIAL        PRIMARY KEY,
    emp_name      VARCHAR(100)  NOT NULL,
    email         VARCHAR(150)  NOT NULL UNIQUE,
    salary        NUMERIC(10,2) CHECK (salary > 0),
    dept_id       INTEGER,
    joining_date  DATE          DEFAULT CURRENT_DATE,
    CONSTRAINT fk_employees_department
        FOREIGN KEY (dept_id) REFERENCES departments (dept_id)
);
```

**Table structure (data types and constraints):**

```sql
SELECT table_name,
       column_name,
       data_type,
       character_maximum_length AS max_length,
       numeric_precision        AS num_precision,
       numeric_scale            AS num_scale,
       is_nullable,
       column_default
FROM   information_schema.columns
WHERE  table_schema = 'public'
  AND  table_name IN ('departments', 'employees')
ORDER  BY table_name, ordinal_position;
```

![Table structure](screenshots/01_table_structure.png)

**Foreign key relationship** (`employees.dept_id` references `departments.dept_id`):

```sql
SELECT conname                      AS constraint_name,
       conrelid::regclass           AS child_table,
       confrelid::regclass          AS parent_table,
       pg_get_constraintdef(oid)    AS definition
FROM   pg_constraint
WHERE  contype = 'f'
  AND  conrelid = 'employees'::regclass;
```

![Foreign key](screenshots/02_foreign_key.png)

### 5.2 Insert data

10 departments and 19 employees were inserted. Every department except `Administration` has at least one employee (kept empty on purpose to show the difference between `INNER JOIN` and `LEFT JOIN`). The full `INSERT` statements are in the [SQL file](employee_management_system.sql).

**Departments (10 rows):**

```sql
SELECT * FROM departments ORDER BY dept_id;
```

![Departments](screenshots/03_departments_data.png)

**Employees (19 rows across 9 departments):**

```sql
SELECT * FROM employees ORDER BY emp_id;
```

![Employees](screenshots/04_employees_data.png)

---

## 6. Section 1: PostgreSQL SQL Queries

### Q1.1 Retrieve all employee records

```sql
SELECT *
FROM   employees;
```

![Q1.1](screenshots/05_q1_1_all_employees.png)

### Q1.2 Employees whose salary is greater than 40,000

```sql
SELECT emp_id, emp_name, salary
FROM   employees
WHERE  salary > 40000;
```

`WHERE` filters rows before they are returned. Expected: **13 rows**.

![Q1.2](screenshots/06_q1_2_salary_gt_40000.png)

### Q1.3 Employees ordered by salary (descending)

```sql
SELECT emp_id, emp_name, salary
FROM   employees
ORDER  BY salary DESC;
```

Expected: Nikhil Joshi (90,000) first.

![Q1.3](screenshots/07_q1_3_order_by_salary_desc.png)

### Q1.4 Total number of employees

```sql
SELECT COUNT(*) AS total_employees
FROM   employees;
```

Expected: **19**.

![Q1.4](screenshots/08_q1_4_total_employees.png)

### Q1.5 Average salary

```sql
SELECT ROUND(AVG(salary), 2) AS average_salary
FROM   employees;
```

Expected: **50473.68** (before the IT raise in Q2.1).

![Q1.5](screenshots/09_q1_5_average_salary.png)

### Q1.6 Employees in each department (GROUP BY)

By department ID:

```sql
SELECT dept_id,
       COUNT(*) AS employee_count
FROM   employees
GROUP  BY dept_id
ORDER  BY dept_id;
```

![Q1.6a](screenshots/10_q1_6a_group_by_dept_id.png)

With department names, also showing departments that have zero employees (`LEFT JOIN`; `COUNT(e.emp_id)` counts only real employees):

```sql
SELECT d.dept_name,
       COUNT(e.emp_id) AS employee_count
FROM   departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id
GROUP  BY d.dept_name
ORDER  BY employee_count DESC, d.dept_name;
```

![Q1.6b](screenshots/11_q1_6b_group_by_dept_name.png)

### Q1.7 Employee names with department names (INNER JOIN)

```sql
SELECT e.emp_name,
       d.dept_name
FROM   employees e
INNER JOIN departments d
        ON e.dept_id = d.dept_id
ORDER  BY d.dept_name, e.emp_name;
```

`INNER JOIN` keeps only rows that match in both tables, so the empty `Administration` department does not appear. Expected: 19 rows.

![Q1.7](screenshots/12_q1_7_inner_join.png)

---

## 7. Section 2: Practical SQL and Analysis

### Q2.1 Increase the salary of all IT employees by 10%

The affected rows are checked first, then updated inside a transaction, then verified. The IT department is found by name with a subquery, so no ID is hard-coded.

**(a) Before the update**

```sql
SELECT e.emp_id, e.emp_name, e.salary AS salary_before
FROM   employees e
WHERE  e.dept_id = (SELECT dept_id FROM departments WHERE dept_name = 'IT')
ORDER  BY e.emp_id;
```

![Q2.1a](screenshots/13_q2_1a_it_before.png)

**(b) The update** (`RETURNING` shows the new values immediately)

```sql
BEGIN;

UPDATE employees
SET    salary = salary * 1.10
WHERE  dept_id = (SELECT dept_id FROM departments WHERE dept_name = 'IT')
RETURNING emp_id, emp_name, salary AS salary_after;

COMMIT;
```

![Q2.1b](screenshots/14_q2_1b_update.png)

**(c) After the update**

```sql
SELECT e.emp_id, e.emp_name, e.salary AS salary_after
FROM   employees e
JOIN   departments d ON e.dept_id = d.dept_id
WHERE  d.dept_name = 'IT'
ORDER  BY e.emp_id;
```

| emp_name | Before | After |
|---|---|---|
| Arjun Menon | 65000.00 | 71500.00 |
| Neha Sharma | 72000.00 | 79200.00 |
| Rahul Verma | 58000.00 | 63800.00 |
| Sneha Pillai | 48000.00 | 52800.00 |

![Q2.1c](screenshots/15_q2_1c_it_after.png)

### Q2.2 Departments with more than 2 employees (GROUP BY and HAVING)

```sql
SELECT d.dept_name,
       COUNT(e.emp_id) AS employee_count
FROM   departments d
JOIN   employees e ON e.dept_id = d.dept_id
GROUP  BY d.dept_name
HAVING COUNT(e.emp_id) > 2
ORDER  BY employee_count DESC;
```

`WHERE` filters rows **before** grouping; `HAVING` filters groups **after** grouping. A condition on `COUNT()` only exists after grouping, so it must be in `HAVING`. Expected: IT (4), Finance (3), Sales (3).

![Q2.2](screenshots/16_q2_2_having.png)

### Q2.3 Employee with the highest salary

```sql
-- Method 1: subquery with MAX() (returns all employees if there is a tie)
SELECT emp_id, emp_name, salary
FROM   employees
WHERE  salary = (SELECT MAX(salary) FROM employees);

-- Method 2: sort and take the first row (returns only one row)
SELECT emp_id, emp_name, salary
FROM   employees
ORDER  BY salary DESC
LIMIT  1;
```

Expected: **Nikhil Joshi, 90000.00**.

![Q2.3](screenshots/17_q2_3_highest_salary.png)

---

## 8. Section 3: Indexes

### Q3.1 What is an Index? Why is indexing important?

An **index** is a separate, sorted data structure (a B-tree by default in PostgreSQL) that stores the values of one or more columns together with pointers to the table rows that contain them. It works like the index at the back of a book: instead of reading every page to find a topic, you look it up and jump straight to the right page.

**Why it matters**

- Without an index, PostgreSQL does a **sequential scan** and reads every row. On millions of rows this is slow.
- With an index it performs an **index scan** and goes directly to the matching rows, making `WHERE`, `JOIN` and `ORDER BY` on that column much faster.
- Indexes also enforce uniqueness (`PRIMARY KEY` and `UNIQUE` constraints use them).
- The trade-off is extra disk space and slower writes (see Q3.4).

### Q3.2 Primary Key Index vs normal Index

| | Primary Key Index | Normal (secondary) Index |
|---|---|---|
| Creation | Automatic when `PRIMARY KEY` is declared | Manual, using `CREATE INDEX` |
| Duplicates | Not allowed (always unique) | Allowed (unless created as `UNIQUE`) |
| NULL values | Not allowed | Allowed |
| How many per table | Only one | Many |
| Purpose | Uniquely identify each row | Speed up searches on a column |
| Example here | `employees_pkey` on `emp_id` | `idx_employees_salary` on `salary` |

Both are B-tree indexes and both speed up lookups. The difference is the rule the primary key index enforces (unique and not null) and that it is created automatically.

### Q3.3 Create an index on the salary column

```sql
CREATE INDEX idx_employees_salary
    ON employees (salary);
```

![Q3.3](screenshots/18_q3_3_create_index.png)

### Q3.4 View the indexes on the Employees table

```sql
SELECT indexname,
       indexdef
FROM   pg_indexes
WHERE  tablename = 'employees'
ORDER  BY indexname;
```

Expected output: three indexes.

| indexname | Origin |
|---|---|
| `employees_email_key` | created automatically by `UNIQUE` on `email` |
| `employees_pkey` | created automatically by `PRIMARY KEY` on `emp_id` |
| `idx_employees_salary` | created manually in Q3.3 |

![Q3.4 indexes](screenshots/19_q3_4_view_indexes.png)

**Proof that the index is usable (`EXPLAIN`).** On a tiny table (19 rows) PostgreSQL correctly prefers a sequential scan because it is cheaper. To demonstrate the index, sequential scans are switched off for the current session only:

```sql
EXPLAIN SELECT * FROM employees WHERE salary > 70000;   -- Seq Scan (table is tiny)

SET enable_seqscan = off;                                -- demo only
EXPLAIN SELECT * FROM employees WHERE salary > 70000;   -- Index Scan using idx_employees_salary
RESET enable_seqscan;
```

![EXPLAIN plan](screenshots/20_q3_4_explain_plan.png)

### How an index affects SELECT, INSERT and UPDATE

**SELECT (faster).** For queries such as `WHERE salary > 70000` or `ORDER BY salary`, PostgreSQL walks the sorted B-tree and jumps directly to the matching rows instead of checking every row. Lookup time grows roughly with log(N) instead of N, so the benefit is large on tables with millions of rows.

**INSERT / UPDATE / DELETE (slower).** The index is a second structure that must always stay sorted and in sync with the table.

- **INSERT:** besides adding the row to the table, PostgreSQL must add an entry to **every** index on that table.
- **UPDATE:** if an indexed column (here `salary`) changes, the old index entry is removed and a new one is added in the correct sorted position.
- **DELETE:** the matching index entries must be removed too.
- Indexes also consume extra disk space.

**Conclusion:** indexes help read-heavy workloads. Index the columns that are often searched, joined or sorted on, and do not index every column.

---

## 9. Screenshot Index

| # | File | Shows |
|---|---|---|
| 01 | [01_table_structure.png](screenshots/01_table_structure.png) | Column names, data types, constraints |
| 02 | [02_foreign_key.png](screenshots/02_foreign_key.png) | Foreign key definition |
| 03 | [03_departments_data.png](screenshots/03_departments_data.png) | 10 departments |
| 04 | [04_employees_data.png](screenshots/04_employees_data.png) | 19 employees |
| 05 | [05_q1_1_all_employees.png](screenshots/05_q1_1_all_employees.png) | Q1.1 |
| 06 | [06_q1_2_salary_gt_40000.png](screenshots/06_q1_2_salary_gt_40000.png) | Q1.2 |
| 07 | [07_q1_3_order_by_salary_desc.png](screenshots/07_q1_3_order_by_salary_desc.png) | Q1.3 |
| 08 | [08_q1_4_total_employees.png](screenshots/08_q1_4_total_employees.png) | Q1.4 |
| 09 | [09_q1_5_average_salary.png](screenshots/09_q1_5_average_salary.png) | Q1.5 |
| 10 | [10_q1_6a_group_by_dept_id.png](screenshots/10_q1_6a_group_by_dept_id.png) | Q1.6 by dept_id |
| 11 | [11_q1_6b_group_by_dept_name.png](screenshots/11_q1_6b_group_by_dept_name.png) | Q1.6 by dept name |
| 12 | [12_q1_7_inner_join.png](screenshots/12_q1_7_inner_join.png) | Q1.7 |
| 13 | [13_q2_1a_it_before.png](screenshots/13_q2_1a_it_before.png) | Q2.1 before |
| 14 | [14_q2_1b_update.png](screenshots/14_q2_1b_update.png) | Q2.1 update |
| 15 | [15_q2_1c_it_after.png](screenshots/15_q2_1c_it_after.png) | Q2.1 after |
| 16 | [16_q2_2_having.png](screenshots/16_q2_2_having.png) | Q2.2 |
| 17 | [17_q2_3_highest_salary.png](screenshots/17_q2_3_highest_salary.png) | Q2.3 |
| 18 | [18_q3_3_create_index.png](screenshots/18_q3_3_create_index.png) | Q3.3 |
| 19 | [19_q3_4_view_indexes.png](screenshots/19_q3_4_view_indexes.png) | Q3.4 indexes |
| 20 | [20_q3_4_explain_plan.png](screenshots/20_q3_4_explain_plan.png) | Q3.4 EXPLAIN |

The complete text output of the script (generated with `psql`) is also saved in [`results/execution_results_log.txt`](results/execution_results_log.txt).

---

## 10. Submission Requirements Status

| # | Requirement | Status |
|---|---|---|
| 1 | Create the database and tables using PostgreSQL | Done: database `employee_db` |
| 2 | All SQL queries in a single `.sql` file | Done: [`employee_management_system.sql`](employee_management_system.sql) |
| 3 | Execute the queries and verify the results | Done: results shown above and in [`results/`](results/execution_results_log.txt) |
| 4 | Comments wherever necessary | Done: every query is explained in the SQL file |
| 5 | Submit the SQL file with screenshots of execution results | Done: [Section 9](#9-screenshot-index) |
