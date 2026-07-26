# 📘 MySQL Cheat Sheet - README

A beginner-friendly MySQL reference containing the most commonly used SQL commands with short descriptions and examples.

---

# Database Commands

## SHOW DATABASES
**Description:** Displays all databases available in the MySQL server.

```sql
SHOW DATABASES;
```

---

## CREATE DATABASE
**Description:** Creates a new database.

```sql
CREATE DATABASE [DBNAME];
```

**Example**

```sql
CREATE DATABASE mysql_course;
```

---

## DROP DATABASE
**Description:** Deletes an existing database permanently.

```sql
DROP DATABASE [DBNAME];
```

**Example**

```sql
DROP DATABASE test_db;
```

---

## USE DATABASE
**Description:** Selects a database to work with.

```sql
USE [DBNAME];
```

**Example**

```sql
USE mysql_course;
```

---

# Table Commands

## CREATE TABLE
**Description:** Creates a new table.

```sql
CREATE TABLE [TABLENAME] (COL1 COLTYPE(SIZE) EXTRA...);
```

**Example**

```sql
CREATE TABLE STUDENTS(
ID INT PRIMARY KEY,
NAME VARCHAR(255)
);
```

---

## SHOW TABLES
**Description:** Displays all tables in the current database.

```sql
SHOW TABLES;
```

---

## DESCRIBE TABLE
**Description:** Shows the table structure.

```sql
DESC [TABLENAME];
```

**Example**

```sql
DESC STUDENTS;
```

---

# ALTER TABLE

## ADD COLUMN
**Description:** Adds a new column to an existing table.

```sql
ALTER TABLE [TABLENAME] ADD [COLUMN_NAME] DATATYPE;
```

**Example**

```sql
ALTER TABLE STUDENTS ADD FEES INT;
```

---

## MODIFY COLUMN
**Description:** Changes the datatype of an existing column.

```sql
ALTER TABLE [TABLENAME] MODIFY [COLUMN_NAME] [newDATATYPE];
```

**Example**

```sql
ALTER TABLE STUDENTS MODIFY FEES BIGINT;
```

---

## RENAME COLUMN
**Description:** Renames an existing column.

```sql
ALTER TABLE [TABLENAME] RENAME COLUMN [oldcolname] TO [newcolname];
```

**Example**

```sql
ALTER TABLE STUDENTS RENAME COLUMN NAME TO FULLNAME;
```

---

## DROP COLUMN
**Description:** Removes a column from a table.

```sql
ALTER TABLE [TABLENAME] DROP COLUMN [colname];
```

**Example**

```sql
ALTER TABLE STUDENTS DROP COLUMN FEES;
```

---

# Data Manipulation

## INSERT
**Description:** Inserts new records into a table.

```sql
INSERT INTO [TABLENAME] (cols) VALUES (values);
```

**Example**

```sql
INSERT INTO STUDENTS(ID,NAME,CITY)
VALUES(13,"Dipayan Pradhan","Kolkata");
```

---

## UPDATE
**Description:** Updates existing records.

```sql
UPDATE [TABLENAME] SET col1=VALUE,col2=VALUE,col3=VALUE WHERE ID=?;
```

**Example**

```sql
UPDATE STUDENTS SET CITY="Delhi" WHERE ID=13;
```

---

## DELETE
**Description:** Deletes records from a table.

```sql
DELETE FROM [TABLENAME] WHERE [colname]=?;
```

**Example**

```sql
DELETE FROM STUDENTS WHERE ID=13;
```

---

# SELECT Queries

## SELECT *
**Description:** Displays all records and columns.

```sql
SELECT * FROM [TABLENAME];
```

---

## SELECT Specific Columns
**Description:** Displays selected columns.

```sql
SELECT COL1,COL2 FROM [TABLENAME];
```

**Example**

```sql
SELECT NAME,CITY FROM STUDENTS;
```

---

## DISTINCT
**Description:** Removes duplicate values.

```sql
SELECT DISTINCT [COLNAME] FROM [TABLENAME];
```

**Example**

```sql
SELECT DISTINCT CITY FROM STUDENTS;
```

---

# WHERE Clause

## WHERE
**Description:** Filters records.

```sql
SELECT * FROM [TABLENAME] WHERE [COLNAME]=VALUE;
```

**Example**

```sql
SELECT * FROM STUDENTS WHERE CITY="Kolkata";
```

---

## AND
**Description:** Both conditions must be true.

```sql
SELECT * FROM [TABLENAME] WHERE COL1=VALUE AND COL2=VALUE;
```

---

## OR
**Description:** At least one condition must be true.

```sql
SELECT * FROM [TABLENAME] WHERE COL1=VALUE OR COL2=VALUE;
```

---

## NOT
**Description:** Returns opposite condition.

```sql
SELECT * FROM [TABLENAME] WHERE NOT COL1=VALUE;
```

---

# LIKE Operator

## LIKE
**Description:** Searches matching patterns.

```sql
SELECT * FROM [TABLENAME] WHERE [COLNAME] LIKE 'A%';
```

### Wildcards

### `%`
Represents zero, one, or multiple characters.

Example

