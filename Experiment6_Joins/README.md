# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--
From the following tables write a SQL query to find those customers with a grade less than 300. Return cust_name, customer city, grade, Salesman, salesmancity. The result should be ordered by ascending customer_id. 

Sample table: customer
```sql
SELECT 
    c.cust_name,
    c.city AS "city",
    c.grade,
    s.name AS "Salesman",
    s.city AS "city"
FROM customer c
JOIN salesman s 
    ON c.salesman_id = s.salesman_id
WHERE c.grade < 300
ORDER BY c.customer_id ASC;
```

**Output:**

<img width="1270" height="827" alt="image" src="https://github.com/user-attachments/assets/fc68f296-2511-4f2a-ba79-fc57eda6ce08" />

**Question 2**
---
Write the SQL query that achieves the selection of the first name from the "patients" table (aliased as "patient_name"), with an inner join on the "patient_id" column and a condition filtering for test results with the test name 'Blood Pressure'.

PATIENTS TABLE:
```sql
SELECT p.first_name AS patient_name
FROM patients p
INNER JOIN test_results t 
    ON p.patient_id = t.patient_id
WHERE t.test_name = 'Blood Pressure';
```

**Output:**

<img width="417" height="491" alt="image" src="https://github.com/user-attachments/assets/0e06ff44-088f-492c-bb39-eb7db51c61bf" />

**Question 3**
---
Write the SQL query that achieves the selection of the "cust_name" column from the "customer" table (aliased as "c"), with a left join on the "customer_id" column and a condition filtering for orders with a purchase amount less than 100.

'customer' Table: (customer_id, cust_name, city, grade, salesman_id)

'orders' Table: (ord_no, purch_amt, ord_date, customer_id, salesman_id)
```sql
SELECT c.cust_name
FROM customer c
LEFT JOIN orders o 
    ON c.customer_id = o.customer_id
WHERE o.purch_amt < 100;
```

**Output:**

<img width="443" height="565" alt="image" src="https://github.com/user-attachments/assets/aebd2e44-e073-40b2-90dc-868c20e86566" />

**Question 4**
---
Write the SQL query that achieves the selection of the first name from the "patients" table (aliased as "patient_name") and all columns from the "test_results" table (aliased as "t"), with an inner join on the "patient_id" column.
```sql
SELECT p.first_name AS patient_name, t.*
FROM patients p
INNER JOIN test_results t 
    ON p.patient_id = t.patient_id;
```

**Output:**

<img width="1268" height="576" alt="image" src="https://github.com/user-attachments/assets/d88b9a00-380e-482f-89cf-d1c7e02c3893" />

**Question 5**
---
From the following tables write a SQL query to find the details of an order. Return ord_no, ord_date, purch_amt, Customer Name, grade, Salesman, commission. 

Sample table: orders
```sql
SELECT 
    o.ord_no,
    o.ord_date,
    o.purch_amt,
    c.cust_name AS "Customer Name",
    c.grade,
    s.name AS "Salesman",
    s.commission
FROM orders o
INNER JOIN customer c 
    ON o.customer_id = c.customer_id
INNER JOIN salesman s 
    ON o.salesman_id = s.salesman_id;
```

**Output:**

<img width="1256" height="826" alt="image" src="https://github.com/user-attachments/assets/ad723c0e-9434-4459-b1cc-bd83dac79bf9" />

**Question 6**
---
Write the SQL query that achieves the selection of all columns from the "salesman" table (aliased as "s"), with a left join on the "salesman_id" column and a condition filtering for customers with the name 'Fabian Johns'.

Customer Table: (customer_id, cust_name, city, grade, salesman_id)

Salesman Table: (salesman_id, name, city, commission)
```sql
SELECT s.*
FROM customer c
LEFT JOIN salesman s 
    ON c.salesman_id = s.salesman_id
WHERE c.cust_name = 'Fabian Johns';
```

**Output:**

<img width="1252" height="506" alt="image" src="https://github.com/user-attachments/assets/813ed89c-50e5-410a-b15c-9cbb5f71c34d" />

**Question 7**
---
 From the following tables write a SQL query to find the salesperson(s) and the customer(s) he represents. Return Customer Name, city, Salesman, commission.

Sample table: customer
```sql
SELECT 
    c.cust_name AS "Customer Name",
    c.city,
    s.name AS "Salesman",
    s.commission
FROM customer c
JOIN salesman s 
    ON c.salesman_id = s.salesman_id;
```

**Output:**

<img width="1248" height="836" alt="image" src="https://github.com/user-attachments/assets/7b673a08-1936-4395-aff8-4af18f0591d4" />

**Question 8**
---
Write the SQL query that accomplishes the selection of all columns from the "patients" table and the first name of doctors from the "doctors" table, with an inner join on the "doctor_id" column
```sql
SELECT p.*, d.first_name AS doctor_name
FROM patients p
INNER JOIN doctors d 
    ON p.doctor_id = d.doctor_id;
```

**Output:**

<img width="1255" height="655" alt="image" src="https://github.com/user-attachments/assets/f81faf83-9282-4d0c-a8dd-24ef25ecf3b0" />

**Question 9**
---
SQL statement to generate a report with customer name, city, order number, order date, order amount, salesperson name, and commission to determine if any of the existing customers have not placed orders or if they have placed orders through their salesman or by themselves.

Sample table: customer
```sql
SELECT 
    c.cust_name,
    c.city,
    o.ord_no,
    o.ord_date,
    o.purch_amt AS "Order Amount",
    s.name,
    s.commission
FROM customer c
LEFT OUTER JOIN orders o 
    ON c.customer_id = o.customer_id
LEFT OUTER JOIN salesman s 
    ON c.salesman_id = s.salesman_id;
```

**Output:**

<img width="1252" height="832" alt="image" src="https://github.com/user-attachments/assets/c5369296-0ea1-4ebe-b3fc-9a8c44b73276" />

**Question 10**
---
From the following tables write a SQL query to find those orders where the order amount exists between 500 and 2000. Return ord_no, purch_amt, cust_name, city.

Sample table: customer
```sql
SELECT 
    o.ord_no,
    o.purch_amt,
    c.cust_name,
    c.city
FROM orders o
INNER JOIN customer c 
    ON o.customer_id = c.customer_id
WHERE o.purch_amt BETWEEN 500 AND 2000;
```

**Output:**

<img width="1252" height="592" alt="Screenshot 2026-12-04 101429" src="https://github.com/user-attachments/assets/387ba2ff-05dc-426e-937b-6e390b04d759" />

## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
