# MySQL Triggers

## 📌 What is a Trigger?

A **Trigger** is a special type of stored program in MySQL that is **automatically executed (fired)** when a specific event occurs on a table.

Triggers help automate database tasks such as:
- Automatically updating values
- Maintaining data consistency
- Auditing changes
- Calculating values
- Synchronizing related tables

---

# Trigger Syntax

```sql
DELIMITER //

CREATE TRIGGER [TRIGGERNAME]
[BEFORE | AFTER] [INSERT | UPDATE | DELETE]
ON [TABLE]
FOR EACH ROW
BEGIN
    -- Trigger Body
END //

DELIMITER ;
```

---

# Trigger Types

MySQL supports six types of triggers.

| Timing | Event | Description |
|---------|-------|-------------|
| BEFORE INSERT | INSERT | Executes before inserting a row |
| AFTER INSERT | INSERT | Executes after inserting a row |
| BEFORE UPDATE | UPDATE | Executes before updating a row |
| AFTER UPDATE | UPDATE | Executes after updating a row |
| BEFORE DELETE | DELETE | Executes before deleting a row |
| AFTER DELETE | DELETE | Executes after deleting a row |

---

# Keywords Used

### NEW

`NEW` refers to the new row being inserted or updated.

Example:

```sql
NEW.USER_ID
NEW.TOTAL_SALARY
```

Used in:
- INSERT Trigger
- UPDATE Trigger

---

### OLD

`OLD` refers to the existing row before deletion or update.

Example:

```sql
OLD.USER_ID
```

Used in:
- DELETE Trigger
- UPDATE Trigger

---

# Example 1 : BEFORE INSERT Trigger

Automatically calculates the total salary before inserting a new employee.

```sql
DELIMITER //

CREATE TRIGGER BEFORE_INSERT_USER
BEFORE INSERT
ON USERS FOR EACH ROW
BEGIN
    SET NEW.TOTAL_SALARY = NEW.PER_HOUR_SALARY * NEW.WORKING_HOUR;
END //

DELIMITER ;
```

### Purpose

Automatically calculates:

```
TOTAL_SALARY =
PER_HOUR_SALARY × WORKING_HOUR
```

before the record is inserted.

---

# Example 2 : BEFORE UPDATE Trigger

Automatically recalculates total salary whenever salary or working hours are updated.

```sql
DELIMITER //

CREATE TRIGGER BEFORE_UPDATE_USER
BEFORE UPDATE
ON USERS
FOR EACH ROW
BEGIN
    SET NEW.TOTAL_SALARY = NEW.PER_HOUR_SALARY * NEW.WORKING_HOUR;
END //

DELIMITER ;
```

### Update Example

```sql
UPDATE USERS
SET WORKING_HOUR = 15,
PER_HOUR_SALARY = 5000
WHERE USER_ID = 1003;
```

### Purpose

Whenever employee information changes, the trigger automatically updates:

```
TOTAL_SALARY
```

---

# Example 3 : Account Opening Trigger

Create a new table.

```sql
CREATE TABLE ACCOUNTS(
    ACCOUNT_NO INT PRIMARY KEY,
    USER_ID INT,
    BALANCE INT DEFAULT 0
);
```

Add a new column in USERS table.

```sql
ALTER TABLE USERS
ADD COLUMN ACC_COUNT INT NOT NULL;
```

Create Trigger

```sql
DELIMITER //

CREATE TRIGGER BEFORE_OPEN_ACCOUNT
BEFORE INSERT
ON ACCOUNTS
FOR EACH ROW
BEGIN
    UPDATE USERS
    SET ACC_COUNT = ACC_COUNT + 1
    WHERE USER_ID = NEW.USER_ID;
END//

DELIMITER ;
```

Insert Data

```sql
INSERT INTO ACCOUNTS
(ACCOUNT_NO, USER_ID, BALANCE)
VALUES
(2002,1001,5725);
```

### Purpose

Whenever a new account is opened:

- One account is added.
- The user's `ACC_COUNT` increases by **1** automatically.

---

# Example 4 : Account Closing Trigger

```sql
DELIMITER //

CREATE TRIGGER BEFORE_CLOSE_ACCOUNT
BEFORE DELETE
ON ACCOUNTS
FOR EACH ROW
BEGIN
    UPDATE USERS
    SET ACC_COUNT = ACC_COUNT - 1
    WHERE USER_ID = OLD.USER_ID;
END//

DELIMITER ;
```

### Purpose

Whenever an account is deleted:

- One account is closed.
- The user's `ACC_COUNT` decreases by **1** automatically.

---

# Advantages of Triggers

- Automatically executes SQL statements.
- Reduces manual work.
- Maintains data consistency.
- Enforces business rules.
- Prevents calculation mistakes.
- Keeps related tables synchronized.
- Improves database automation.

---

# Summary

This project demonstrates how MySQL Triggers automate database operations.

Included triggers:

- BEFORE INSERT Trigger
- BEFORE UPDATE Trigger
- BEFORE INSERT (Account Opening) Trigger
- BEFORE DELETE (Account Closing) Trigger

The triggers automatically:

- Calculate employee total salary.
- Update salary after modifications.
- Increase account count when a new account is created.
- Decrease account count when an account is deleted.

These examples show how triggers can simplify database management by executing SQL logic automatically whenever INSERT, UPDATE, or DELETE operations occur.