# SQL Cheat Sheet

Comprehensive reference for SQL (Structured Query Language) covering basic queries, joins, functions, data definition, data manipulation, and advanced features.

---

## Table of Contents
- [Basic Queries](#basic-queries)
- [Filtering Data](#filtering-data)
- [Sorting and Grouping](#sorting-and-grouping)
- [Joins](#joins)
- [Aggregate Functions](#aggregate-functions)
- [String Functions](#string-functions)
- [Date Functions](#date-functions)
- [Data Definition Language (DDL)](#data-definition-language-ddl)
- [Data Manipulation Language (DML)](#data-manipulation-language-dml)
- [Subqueries](#subqueries)
- [Window Functions](#window-functions)
- [Indexes and Performance](#indexes-and-performance)

---

## Basic Queries

### SELECT Statement
| Operation | Syntax | Example |
|-----------|--------|---------|
| Select All Columns | `SELECT * FROM table` | `SELECT * FROM users` |
| Select Specific Columns | `SELECT col1, col2 FROM table` | `SELECT name, email FROM users` |
| Select Distinct | `SELECT DISTINCT column FROM table` | `SELECT DISTINCT city FROM users` |
| Limit Results | `SELECT * FROM table LIMIT n` | `SELECT * FROM users LIMIT 10` |
| Column Alias | `SELECT column AS alias FROM table` | `SELECT name AS full_name FROM users` |

```sql
-- Basic SELECT examples
SELECT first_name, last_name, email 
FROM employees;

SELECT DISTINCT department 
FROM employees;

SELECT employee_id, 
       first_name + ' ' + last_name AS full_name,
       salary * 1.1 AS increased_salary
FROM employees
LIMIT 5;
```

## Filtering Data

### WHERE Clause
```sql
-- Comparison operators
SELECT * FROM products WHERE price > 100;
SELECT * FROM products WHERE price >= 50 AND price <= 200;
SELECT * FROM products WHERE category = 'Electronics';
SELECT * FROM products WHERE category != 'Books';

-- IN operator
SELECT * FROM employees WHERE department IN ('IT', 'HR', 'Finance');

-- BETWEEN operator
SELECT * FROM orders WHERE order_date BETWEEN '2023-01-01' AND '2023-12-31';

-- LIKE pattern matching
SELECT * FROM customers WHERE name LIKE 'John%';      -- Starts with 'John'
SELECT * FROM customers WHERE name LIKE '%son';      -- Ends with 'son'
SELECT * FROM customers WHERE name LIKE '%mark%';    -- Contains 'mark'
SELECT * FROM customers WHERE name LIKE 'J_hn';      -- J + any char + hn

-- NULL handling
SELECT * FROM employees WHERE manager_id IS NULL;
SELECT * FROM employees WHERE manager_id IS NOT NULL;

-- Logical operators
SELECT * FROM products 
WHERE (category = 'Electronics' OR category = 'Books') 
  AND price < 100;
```

### Advanced Filtering
```sql
-- CASE statement
SELECT product_name,
       price,
       CASE 
           WHEN price < 50 THEN 'Cheap'
           WHEN price BETWEEN 50 AND 200 THEN 'Moderate'
           ELSE 'Expensive'
       END AS price_category
FROM products;

-- EXISTS
SELECT * FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o 
    WHERE o.customer_id = c.customer_id
);

-- Regular expressions (MySQL/PostgreSQL)
SELECT * FROM products 
WHERE product_name REGEXP '^[A-Z].*';  -- MySQL
-- WHERE product_name ~ '^[A-Z].*';    -- PostgreSQL
```

## Sorting and Grouping

### ORDER BY
```sql
-- Basic sorting
SELECT * FROM employees ORDER BY last_name;
SELECT * FROM employees ORDER BY last_name ASC;  -- Ascending (default)
SELECT * FROM employees ORDER BY salary DESC;    -- Descending

-- Multiple column sorting
SELECT * FROM employees 
ORDER BY department ASC, salary DESC;

-- Sorting by column position
SELECT first_name, last_name, salary 
FROM employees 
ORDER BY 3 DESC;  -- Sort by salary (3rd column)

-- Sorting with expressions
SELECT first_name, last_name, salary
FROM employees
ORDER BY salary * 0.1 DESC;
```

### GROUP BY and HAVING
```sql
-- Basic grouping
SELECT department, COUNT(*) as employee_count
FROM employees
GROUP BY department;

-- Multiple columns grouping
SELECT department, job_title, AVG(salary) as avg_salary
FROM employees
GROUP BY department, job_title;

-- HAVING clause (filter groups)
SELECT department, AVG(salary) as avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;

-- GROUP BY with ORDER BY
SELECT department, COUNT(*) as count
FROM employees
GROUP BY department
ORDER BY count DESC;
```

## Joins

### Inner Join
```sql
-- Basic INNER JOIN
SELECT e.first_name, e.last_name, d.department_name
FROM employees e
INNER JOIN departments d ON e.department_id = d.department_id;

-- Join multiple tables
SELECT e.first_name, e.last_name, d.department_name, p.project_name
FROM employees e
INNER JOIN departments d ON e.department_id = d.department_id
INNER JOIN employee_projects ep ON e.employee_id = ep.employee_id
INNER JOIN projects p ON ep.project_id = p.project_id;
```

### Outer Joins
```sql
-- LEFT JOIN (LEFT OUTER JOIN)
SELECT c.customer_name, o.order_id, o.order_date
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id;

-- RIGHT JOIN (RIGHT OUTER JOIN)
SELECT e.first_name, d.department_name
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.department_id;

-- FULL OUTER JOIN
SELECT e.first_name, d.department_name
FROM employees e
FULL OUTER JOIN departments d ON e.department_id = d.department_id;
```

### Self Join and Cross Join
```sql
-- Self JOIN (finding employees and their managers)
SELECT e.first_name as employee, m.first_name as manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id;

-- CROSS JOIN (Cartesian product)
SELECT p.product_name, c.category_name
FROM products p
CROSS JOIN categories c;
```

### Join with Complex Conditions
```sql
-- Join with multiple conditions
SELECT o.order_id, c.customer_name, p.product_name
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id AND p.active = 1;

-- Join with date conditions
SELECT e1.first_name, e2.first_name
FROM employees e1
JOIN employees e2 ON e1.department_id = e2.department_id
AND e1.hire_date < e2.hire_date;
```

## Aggregate Functions

### Basic Aggregate Functions
```sql
-- COUNT
SELECT COUNT(*) FROM employees;                    -- Count all rows
SELECT COUNT(DISTINCT department) FROM employees;  -- Count unique departments
SELECT COUNT(manager_id) FROM employees;           -- Count non-NULL values

-- SUM, AVG, MIN, MAX
SELECT 
    SUM(salary) as total_payroll,
    AVG(salary) as average_salary,
    MIN(salary) as lowest_salary,
    MAX(salary) as highest_salary
FROM employees;

-- With grouping
SELECT department,
       COUNT(*) as employee_count,
       AVG(salary) as avg_salary,
       SUM(salary) as total_salary
FROM employees
GROUP BY department;
```

### Advanced Aggregates
```sql
-- STDDEV, VARIANCE (PostgreSQL, SQL Server)
SELECT 
    department,
    AVG(salary) as avg_salary,
    STDDEV(salary) as salary_std_dev
FROM employees
GROUP BY department;

-- String aggregation
-- GROUP_CONCAT (MySQL)
SELECT department, GROUP_CONCAT(first_name SEPARATOR ', ') as employees
FROM employees
GROUP BY department;

-- STRING_AGG (PostgreSQL, SQL Server)
SELECT department, STRING_AGG(first_name, ', ') as employees
FROM employees
GROUP BY department;

-- Conditional aggregation
SELECT 
    department,
    COUNT(*) as total_employees,
    SUM(CASE WHEN salary > 50000 THEN 1 ELSE 0 END) as high_earners,
    AVG(CASE WHEN gender = 'F' THEN salary END) as avg_female_salary
FROM employees
GROUP BY department;
```

## String Functions

### Common String Functions
```sql
-- Length and case
SELECT 
    first_name,
    LENGTH(first_name) as name_length,      -- CHAR_LENGTH in some DBs
    UPPER(first_name) as uppercase,
    LOWER(first_name) as lowercase,
    INITCAP(first_name) as title_case       -- PostgreSQL, Oracle
FROM employees;

-- Substring operations
SELECT 
    email,
    LEFT(email, 5) as first_5_chars,        -- MySQL, SQL Server
    RIGHT(email, 10) as last_10_chars,      -- MySQL, SQL Server
    SUBSTRING(email, 2, 5) as substring,    -- Start at pos 2, length 5
    SUBSTRING(email FROM 2 FOR 5) as sub2   -- PostgreSQL syntax
FROM employees;

-- String manipulation
SELECT 
    first_name,
    last_name,
    CONCAT(first_name, ' ', last_name) as full_name,
    first_name || ' ' || last_name as full_name2,  -- PostgreSQL, Oracle
    TRIM(first_name) as trimmed,
    LTRIM(RTRIM(first_name)) as trimmed2,
    REPLACE(email, '@company.com', '@newcompany.com') as new_email
FROM employees;

-- String searching
SELECT 
    product_name,
    CHARINDEX('Pro', product_name) as position,    -- SQL Server
    INSTR(product_name, 'Pro') as position2,       -- Oracle, MySQL
    POSITION('Pro' IN product_name) as position3   -- PostgreSQL, standard SQL
FROM products
WHERE product_name LIKE '%Pro%';
```

### Pattern Matching and Formatting
```sql
-- LIKE with wildcards
SELECT * FROM products WHERE product_name LIKE 'iPhone%';
SELECT * FROM products WHERE product_name LIKE '%book%';
SELECT * FROM products WHERE sku LIKE 'A_B%';  -- A + any char + B + anything

-- String formatting
SELECT 
    first_name,
    salary,
    FORMAT(salary, 2) as formatted_salary,         -- MySQL
    TO_CHAR(salary, '$999,999.99') as formatted2   -- PostgreSQL, Oracle
FROM employees;

-- Padding
SELECT 
    id,
    LPAD(CAST(id AS VARCHAR), 6, '0') as padded_id  -- Left pad with zeros
FROM employees;
```

## Date Functions

### Current Date and Time
```sql
-- Current date/time functions (vary by database)
SELECT 
    CURRENT_DATE as today,
    CURRENT_TIME as current_time,
    CURRENT_TIMESTAMP as now,
    NOW() as now_mysql,              -- MySQL
    GETDATE() as now_sqlserver,      -- SQL Server
    SYSDATE as now_oracle;           -- Oracle
```

### Date Arithmetic
```sql
-- Date calculations
SELECT 
    hire_date,
    CURRENT_DATE - hire_date as days_employed,           -- PostgreSQL
    DATEDIFF(day, hire_date, GETDATE()) as days_emp2,    -- SQL Server
    DATEDIFF(CURRENT_DATE, hire_date) as days_emp3       -- MySQL
FROM employees;

-- Adding/subtracting time
SELECT 
    order_date,
    order_date + INTERVAL 30 DAY as due_date,           -- MySQL
    order_date + INTERVAL '30 days' as due_date2,       -- PostgreSQL
    DATEADD(day, 30, order_date) as due_date3           -- SQL Server
FROM orders;

-- First/last day of month
SELECT 
    hire_date,
    DATE_TRUNC('month', hire_date) as first_of_month,   -- PostgreSQL
    LAST_DAY(hire_date) as last_of_month                -- MySQL, Oracle
FROM employees;
```

### Date Formatting and Extraction
```sql
-- Extract date parts
SELECT 
    order_date,
    YEAR(order_date) as order_year,
    MONTH(order_date) as order_month,
    DAY(order_date) as order_day,
    EXTRACT(YEAR FROM order_date) as year2,
    EXTRACT(MONTH FROM order_date) as month2,
    EXTRACT(DOW FROM order_date) as day_of_week         -- 0=Sunday
FROM orders;

-- Date formatting
SELECT 
    hire_date,
    TO_CHAR(hire_date, 'YYYY-MM-DD') as formatted,     -- PostgreSQL, Oracle
    DATE_FORMAT(hire_date, '%Y-%m-%d') as formatted2,  -- MySQL
    FORMAT(hire_date, 'yyyy-MM-dd') as formatted3      -- SQL Server
FROM employees;

-- Age calculation
SELECT 
    first_name,
    birth_date,
    AGE(birth_date) as age,                             -- PostgreSQL
    DATEDIFF(year, birth_date, GETDATE()) as age2      -- SQL Server
FROM employees;
```

## Data Definition Language (DDL)

### Creating Tables
```sql
-- Basic table creation
CREATE TABLE employees (
    employee_id INTEGER PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    hire_date DATE,
    salary DECIMAL(10, 2),
    department_id INTEGER,
    manager_id INTEGER
);

-- Table with constraints
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,              -- Auto-incrementing (PostgreSQL)
    customer_id INTEGER NOT NULL,
    order_date DATE DEFAULT CURRENT_DATE,
    total_amount DECIMAL(10, 2) CHECK (total_amount >= 0),
    status VARCHAR(20) DEFAULT 'pending',
    
    CONSTRAINT fk_customer 
        FOREIGN KEY (customer_id) 
        REFERENCES customers(customer_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);

-- Create table from query
CREATE TABLE high_earners AS
SELECT employee_id, first_name, last_name, salary
FROM employees
WHERE salary > 100000;
```

### Modifying Tables
```sql
-- Add column
ALTER TABLE employees 
ADD COLUMN phone VARCHAR(20);

-- Modify column
ALTER TABLE employees 
ALTER COLUMN salary TYPE DECIMAL(12, 2);   -- PostgreSQL
-- MODIFY COLUMN salary DECIMAL(12, 2);    -- MySQL
-- ALTER COLUMN salary DECIMAL(12, 2);     -- SQL Server

-- Drop column
ALTER TABLE employees 
DROP COLUMN phone;

-- Add constraint
ALTER TABLE employees 
ADD CONSTRAINT chk_salary 
CHECK (salary > 0);

-- Drop constraint
ALTER TABLE employees 
DROP CONSTRAINT chk_salary;

-- Rename table
ALTER TABLE employees 
RENAME TO staff;                            -- PostgreSQL, Oracle
-- RENAME TABLE employees TO staff;         -- MySQL
```

### Indexes
```sql
-- Create index
CREATE INDEX idx_employee_last_name 
ON employees (last_name);

-- Composite index
CREATE INDEX idx_employee_dept_salary 
ON employees (department_id, salary DESC);

-- Unique index
CREATE UNIQUE INDEX idx_employee_email 
ON employees (email);

-- Partial index (PostgreSQL)
CREATE INDEX idx_active_employees 
ON employees (last_name) 
WHERE active = true;

-- Drop index
DROP INDEX idx_employee_last_name;
```

## Data Manipulation Language (DML)

### INSERT Statements
```sql
-- Basic insert
INSERT INTO employees (first_name, last_name, email, hire_date, salary)
VALUES ('John', 'Doe', 'john.doe@company.com', '2023-01-15', 75000);

-- Multiple row insert
INSERT INTO employees (first_name, last_name, email, salary)
VALUES 
    ('Jane', 'Smith', 'jane.smith@company.com', 80000),
    ('Bob', 'Johnson', 'bob.johnson@company.com', 65000),
    ('Alice', 'Williams', 'alice.w@company.com', 90000);

-- Insert from query
INSERT INTO archived_employees
SELECT * FROM employees 
WHERE hire_date < '2020-01-01';

-- Insert with conflict handling
-- PostgreSQL
INSERT INTO products (sku, name, price)
VALUES ('ABC123', 'Widget', 29.99)
ON CONFLICT (sku) 
DO UPDATE SET price = EXCLUDED.price;

-- MySQL
INSERT INTO products (sku, name, price)
VALUES ('ABC123', 'Widget', 29.99)
ON DUPLICATE KEY UPDATE price = VALUES(price);
```

### UPDATE Statements
```sql
-- Basic update
UPDATE employees 
SET salary = 82000 
WHERE employee_id = 1;

-- Multiple column update
UPDATE employees 
SET 
    salary = salary * 1.05,
    last_modified = CURRENT_TIMESTAMP
WHERE department_id = 1;

-- Update with JOIN
UPDATE employees e
SET salary = salary * 1.1
FROM departments d
WHERE e.department_id = d.department_id 
  AND d.department_name = 'IT';

-- Conditional update
UPDATE products 
SET price = CASE 
    WHEN category = 'Electronics' THEN price * 0.9
    WHEN category = 'Books' THEN price * 0.95
    ELSE price
END;
```

### DELETE Statements
```sql
-- Basic delete
DELETE FROM employees 
WHERE employee_id = 1;

-- Delete with condition
DELETE FROM orders 
WHERE order_date < '2022-01-01';

-- Delete with JOIN
DELETE e FROM employees e
JOIN departments d ON e.department_id = d.department_id
WHERE d.department_name = 'Temp';

-- Delete all rows (keeping structure)
DELETE FROM temp_table;
-- or faster:
TRUNCATE TABLE temp_table;
```

## Subqueries

### Scalar Subqueries
```sql
-- Subquery returning single value
SELECT first_name, last_name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- Subquery in SELECT
SELECT 
    first_name,
    last_name,
    salary,
    (SELECT AVG(salary) FROM employees) as company_avg,
    salary - (SELECT AVG(salary) FROM employees) as difference
FROM employees;
```

### Correlated Subqueries
```sql
-- Correlated subquery
SELECT first_name, last_name, salary, department_id
FROM employees e1
WHERE salary > (
    SELECT AVG(salary) 
    FROM employees e2 
    WHERE e2.department_id = e1.department_id
);

-- EXISTS with correlated subquery
SELECT customer_name
FROM customers c
WHERE EXISTS (
    SELECT 1 
    FROM orders o 
    WHERE o.customer_id = c.customer_id 
      AND o.order_date >= '2023-01-01'
);
```

### Subqueries with IN/NOT IN
```sql
-- IN subquery
SELECT product_name
FROM products
WHERE category_id IN (
    SELECT category_id 
    FROM categories 
    WHERE category_name IN ('Electronics', 'Books')
);

-- NOT EXISTS (preferred over NOT IN for NULL handling)
SELECT customer_name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1 
    FROM orders o 
    WHERE o.customer_id = c.customer_id
);
```

### Common Table Expressions (CTEs)
```sql
-- Basic CTE
WITH high_earners AS (
    SELECT employee_id, first_name, last_name, salary
    FROM employees
    WHERE salary > 80000
)
SELECT he.first_name, he.last_name, d.department_name
FROM high_earners he
JOIN departments d ON he.employee_id = d.manager_id;

-- Multiple CTEs
WITH 
dept_avg AS (
    SELECT department_id, AVG(salary) as avg_salary
    FROM employees
    GROUP BY department_id
),
above_avg_employees AS (
    SELECT e.*, da.avg_salary
    FROM employees e
    JOIN dept_avg da ON e.department_id = da.department_id
    WHERE e.salary > da.avg_salary
)
SELECT * FROM above_avg_employees;

-- Recursive CTE (organizational hierarchy)
WITH RECURSIVE employee_hierarchy AS (
    -- Base case: top-level managers
    SELECT employee_id, first_name, last_name, manager_id, 1 as level
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive case
    SELECT e.employee_id, e.first_name, e.last_name, e.manager_id, eh.level + 1
    FROM employees e
    JOIN employee_hierarchy eh ON e.manager_id = eh.employee_id
)
SELECT * FROM employee_hierarchy
ORDER BY level, first_name;
```

## Window Functions

### Basic Window Functions
```sql
-- ROW_NUMBER, RANK, DENSE_RANK
SELECT 
    first_name,
    last_name,
    salary,
    department_id,
    ROW_NUMBER() OVER (ORDER BY salary DESC) as row_num,
    RANK() OVER (ORDER BY salary DESC) as rank,
    DENSE_RANK() OVER (ORDER BY salary DESC) as dense_rank
FROM employees;

-- Partition by department
SELECT 
    first_name,
    last_name,
    salary,
    department_id,
    ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY salary DESC) as dept_rank
FROM employees;
```

### Aggregate Window Functions
```sql
-- Running totals and moving averages
SELECT 
    order_date,
    total_amount,
    SUM(total_amount) OVER (ORDER BY order_date) as running_total,
    AVG(total_amount) OVER (
        ORDER BY order_date 
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) as moving_avg_3days
FROM orders
ORDER BY order_date;

-- Cumulative distribution
SELECT 
    first_name,
    salary,
    PERCENT_RANK() OVER (ORDER BY salary) as percentile_rank,
    CUME_DIST() OVER (ORDER BY salary) as cumulative_dist
FROM employees;
```

### Lag and Lead Functions
```sql
-- Compare with previous/next rows
SELECT 
    order_date,
    total_amount,
    LAG(total_amount, 1) OVER (ORDER BY order_date) as prev_amount,
    LEAD(total_amount, 1) OVER (ORDER BY order_date) as next_amount,
    total_amount - LAG(total_amount, 1) OVER (ORDER BY order_date) as change
FROM orders
ORDER BY order_date;

-- First and last values in partition
SELECT 
    department_id,
    first_name,
    salary,
    FIRST_VALUE(salary) OVER (
        PARTITION BY department_id 
        ORDER BY salary DESC
    ) as highest_in_dept,
    LAST_VALUE(salary) OVER (
        PARTITION BY department_id 
        ORDER BY salary DESC
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as lowest_in_dept
FROM employees;
```

## Indexes and Performance

### Query Optimization
```sql
-- Use EXPLAIN to analyze query performance
EXPLAIN SELECT * FROM employees WHERE last_name = 'Smith';

-- EXPLAIN ANALYZE for actual execution stats (PostgreSQL)
EXPLAIN ANALYZE 
SELECT e.first_name, d.department_name
FROM employees e
JOIN departments d ON e.department_id = d.department_id
WHERE e.salary > 50000;

-- Force index usage (MySQL)
SELECT * FROM employees USE INDEX (idx_salary) WHERE salary > 50000;

-- Hints (SQL Server)
SELECT * FROM employees WITH (INDEX(idx_salary)) WHERE salary > 50000;
```

### Performance Best Practices
```sql
-- Use EXISTS instead of IN for subqueries
-- Good:
SELECT * FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);

-- Avoid:
SELECT * FROM customers 
WHERE customer_id IN (SELECT customer_id FROM orders);

-- Use LIMIT/TOP for large result sets
SELECT * FROM products ORDER BY created_date DESC LIMIT 10;  -- MySQL, PostgreSQL
SELECT TOP 10 * FROM products ORDER BY created_date DESC;    -- SQL Server

-- Avoid SELECT * in production
-- Good:
SELECT customer_id, customer_name FROM customers;
-- Avoid:
SELECT * FROM customers;

-- Use appropriate data types
CREATE TABLE optimized_table (
    id INTEGER NOT NULL,           -- Not VARCHAR
    status CHAR(1),               -- Fixed length for status codes
    created_date DATE,            -- Not VARCHAR for dates
    amount DECIMAL(10,2)          -- Not FLOAT for currency
);
```

### Database Maintenance
```sql
-- Update table statistics
ANALYZE TABLE employees;        -- MySQL
ANALYZE employees;              -- PostgreSQL
UPDATE STATISTICS employees;    -- SQL Server

-- Rebuild indexes
ALTER INDEX idx_employee_name REBUILD;  -- SQL Server, Oracle
REINDEX INDEX idx_employee_name;        -- PostgreSQL

-- Check table integrity
CHECK TABLE employees;          -- MySQL
DBCC CHECKDB('database_name');  -- SQL Server
```

---

## Resources
- [SQL Standard Documentation](https://www.iso.org/standard/63555.html)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [SQL Server Documentation](https://docs.microsoft.com/en-us/sql/sql-server/)
- [Oracle Database Documentation](https://docs.oracle.com/en/database/)
- [SQLite Documentation](https://www.sqlite.org/docs.html)

---
*Originally compiled from various sources. Contributions welcome!*