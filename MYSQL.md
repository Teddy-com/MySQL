# MySQL Cheat Sheet

A quick reference guide for MySQL commands and operations.

---

## 🔹 Connecting to MySQL
```bash
mysql -u username -p
```
- `-u` → username
- `-p` → prompt for password

Exit MySQL:
```sql
exit;
```

---

## 🔹 Database Operations
Create a database:
```sql
CREATE DATABASE dbname;
```

List databases:
```sql
SHOW DATABASES;
```

Select a database:
```sql
USE dbname;
```

Delete a database:
```sql
DROP DATABASE dbname;
```

---

## 🔹 Table Operations
Create a table:
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Show tables:
```sql
SHOW TABLES;
```

Show table structure:
```sql
DESCRIBE users;
```

Delete a table:
```sql
DROP TABLE users;
```

---

## 🔹 CRUD Operations
Insert data:
```sql
INSERT INTO users (name, email) VALUES ("John Doe", "john@example.com");
```

Read data:
```sql
SELECT * FROM users;
SELECT name, email FROM users WHERE id = 1;
```

Update data:
```sql
UPDATE users SET email = "new@example.com" WHERE id = 1;
```

Delete data:
```sql
DELETE FROM users WHERE id = 1;
```

---

## 🔹 Filtering & Sorting
```sql
SELECT * FROM users WHERE name = "John";
SELECT * FROM users WHERE id > 5 ORDER BY name ASC;
SELECT * FROM users LIMIT 10 OFFSET 20;
```

Operators:
- `=`, `!=`, `<`, `>`, `<=`, `>=`
- `AND`, `OR`, `NOT`
- `LIKE`, `IN`, `BETWEEN`

---

## 🔹 Joins
Inner Join:
```sql
SELECT users.name, orders.amount
FROM users
INNER JOIN orders ON users.id = orders.user_id;
```

Left Join:
```sql
SELECT users.name, orders.amount
FROM users
LEFT JOIN orders ON users.id = orders.user_id;
```

---

## 🔹 Indexes & Keys
Create index:
```sql
CREATE INDEX idx_name ON users(name);
```

Drop index:
```sql
DROP INDEX idx_name ON users;
```

---

## 🔹 Users & Privileges
Create user:
```sql
CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';
```

Grant privileges:
```sql
GRANT ALL PRIVILEGES ON dbname.* TO 'newuser'@'localhost';
FLUSH PRIVILEGES;
```

Show users:
```sql
SELECT user, host FROM mysql.user;
```

Drop user:
```sql
DROP USER 'newuser'@'localhost';
```

---

## 🔹 Backup & Restore
Backup:
```bash
mysqldump -u username -p dbname > backup.sql
```

Restore:
```bash
mysql -u username -p dbname < backup.sql
```

---

## 🔹 Useful Info
Show current database:
```sql
SELECT DATABASE();
```

Show current user:
```sql
SELECT USER();
```

Server status:
```sql
STATUS;
```

---

## 📌 Notes
- SQL statements end with `;`
- MySQL is case-insensitive for commands, but **database/table/column names may be case-sensitive** depending on the OS.

---
✅ This cheat sheet covers the most common MySQL commands for everyday use.
