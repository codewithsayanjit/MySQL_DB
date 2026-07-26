# MySQL Stored Procedures - Notes

## 1. What is a MySQL Stored Procedure?

A **Stored Procedure** is a collection of SQL statements stored inside the database that can be executed whenever needed by using the `CALL` statement.

---

# 2. Advantages of Stored Procedures

- Reduces Network Traffic
- Database Business Logic in the Database
- Database Become More Secure

---

# 3. Change Delimiter

```sql
DELIMITER //
```

---

# 4. Creating Stored Procedure

```sql
CREATE PROCEDURE CreateUserTable()
    begin
    create table if not exists users(
    user_id int auto_increment primary key,
    first_name varchar(255),
    last_name varchar(255),
    city varchar(255)
    );
    insert into users(first_name,last_name,city) values('Sayanjit','Jana','Nandakumar');
    insert into users(first_name,last_name,city) values('Dipayan','Pradhan','Contai');
    select * from users;
    end //
```

---

# 5. Call Stored Procedure

```sql
call CreateUserTable()//
```

---

# 6. Variables

```sql
create procedure CountItems()
    begin
    declare count int default 0;
    select count(*) into count_no from users;
    select count;
    end //
```

---

# 7. Parameters (IN, OUT, INOUT)

## Example using IN Parameter

```sql
create procedure SelectByLast(IN l_name varchar(255))
    begin
    select * from users where last_name=l_name;
    end//
```

### Call Procedure

```sql
call SelectByLast('Jana')//
```

---

# 8. Example Using IN and OUT Parameters

```sql
create procedure CountByLast(IN l_name varchar(255),OUT count_l int )
    begin
    select count(*) into count_l from users where last_name=l_name;
    end//
```

### Call Procedure

```sql
call CountByLast('Jana',@CountLast)//
```

### Display Output

```sql
select @CountLast//
```

---

# 9. Show Stored Procedures

```sql
show procedure status where db='learn';
```