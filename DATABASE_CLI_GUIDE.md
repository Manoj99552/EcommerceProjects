# 🗄️ MySQL Database CLI Commands — PowerShell Guide

A quick reference for checking and managing your `ecomdb` database directly from PowerShell using the MySQL CLI.

---

## 📋 Table of Contents

1. [Connecting to MySQL](#-connecting-to-mysql)
2. [Working with Databases](#-working-with-databases)
3. [Working with Tables](#-working-with-tables)
4. [Querying Data (SELECT)](#-querying-data-select)
5. [Inserting Data (INSERT)](#-inserting-data-insert)
6. [Updating Data (UPDATE)](#-updating-data-update)
7. [Deleting Data (DELETE)](#-deleting-data-delete)
8. [Useful Admin Commands](#-useful-admin-commands)
9. [One-Liner Commands (Without Entering MySQL Shell)](#-one-liner-commands-without-entering-mysql-shell)
10. [Application-Specific Queries](#-application-specific-queries)

---

## 🔌 Connecting to MySQL

### With password

```powershell
mysql -u root -p
```

You'll be prompted to enter your password. Type it and press Enter (the password won't be visible as you type).

### Without password (if no password is set)

```powershell
mysql -u root
```

### With password inline (not recommended for security)

```powershell
mysql -u root -pYourPassword
```

> ⚠️ **Note:** There is NO space between `-p` and the password.

### Connect directly to the ecomdb database

```powershell
mysql -u root -p ecomdb
```

### Verify connection is successful

Once connected, you'll see:

```
Welcome to the MySQL monitor.  Commands end with ; or \g.
mysql>
```

You're now inside the **MySQL shell**. All SQL commands below are typed here.

---

## 🏗️ Working with Databases

### Show all databases

```sql
SHOW DATABASES;
```

**Expected output:**

```
+--------------------+
| Database           |
+--------------------+
| ecomdb             |
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
```

### Select the ecomdb database

```sql
USE ecomdb;
```

**Output:** `Database changed`

### Check which database is currently selected

```sql
SELECT DATABASE();
```

### Create the database (if it doesn't exist)

```sql
CREATE DATABASE IF NOT EXISTS ecomdb;
```

### Drop the database (⚠️ DELETES EVERYTHING — use with caution)

```sql
DROP DATABASE ecomdb;
```

---

## 📊 Working with Tables

### Show all tables in the database

```sql
USE ecomdb;
SHOW TABLES;
```

**Expected output (after the app has started at least once):**

```
+------------------+
| Tables_in_ecomdb |
+------------------+
| address          |
| cart             |
| cart_products    |
| categories       |
| orders           |
| order_products   |
| products         |
| reviews          |
| shipper          |
| shipping         |
| users            |
+------------------+
```

### Describe a table's structure (columns, types, keys)

```sql
DESCRIBE users;
```

**Example output:**

```
+---------------------+--------------+------+-----+---------+----------------+
| Field               | Type         | Null | Key | Default | Extra          |
+---------------------+--------------+------+-----+---------+----------------+
| user_id             | bigint       | NO   | PRI | NULL    | auto_increment |
| email               | varchar(255) | YES  |     | NULL    |                |
| password            | varchar(255) | YES  |     | NULL    |                |
| first_name          | varchar(255) | YES  |     | NULL    |                |
| last_name           | varchar(255) | YES  |     | NULL    |                |
| phone_number        | varchar(255) | YES  |     | NULL    |                |
| user_role           | varchar(255) | YES  |     | NULL    |                |
| user_account_status | varchar(255) | YES  |     | NULL    |                |
+---------------------+--------------+------+-----+---------+----------------+
```

### Describe other important tables

```sql
DESCRIBE products;
DESCRIBE orders;
DESCRIBE cart;
DESCRIBE categories;
DESCRIBE reviews;
```

### Show the CREATE statement for a table

```sql
SHOW CREATE TABLE users;
```

This shows the exact SQL used to create the table, including constraints and indexes.

---

## 🔍 Querying Data (SELECT)

### View all users

```sql
SELECT * FROM users;
```

### View specific columns only

```sql
SELECT user_id, email, first_name, last_name, user_role FROM users;
```

### View all products

```sql
SELECT * FROM products;
```

### View products with their category

```sql
SELECT p.product_id, p.product_name, p.price, c.category_name
FROM products p
JOIN categories c ON p.category_id = c.category_id;
```

### View all orders

```sql
SELECT * FROM orders;
```

### View all categories

```sql
SELECT * FROM categories;
```

### View all reviews

```sql
SELECT * FROM reviews;
```

### View cart items for a specific user

```sql
SELECT c.cart_id, p.product_name, p.price
FROM cart c
JOIN cart_products cp ON c.cart_id = cp.cart_id
JOIN products p ON cp.product_id = p.product_id
WHERE c.user_id = 1;
```

> Replace `1` with the actual `user_id`.

### Count total records in a table

```sql
SELECT COUNT(*) FROM users;
SELECT COUNT(*) FROM products;
SELECT COUNT(*) FROM orders;
```

### Search with conditions (WHERE)

```sql
-- Find a user by email
SELECT * FROM users WHERE email = 'admin@gmail.com';

-- Find products under a price
SELECT * FROM products WHERE price < 500;

-- Find products by name (partial match)
SELECT * FROM products WHERE product_name LIKE '%phone%';
```

### Sort results

```sql
-- Products sorted by price (cheapest first)
SELECT * FROM products ORDER BY price ASC;

-- Products sorted by price (most expensive first)
SELECT * FROM products ORDER BY price DESC;
```

### Limit results

```sql
-- Get only the first 5 products
SELECT * FROM products LIMIT 5;
```

---

## ➕ Inserting Data (INSERT)

### Insert a new user

```sql
INSERT INTO users (email, password, first_name, last_name, phone_number, user_role, user_account_status)
VALUES ('john@gmail.com', 'password123', 'John', 'Doe', '9876543210', 'ROLE_USER', 'ACTIVE');
```

### Insert an admin user

```sql
INSERT INTO users (email, password, first_name, last_name, phone_number, user_role, user_account_status)
VALUES ('admin@gmail.com', 'admin@1234', 'Admin', 'Admin', '9999999999', 'ROLE_ADMIN', 'ACTIVE');
```

### Insert a new category

```sql
INSERT INTO categories (category_name) VALUES ('Electronics');
INSERT INTO categories (category_name) VALUES ('Clothing');
INSERT INTO categories (category_name) VALUES ('Books');
```

---

## ✏️ Updating Data (UPDATE)

### Update a user's role to Admin

```sql
UPDATE users SET user_role = 'ROLE_ADMIN' WHERE email = 'john@gmail.com';
```

### Update a user's password

```sql
UPDATE users SET password = 'newpassword' WHERE email = 'john@gmail.com';
```

### Update a product's price

```sql
UPDATE products SET price = 999.99 WHERE product_id = 1;
```

### Deactivate a user account

```sql
UPDATE users SET user_account_status = 'INACTIVE' WHERE user_id = 5;
```

> ⚠️ **Always use a WHERE clause** with UPDATE to avoid modifying all rows!

---

## ❌ Deleting Data (DELETE)

### Delete a specific user

```sql
DELETE FROM users WHERE email = 'john@gmail.com';
```

### Delete all reviews for a product

```sql
DELETE FROM reviews WHERE product_id = 3;
```

### Delete all data from a table (keeps table structure)

```sql
TRUNCATE TABLE reviews;
```

> ⚠️ **Always use a WHERE clause** with DELETE to avoid removing all rows!

---

## 🔧 Useful Admin Commands

### Check MySQL version

```sql
SELECT VERSION();
```

### Check current user

```sql
SELECT USER();
```

### Check database size

```sql
SELECT
    table_schema AS 'Database',
    ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS 'Size (MB)'
FROM information_schema.tables
WHERE table_schema = 'ecomdb'
GROUP BY table_schema;
```

### Check each table's row count and size

```sql
SELECT
    table_name AS 'Table',
    table_rows AS 'Rows',
    ROUND(data_length / 1024, 2) AS 'Data (KB)',
    ROUND(index_length / 1024, 2) AS 'Index (KB)'
FROM information_schema.tables
WHERE table_schema = 'ecomdb'
ORDER BY table_rows DESC;
```

### Show all MySQL users

```sql
SELECT user, host FROM mysql.user;
```

### Check if MySQL is running (from PowerShell, outside MySQL shell)

```powershell
Get-Service -Name 'MySQL*'
```

### Start MySQL service (if stopped)

```powershell
# Run PowerShell as Administrator
Start-Service -Name 'MySQL80'
```

### Stop MySQL service

```powershell
# Run PowerShell as Administrator
Stop-Service -Name 'MySQL80'
```

### Restart MySQL service

```powershell
# Run PowerShell as Administrator
Restart-Service -Name 'MySQL80'
```

---

## ⚡ One-Liner Commands (Without Entering MySQL Shell)

These commands let you run queries directly from PowerShell **without** opening the MySQL interactive shell. Great for quick checks!

### Check if the database exists

```powershell
mysql -u root -e "SHOW DATABASES;"
```

### List all tables in ecomdb

```powershell
mysql -u root -e "USE ecomdb; SHOW TABLES;"
```

### Count all users

```powershell
mysql -u root -e "SELECT COUNT(*) AS total_users FROM ecomdb.users;"
```

### View all users

```powershell
mysql -u root -e "SELECT * FROM ecomdb.users;"
```

### View all products

```powershell
mysql -u root -e "SELECT * FROM ecomdb.products;"
```

### View all orders

```powershell
mysql -u root -e "SELECT * FROM ecomdb.orders;"
```

### Check table structure

```powershell
mysql -u root -e "DESCRIBE ecomdb.users;"
```

### Create the database (if needed)

```powershell
mysql -u root -e "CREATE DATABASE IF NOT EXISTS ecomdb;"
```

### Insert admin user

```powershell
mysql -u root -e "INSERT INTO ecomdb.users (email, password, first_name, last_name, phone_number, user_role, user_account_status) VALUES ('admin@gmail.com', 'admin@1234', 'Admin', 'Admin', '9999999999', 'ROLE_ADMIN', 'ACTIVE');"
```

> **💡 Tip:** If your MySQL root has a password, add `-p` flag and you'll be prompted:
> ```powershell
> mysql -u root -p -e "SHOW DATABASES;"
> ```

---

## 🛒 Application-Specific Queries

### View all registered users with their roles

```sql
SELECT user_id, email, first_name, last_name, user_role, user_account_status
FROM users
ORDER BY user_id;
```

### View all products with prices

```sql
SELECT product_id, product_name, price, quantity
FROM products
ORDER BY price DESC;
```

### View order history for a specific user

```sql
SELECT o.order_id, o.order_date, o.total_amount, o.order_status
FROM orders o
WHERE o.user_id = 1
ORDER BY o.order_date DESC;
```

### View products in a specific order

```sql
SELECT p.product_name, p.price, op.quantity
FROM order_products op
JOIN products p ON op.product_id = p.product_id
WHERE op.order_id = 1;
```

### View most reviewed products

```sql
SELECT p.product_name, COUNT(r.review_id) AS review_count, AVG(r.rating) AS avg_rating
FROM products p
LEFT JOIN reviews r ON p.product_id = r.product_id
GROUP BY p.product_id
ORDER BY review_count DESC;
```

### View active vs inactive users

```sql
SELECT user_account_status, COUNT(*) AS count
FROM users
GROUP BY user_account_status;
```

### Check shipping status for orders

```sql
SELECT o.order_id, s.shipping_date, s.delivery_date, sh.shipper_name
FROM shipping s
JOIN orders o ON s.order_id = o.order_id
JOIN shipper sh ON s.shipper_id = sh.shipper_id;
```

---

## 🚪 Exiting MySQL Shell

```sql
exit
```

or

```sql
quit
```

or press `Ctrl + D`.

---

**Happy Querying! 🎉**