```sql
SELECT * FROM STUDENTS
WHERE NAME LIKE 'S%';
```

---

### `_`
Represents exactly one character.

Example

```sql
SELECT * FROM STUDENTS
WHERE NAME LIKE "_O%";
```

---

# BETWEEN

**Description:** Selects values within a range.

```sql
SELECT * FROM [TABLENAME]
WHERE [COLNAME] BETWEEN VALUE1 AND VALUE2;
```

Example

```sql
SELECT * FROM STUDENTS
WHERE FEES BETWEEN 3000 AND 7000;
```

---

# IN

**Description:** Matches any value in the list.

```sql
SELECT * FROM [TABLENAME]
WHERE [COLNAME] IN (VALUE1,VALUE2,VALUE3);
```

Example

```sql
SELECT * FROM STUDENTS
WHERE CITY IN("Delhi","Mumbai");
```

---

# NULL

## IS NULL
**Description:** Finds NULL values.

```sql
SELECT * FROM [TABLENAME]
WHERE [COLNAME] IS NULL;
```

---

## IS NOT NULL
**Description:** Finds non-NULL values.

```sql
SELECT * FROM [TABLENAME]
WHERE [COLNAME] IS NOT NULL;
```

---

# ORDER BY

## ASC
**Description:** Sorts in ascending order.

```sql
SELECT * FROM [TABLENAME]
ORDER BY [COLNAME] ASC;
```

---

## DESC
**Description:** Sorts in descending order.

```sql
SELECT * FROM [TABLENAME]
ORDER BY [COLNAME] DESC;
```

---

# LIMIT

**Description:** Returns a limited number of rows.

```sql
SELECT * FROM [TABLENAME]
LIMIT N;
```

Example

```sql
SELECT * FROM STUDENTS LIMIT 5;
```

---

# OFFSET

**Description:** Skips rows before returning data.

```sql
SELECT * FROM [TABLENAME]
LIMIT N OFFSET M;
```

Example

```sql
SELECT * FROM STUDENTS LIMIT 5 OFFSET 2;
```

---

# ALIAS

**Description:** Gives a temporary name.

```sql
SELECT COL1 AS ALIAS_NAME FROM [TABLENAME];
```

Example

```sql
SELECT NAME AS Student_Name FROM STUDENTS;
```

---

# GROUP BY

**Description:** Groups rows having the same values.

```sql
SELECT [COLNAME],COUNT(*)
FROM [TABLENAME]
GROUP BY [COLNAME];
```

---

# HAVING

**Description:** Filters grouped records.

```sql
SELECT [COLNAME],COUNT(*)
FROM [TABLENAME]
GROUP BY [COLNAME]
HAVING COUNT(*)>N;
```

---

# Aggregate Functions

## AVG
**Description:** Returns average value.

```sql
SELECT AVG([COLNAME]) FROM [TABLENAME];
```

---

## SUM
**Description:** Returns total sum.

```sql
SELECT SUM([COLNAME]) FROM [TABLENAME];
```

---

## COUNT
**Description:** Counts rows.

```sql
SELECT COUNT(*) FROM [TABLENAME];
```

---

## MIN
**Description:** Returns smallest value.

```sql
SELECT MIN([COLNAME]) FROM [TABLENAME];
```

---

## MAX
**Description:** Returns largest value.

```sql
SELECT MAX([COLNAME]) FROM [TABLENAME];
```

---

# String Functions

## LENGTH
**Description:** Returns string length.

```sql
SELECT LENGTH("CODE WITH SAYANJIT");
```

---

## CONCAT
**Description:** Joins multiple strings.

```sql
SELECT CONCAT("CODE WITH","SAYANJIT") "CONCATINATION";
```

---

## LCASE
**Description:** Converts to lowercase.

```sql
SELECT LCASE("CODE WITH SAYANJIT");
```

---

## UCASE
**Description:** Converts to uppercase.

```sql
SELECT UCASE("code with sayanjit");
```

---

## SUBSTRING
**Description:** Extracts part of a string.

```sql
SELECT SUBSTRING("CODE WITH SAYANJIT",1,6);
```

---

## TRIM
**Description:** Removes leading and trailing spaces.

```sql
SELECT TRIM("      CODE WITH SAYANJIT      ");
```

---

## REVERSE
**Description:** Reverses a string.

```sql
SELECT REVERSE("SAYANJIT");
```

---

## STRCMP
**Description:** Compares two strings.

```sql
SELECT STRCMP('APPLE','BANANA');
```

Returns

- 0 = Equal
- 1 = First string is greater
- -1 = First string is smaller

---

# Date & Time

## CURDATE

**Description:** Returns current date.

```sql
SELECT CURDATE();
```

---

## CURTIME

**Description:** Returns current time.

```sql
SELECT CURTIME();
```

---

## NOW

**Description:** Returns current date and time.

```sql
SELECT NOW();
```

---

# Conditional Functions

## IF

**Description:** Returns value based on condition.

```sql
SELECT IF(4<5,"YES","NO");
```

---

## IFNULL

**Description:** Replaces NULL with another value.

```sql
SELECT IFNULL(NULL,"SAYANJIT");
```

