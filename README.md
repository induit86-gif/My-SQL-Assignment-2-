# My-SQL-Assignment-2-# MySQL Assignment 2 – Querying Data | Employee Database

## 📌 Project Overview

This project is part of **Module 3 – MySQL** in my Data Analytics learning journey.

In this assignment, I worked with an Employee Database created in the previous assignment to perform data querying, filtering, sorting, aggregation, and analysis using MySQL.

The main objective of this project is to retrieve meaningful information from employee records, analyze salary distribution, understand department-wise and location-wise employee details, and apply SQL joins and window functions to solve real-world business questions.

## 🎯 Project Objectives

- Retrieve unique salary values using `DISTINCT`.
- Apply column aliases using `AS`.
- Filter employee records using `WHERE` and comparison operators.
- Handle missing values using `NULL` conditions and `UPDATE`.
- Sort employee records using `ORDER BY`.
- Retrieve limited records using `LIMIT`.
- Perform calculations using aggregate functions.
- Group and filter data using `GROUP BY` and `HAVING`.
- Combine related tables using different types of SQL joins.
- Apply window functions for ranking and running total calculations.

## 🗂️ Database Description

**Database Name:** Employee

The project contains three tables:

### 1. Departments

| Column Name | Description |
|---|---|
| department_id | Primary Key |
| department_name | Name of the department |

### 2. Location

| Column Name | Description |
|---|---|
| location_id | Primary Key |
| location_name | Name of the location |

### 3. Employees

| Column Name | Description |
|---|---|
| employee_id | Primary Key |
| employee_name | Name of the employee |
| gender | Gender of the employee |
| age | Age of the employee |
| hire_date | Employee joining date |
| designation | Job designation |
| salary | Employee salary |
| department_id | Foreign Key |
| location_id | Foreign Key |

## 🛠️ SQL Concepts & Techniques Used

### 1. Clauses and Operators

- `DISTINCT` – Retrieve unique salary values.
- `AS` – Rename columns using aliases.
- `WHERE` – Filter employees based on salary and hire date.
- `IS NULL` – Identify missing designations.
- `UPDATE` – Replace missing designation values with Data Scientist.
- `ORDER BY` – Sort employees by department ID and salary.
- `LIMIT` – Retrieve the first five employees hired in 2018.

### 2. Aggregate Functions

- `SUM()` – Calculate total salary.
- `MIN()` – Find the minimum employee age.
- `AVG()` – Calculate average salary.

### 3. Grouping and Filtering

- `GROUP BY` – Calculate maximum salary for each location.
- `GROUP BY` – Calculate average salary for each Analyst designation.
- `HAVING` – Identify departments with fewer than three employees.
- `HAVING` – Identify locations where female employees have an average age below 30.

### 4. SQL Joins

| Join Type | Purpose |
|---|---|
| INNER JOIN | Retrieve employees with their department names. |
| LEFT JOIN | Display all departments, including those without employees. |
| RIGHT JOIN | Display all locations and their assigned employees. |
| CROSS JOIN | Generate all possible department and location combinations. |
| SELF JOIN | Identify pairs of employees working in the same department. |

### 5. Window Functions

- `RANK()` – Rank employees based on salary.
- `DENSE_RANK()` – Rank employees by salary within each department.
- `PARTITION BY` – Divide employee records into department-wise groups.
- `ORDER BY` – Define the ranking and calculation sequence.
- `SUM() OVER()` – Calculate running total salary by department.

## 📊 Business Questions Addressed

This project uses SQL queries to answer the following business questions:

1. What are the distinct salary values in the company?
2. Which employees earn more than ₹50,000 and joined before January 2016?
3. What is the total salary expenditure in the Finance department?
4. Which location has the highest-paid employee?
5. What is the average salary for different Analyst designations?
6. Which departments have fewer than three employees?
7. Which locations have female employees with an average age below 30?
8. How many employees are working in each department?
9. How are employees ranked based on their salaries?
10. What is the department-wise running total of employee salaries?

## 📁 Project Structure

```text
MySQL-Assignment-2-Querying-Data/
│
├── Employee_Querying.sql
│
├── Screenshots/
│   ├── Distinct_and_Alias.png
│   ├── Where_and_OrderBy.png
│   ├── Aggregate_and_GroupBy.png
│   ├── Having_Queries.png
│   ├── Join_Queries.png
│   └── Window_Functions.png
│
├── Query_Execution_Results.pdf
│
└── README.md
```

## 💻 Tools & Technologies

- **Database:** MySQL
- **Language:** SQL
- **Concepts:** Data Retrieval, Data Filtering, Aggregation, Grouping, Joins and Window Functions
- **Version Control:** Git and GitHub

## 📈 Key Learning Outcomes

Through this assignment, I gained practical experience in:

- Writing structured SQL queries to retrieve and analyze employee data.
- Applying filtering and sorting techniques to extract relevant records.
- Performing salary and employee-related calculations using aggregate functions.
- Understanding relationships between multiple database tables.
- Using different SQL joins to combine relational data.
- Applying window functions for employee ranking and running total analysis.
- Translating business requirements into meaningful SQL queries.

## 🚀 Conclusion

This assignment helped me strengthen my MySQL querying and data analysis skills through practical business scenarios.

By working with employee, department, and location data, I learned how to retrieve, filter, group, and analyze relational database information using SQL.

This project is one of the practical assignments included in my journey toward becoming a **Data Analyst**.

---

**Author:** Aspiring Data Analyst  
**Learning Path:** Data Analytics – Module 3 (MySQL)  
**Project:** Assignment 2 – Querying Data
