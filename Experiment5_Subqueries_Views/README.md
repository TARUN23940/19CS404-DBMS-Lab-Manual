# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
--
Write a query to display all the customers whose ID is the difference between the salesperson ID of Mc Lyon and 2001.

salesman table

name            | type
--------------- | ---------------
salesman_id      |numeric(5)
name            | varchar(30)
city             |varchar(15)
commission      | decimal(5,2)

customer table

name        | type
----------- | ----------
customer_id | int
cust_name   | text
city        | text
grade       | int
salesman_id | int

```sql
select * from customer
where customer_id in (select salesman_id -2001 from salesman where name like '%MC Lyon%');
```

**Output:**

<img width="1273" height="367" alt="image" src="https://github.com/user-attachments/assets/65c49fe2-85a0-4187-9f0e-ea0281473701" />

**Question 2**
---
From the following tables, write a SQL query to find all the orders generated in New York city. Return ord_no, purch_amt, ord_date, customer_id and salesman_id.

SALESMAN TABLE

name        |       type
-----------  |      ----------
salesman_id | numeric(5)
name         |varchar(30)
city         |varchar(15)
commission   |decimal(5,2)

ORDERS TABLE

name       |     type
----------  |    ----------
ord_no      | int
purch_amt    |real
ord_date     |text
customer_id  |int
salesman_id  |int

```sql
select ord_no,purch_amt,ord_date,customer_id,salesman_id
from ORDERS
where salesman_id IN (select salesman_id from salesman where city='New York');
```

**Output:**

<img width="1262" height="548" alt="image" src="https://github.com/user-attachments/assets/28933677-cb1c-42d1-a855-9478ec621d81" />

**Question 3**
---
Write a SQL query that retrieves the names of students and their corresponding grades, where the grade is equal to the maximum grade achieved in each subject.

Sample table: GRADES (attributes: student_id, student_name, subject, grade)

```sql
select student_name,grade
from grades
where(subject,grade) in (select subject,MAX(grade) from grades group by subject);
```

**Output:**

<img width="840" height="500" alt="image" src="https://github.com/user-attachments/assets/9b442946-13b9-48cc-8985-14bd1a6194c1" />

**Question 4**
---
Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose salary is EQUAL TO $1500.

Sample table: CUSTOMERS

ID         | NAME      |  AGE       | ADDRESS     |SALARY
----------  |---------- | ---------- | ----------  |----------
1          |Ramesh    | 32           | Ahmedabad    | 2000
2          |Khilan      |  25         |     Delhi    |             1500
3          |Kaushik     | 23           |   Kota       |           2000
4          |Chaitali     |  25          |   Mumbai     |       6500
5          |Hardik       | 27            |  Bhopal      |        8500
6          |Komal        | 22             | Hyderabad    |   4500
7          |Muffy         | 24            |Indore         |   10000

```sql
select * from customers where SALARY=1500;
```

**Output:**

<img width="1265" height="408" alt="image" src="https://github.com/user-attachments/assets/700b1c49-0732-4e79-8760-e6426ce2c137" />

**Question 5**
---
Write a SQL query to List departments with names longer than the average length

Departments Table (attributes: department_id, department_name)
```sql
select department_id as depar,department_name
from departments
where length(department_name)>(select avg(length(department_name)) from departments);
```

**Output:**

<img width="647" height="477" alt="image" src="https://github.com/user-attachments/assets/9228ff02-f2c7-4150-afbe-ad2a7b350310" />

**Question 6**
---
Write a SQL query that retrieves the all the columns from the Table Grades, where the grade is equal to the minimum grade achieved in each subject.

Sample table: GRADES (attributes: student_id, student_name, subject, grade)
```sql
select * from grades where (subject,grade) in (
    select subject,min(grade) from grades group by subject);
```

**Output:**

<img width="1262" height="526" alt="image" src="https://github.com/user-attachments/assets/0a23486f-1a99-46bc-a78f-a79a9e023742" />

**Question 7**
---
Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose Address as Delhi

Sample table: CUSTOMERS
ID         | NAME      |  AGE       | ADDRESS     |SALARY
----------  |---------- | ---------- | ----------  |----------
1          |Ramesh    | 32           | Ahmedabad    | 2000
2          |Khilan      |  25         |     Delhi    |             1500
3          |Kaushik     | 23           |   Kota       |           2000
4          |Chaitali     |  25          |   Mumbai     |       6500
5          |Hardik       | 27            |  Bhopal      |        8500
6          |Komal        | 22             | Hyderabad    |   4500
7          |Muffy         | 24            |Indore         |   10000

```sql
select * from customers where ADDRESS='Delhi';
```

**Output:**

<img width="1198" height="408" alt="image" src="https://github.com/user-attachments/assets/e2b1c885-c087-4589-89be-3ce0566ffd4d" />

**Question 8**
---
Write a SQL query to Retrieve the medications with dosages equal to the highest dosage

Table Name: Medications (attributes: medication_id, medication_name, dosage)
```sql
select * from medications
where dosage=(select max(dosage) from medications);
```

**Output:**

<img width="903" height="458" alt="image" src="https://github.com/user-attachments/assets/f4dabffb-cb91-49ac-a7f7-6bbbe5e61b95" />

**Question 9**
---
Write a SQL query to Find employees who have an age less than the average age of employees with incomes over 1 million

Employee Table

name          |   type
------------   |---------------
id              |      INTEGER
name            |  TEXT
age             |    INTEGER
city             |    TEXT
income          | INTEGER

```sql
select * from employee
where age<(select avg(age) from employee where income>1000000);
```

**Output:**

<img width="1260" height="496" alt="image" src="https://github.com/user-attachments/assets/c0c523e7-4024-4b76-8a53-9f1bc3014a60" />

**Question 10**
---
Write a SQL query to Retrieve the names and cities of customers who have the same city as customers with IDs 3 and 7

SAMPLE TABLE: customer

name            | type
--------------- | ---------------
id              | INTEGER
name            | TEXT
city            | TEXT
email           | TEXT
phone           | INTEGER

```sql
select name,city
from customer
where city in(select city from customer where id in (3,7));
```

**Output:**
<img width="657" height="517" alt="Screenshot 2026-12-01 153402" src="https://github.com/user-attachments/assets/2fe8f100-3a4b-4ae2-a7c9-1189f64ec296" />


## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