---

# Foreign Key

## Create During Table Creation

**Description:** Creates a foreign key while creating the table.

```sql
CREATE TABLE [LAPTOPS](LID INT(5),MODEL VARCHAR(500) NOT NULL,PRICE INT(5),SID INT(5),FOREIGN KEY(SID) REFERENCES [MAIN_STUDENTS] ([MAIN_TABLE_PRIMARY_KEY_ID]));
```

---

## Add Foreign Key Later

```sql
ALTER TABLE [TABLENAME]
ADD FOREIGN KEY (THIS_COL_NAME)
REFERENCES [PARENT_TABLE_NAME](PARENT_PRIMARY_KEY_COL);
```

---

## Add Foreign Key Using Constraint

```sql
ALTER TABLE [TABLENAME]
ADD CONSTRAINT [CONSTRAINT_NAME]
ADD FOREIGN KEY (THIS_COL_NAME)
REFERENCES [PARENT_TABLE_NAME](PARENT_PRIMARY_KEY_COL);
```

---

## Drop Foreign Key

```sql
ALTER TABLE [TABLENAME]
DROP FOREIGN KEY [CONSTRAINT NAME];
```

---

# JOINS

## Simple Join

**Description:** Joins two tables using WHERE.

```sql
SELECT students.NAME,students.CITY,laptops.MODEL,laptops.PRICE
FROM students,laptops
WHERE STUDENTS.ID=LAPTOPS.SID;
```

---

## Simple Join Using Alias

```sql
SELECT s.NAME,s.CITY,l.MODEL,l.PRICE
FROM students s,laptops l
WHERE s.ID=l.SID;
```

---

## INNER JOIN

**Description:** Returns matching records from both tables.

```sql
SELECT s.NAME,s.CITY,l.MODEL,l.PRICE
FROM students s
INNER JOIN laptops l
ON s.ID=l.SID;
```

---

## LEFT JOIN

**Description:** Returns all rows from the left table.

```sql
SELECT *
FROM TABLE1
LEFT JOIN TABLE2
ON TABLE1.COL=TABLE2.COL;
```

---

## RIGHT JOIN

**Description:** Returns all rows from the right table.

```sql
SELECT *
FROM TABLE1
RIGHT JOIN TABLE2
ON TABLE1.COL=TABLE2.COL;
```

---

## FULL OUTER JOIN

**Description:** Combines LEFT JOIN and RIGHT JOIN using UNION.

```sql
SELECT *
FROM TABLE1
LEFT JOIN TABLE2
ON TABLE1.COL=TABLE2.COL

UNION

SELECT *
FROM TABLE1
RIGHT JOIN TABLE2
ON TABLE1.COL=TABLE2.COL;
```

---

# VIEW

## CREATE VIEW

**Description:** Creates a virtual table.

```sql
CREATE VIEW [VIEWNAME] AS SELECT * FROM [TABLENAME];
```

---

## DROP VIEW

```sql
DROP VIEW [VIEWNAME];
```

---

# INDEX

## CREATE INDEX

**Description:** Improves query performance.

```sql
CREATE INDEX [INDEXNAME]
ON [TABLENAME]([COLNAME]);
```

---

## DROP INDEX

```sql
DROP INDEX [INDEXNAME] ON [TABLENAME];
```

---

# TABLE OPERATIONS

## TRUNCATE TABLE

**Description:** Removes all rows.

```sql
TRUNCATE TABLE [TABLENAME];
```

---

## DROP TABLE

**Description:** Deletes the table permanently.

```sql
DROP TABLE [TABLENAME];
```

---

## RENAME TABLE

**Description:** Renames a table.

```sql
RENAME TABLE [OLDTABLENAME] TO [NEWTABLENAME];
```

---

# System Information

## DATABASE

**Description:** Shows current database.

```sql
SELECT DATABASE();
```

---

## VERSION

**Description:** Shows MySQL version.

```sql
SELECT VERSION();
```

---

## USER

**Description:** Shows current logged-in user.

```sql
SELECT USER();
```

---

# THREE TABLE JOIN

**Description:** Joins three related tables together.

```sql
SELECT S.NAME,S.CITY,S.FEES,L.LID,L.MODEL,L.PRICE,Q.QID,Q.PASS_YEAR,Q.NAME,Q.ABOUT
FROM STUDENTS S
INNER JOIN LAPTOPS L ON S.ID=L.SID
INNER JOIN QUALIFICATIONS Q ON S.ID=Q.SID;
```

**Output Example**

| Student | City | Laptop | Qualification |
|---------|------|---------|---------------|
| Sayanjit Jana | Kolkata | DELL 45416 | B TECH CSE |
| Dipayan Pradhan | Kolkata | DELL 45415 | B TECH EE |
| Rohit Bera | Delhi | HP 45416 | B TECH |
| Virat Kohli | London | HP VICTUS | B TECH CSE AI ML |
| Rohit Sharma | Mumbai | HP OMEN | B TECH ECE |

---

# Author

**Code With Sayanjit**

A quick MySQL reference for beginners covering database operations, table management, CRUD operations, functions, joins, foreign keys, views, indexes, and utility commands.