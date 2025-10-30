# Java-Internship-Task7
# Java JDBC – Employee Database App

## 🎯 Objective
Connect Java to MySQL/PostgreSQL database using JDBC and perform CRUD (Create, Read, Update, Delete) operations.

---

## 🧰 Tools Used
- Java
- MySQL / PostgreSQL
- JDBC Driver
- VS Code or IntelliJ

---

## ⚙️ Setup Instructions

### 1️⃣ Database Setup
Run these SQL commands in MySQL:

```sql
CREATE DATABASE employeedb;

USE employeedb;

CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50),
    department VARCHAR(50),
    salary DOUBLE
);
