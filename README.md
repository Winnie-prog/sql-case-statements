# SQL Learning Project

##  CASE Statements

This  demonstrates how to use **CASE statements** in SQL to add logic to queries, similar to `IF-ELSE` conditions in programming.

---

## 🔍 Key Concepts

### What is a CASE Statement?

* Adds conditional logic inside a query
* Evaluates conditions and returns values
* Works like:

  * IF
  * ELSE IF
  * ELSE

---

## 🧠 Basic Syntax

```sql
CASE
  WHEN condition THEN result
  WHEN condition THEN result
  ELSE result
END
```

---

## 📊 Examples Included

### 1. Categorizing Data (Age Brackets)

```sql
SELECT first_name,
       last_name,
       age,
       CASE
         WHEN age <= 30 THEN 'young'
         WHEN age BETWEEN 31 AND 50 THEN 'old'
         WHEN age >= 50 THEN 'on death''s door'
       END AS Age_Bracket
FROM employee_demographics;
```
<img width="1708" height="862" alt="image" src="https://github.com/user-attachments/assets/bfe48e9d-cf3c-4bc2-9dc6-4b43d8f63cea" />

---

### 2. Salary Increase Calculation

```sql
SELECT first_name, 
       last_name,
       CASE
         WHEN salary < 50000 THEN salary * 1.05
         WHEN salary > 50000 THEN salary * 1.07
       END AS New_Salary
FROM employee_salary;
```
<img width="1530" height="873" alt="image" src="https://github.com/user-attachments/assets/6aeb44d8-686a-4a4b-b246-a8d52c9c5096" />

---

### 3. Bonus Calculation

```sql
SELECT first_name, 
       last_name,
       CASE
         WHEN dept_id = 6 THEN salary * 1.10
       END AS Bonus
FROM employee_salary;
```

---

### 4. Combined Example (Salary + Bonus)

```sql
SELECT first_name, 
       last_name,
       CASE
         WHEN salary < 50000 THEN salary * 1.05
         WHEN salary > 50000 THEN salary * 1.07
       END AS New_Salary,
       CASE
         WHEN dept_id = 6 THEN salary * 1.10
       END AS Bonus
FROM employee_salary;
```
<img width="1530" height="873" alt="image" src="https://github.com/user-attachments/assets/5cdc191b-355c-431e-b252-80a1ddc2ef38" />

---

## 🧠 Summary

| Feature | Description                 |
| ------- | --------------------------- |
| CASE    | Adds conditional logic      |
| WHEN    | Specifies condition         |
| THEN    | Output if condition is true |
| ELSE    | Default output              |
| END     | Closes the CASE statement   |

---


# sql-case-statements
This demonstrates how to use CASE statements in SQL to add logic to queries, similar to IF-ELSE conditions in programming.
