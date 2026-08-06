# LCA-PHP-MySQL-Integration# AfriStaff PHP MySQL Integration

## Requirements

- XAMPP
- PHP
- MySQL running on port 3307

## Setup

1. Copy the project folder into:

```
htdocs/week4_ex01_php_mysql_integration
```

2. Start Apache and MySQL.

3. Open phpMyAdmin.

4. Run the SQL below:

```sql
CREATE DATABASE afristaff_db;

USE afristaff_db;

CREATE TABLE staff (
    id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    department VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO staff(first_name,last_name,department,email)
VALUES
('John','Smith','IT','john.smith@email.com'),
('Sarah','Jones','Finance','sarah.jones@email.com'),
('Michael','Brown','HR','michael.brown@email.com'),
('Linda','White','Marketing','linda.white@email.com');
```

5. Open:

```
http://localhost/week4_ex01_php_mysql_integration/index.php
```

## Features

- View all staff
- Add new staff
- Edit staff
- Delete staff
- Prepared statements used throughout
- MySQL connection on port 3307
