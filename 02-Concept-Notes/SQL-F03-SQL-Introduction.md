# SQL-F03 — SQL Introduction
2026-12-11, Layer 1 Day 2, foundational Block 1. Teaching complete; assessment unanswered. Paused by learner. No assessment score or completion credit.
## Lesson and revision reference
SQL = Structured Query Language, standardized primarily declarative language for defining, retrieving, manipulating and managing relational data. SELECT retrieves, INSERT adds, UPDATE modifies, DELETE removes, CREATE creates objects, ALTER modifies structure, GRANT manages permissions, COMMIT/ROLLBACK manage transactions. F04 covers categories in depth.
### Declarative vs procedural
Specify WHAT result is required vs HOW to compute it step by step. SQL engine selects physical strategy; procedural extensions T-SQL and PL/SQL also exist.
Employees fixture (employee_id,name,department,salary): (101,Rahul,IT,50000),(102,Priya,HR,70000),(103,Amit,IT,80000),(104,Neha,Finance,40000).
```sql
SELECT name, salary FROM Employees WHERE department = 'IT';
```
Expected result (Rahul,50000),(Amit,80000), order unspecified. Procedural example: iterate employee records, check department, append name/salary for matches.
### Query processing
```mermaid
flowchart TD
 Q[SQL query] --> P[Parser and validation]
 P --> O[Query optimizer]
 O --> L[Execution plan]
 L --> E[Execution engine]
 E --> R[Result set]
```
Simplified architecture; actual engine stages vary. SELECT * FROM Employees WHERE employee_id = 103 can use table scan or index-based lookup depending on structures/statistics/cost. Same logical result via different physical plans; indexes not always faster. Illustrative only, not measured plans.
### SQL standard and dialects
SQL is language; MySQL and SQL Server RDBMS, PostgreSQL object-relational DBMS, SQLite embedded relational engine, T-SQL Microsoft dialect/extensions. ANSI/ISO standard with vendor-specific features. Top 3 by salary: SQLite/MySQL/PostgreSQL SELECT * FROM Employees ORDER BY salary DESC, employee_id LIMIT 3; SQL Server SELECT TOP (3) * FROM Employees ORDER BY salary DESC, employee_id; standard SELECT * FROM Employees ORDER BY salary DESC, employee_id FETCH FIRST 3 ROWS ONLY; expected IDs 103,102,101. SQLite LIMIT, COALESCE/IFNULL, CURRENT_TIMESTAMP, JULIANDAY-based date difference, LENGTH; SQL Server TOP/OFFSET FETCH, COALESCE/ISNULL, CURRENT_TIMESTAMP/GETDATE(), DATEDIFF, LEN. Similar purposes do not imply identical semantics/return types.
### Query structure and conventions
Written order SELECT -> FROM -> WHERE -> GROUP BY -> HAVING -> ORDER BY. Simplified logical order FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> ORDER BY. Physical order may differ. WHERE filters rows, GROUP BY forms groups, HAVING filters groups, SELECT projects expressions, ORDER BY sorts output. Keywords generally case-insensitive; identifiers/string comparisons depend on configuration. Single quotes for strings, numeric literals unquoted; -- line comments, /* block comments */, semicolon statement terminator (requirements vary). Extra WHERE/GROUP BY/HAVING focus at scheduled topics.
### Data Engineering
Extract SELECT; clean CASE/COALESCE/DISTINCT (DISTINCT only when appropriate); transform JOIN/GROUP BY/windows; load INSERT/UPDATE/MERGE; validate COUNT/SUM/EXCEPT; serve views/SELECT. SQL is not a database; dialects vary; do not equate logical and physical execution.
## Pending assessment — exact questions and marks
Q1 (2): Why is SQL considered a primarily declarative language? Explain difference between declarative and procedural programming using a simple example.
Q2 (1.5): Classify SQL, MySQL, SQLite, T-SQL, SQL Server as language, database management system/engine, or SQL dialect.
Q3 (1.5): Arrange Execution engine, Result set, Query optimizer, SQL query, Execution plan, Parser and validation in appropriate simplified query-processing sequence.
Q4 (2): Will exact query SELECT * FROM Employees ORDER BY salary DESC LIMIT 5; work in SQL Server? If not explain why and provide equivalent SQL Server syntax.
Q5 (1.5): Arrange SELECT, WHERE, ORDER BY, HAVING, FROM, GROUP BY in simplified logical processing order.
Q6 (1.5): Two database systems execute same SQL query against equivalent datasets. One uses table scan, another index-based access strategy. Can both return same correct result despite different strategies? Explain why.
## Status and resumption
Resume directly at Q1–Q6 without reteaching unless requested. No answers yet, no score. Illustrative SQL not freshly executed; no runtime claims. F01 first 9.5/10 corrective 2/2; F02 first 10/10; mean first-submission 97.5%, not mastery percentage. F01/F02 delayed recall pending. Foundation Block1 40/120 weighted planned minutes completed (33.33%); F03 15 attempted not credited; pending 80/120 (66.67%). Actual focused time unlogged. F04 20, F05 30, closure 15 planned minutes pending after F03. Prior JOIN work deferred unchanged. Mentor source reconciliation pending. Sequential SQL-only learning, core motto at every new block. No personal reason for pause recorded.
