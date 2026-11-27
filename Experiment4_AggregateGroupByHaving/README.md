# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
-- How many patients are there in each age group category (e.g., under 20, 20-30, 30-40, etc.)?

Sample table: Patients Table

```sql
-- select 
    case 
        when Age <20 then 'Under 20'
        when Age BETWEEN 20 and 31 then '20-30'
        when Age between 30 and 41 then '31-40'
        when Age between 40 and 50 then '41-50'
        else 'Above 50'
    end as AgeGroup,
    count(*) as TotalPatients
from (
    select cast ((julianday('now')-julianday(DateOfBirth))/365.25 as INTEGER )as Age
    from Patients 
    )
group by AgeGroup;
```

**Output:**

<img width="702" height="512" alt="image" src="https://github.com/user-attachments/assets/2c4faf48-2da9-4b46-9320-5fb3b7305d11" />

**Question 2**
---
What is the most common diagnosis among patients?

Sample table:MedicalRecords Table


```sql
select 
    Diagnosis,
    count(*)as DiagnosisCount 
from MedicalRecords
group by Diagnosis
order by DiagnosisCount DESC
limit 1;
```

**Output:**

<img width="823" height="365" alt="image" src="https://github.com/user-attachments/assets/42065c75-41ef-4d19-b59a-803dbb3abe56" />

**Question 3**
---
How many patients have expired insurance coverage for each insurance company?

Sample table:Insurance Table
```sql
select InsuranceCompany,
    count(*) as TotalExpiredPatients
from Insurance 
group by InsuranceCompany;
```

**Output:**

<img width="855" height="748" alt="image" src="https://github.com/user-attachments/assets/63cb0f44-14bd-41bf-93e4-be40e8f4c9b5" />

**Question 4**
---
Write a SQL query to find the average length of names for people living in Chennai?

Table: customer

name        type
----------  ----------
id          INTEGER
name        TEXT   
city        TEXT
email       TEXT
phone       INTEGER
```sql
select avg(length(name)) as avg_name_length
from customer
where city='Chennai';
```

**Output:**

<img width="418" height="385" alt="image" src="https://github.com/user-attachments/assets/4bd85a48-e12b-45df-81fa-cb5f206a3d92" />

**Question 5**
---
Write a SQL query to find the average length of email addresses (in characters):

Table: customer

name        type
----------  ----------
id          INTEGER
name        TEXT
city        TEXT
email       TEXT
phone       INTEGER
```sql
select avg(length(email)) as avg_email_length
from customer;
```

**Output:**

<img width="443" height="372" alt="image" src="https://github.com/user-attachments/assets/2271ec2f-0c57-4dae-b9e3-73da3802be6b" />

**Question 6**
---
Write a SQL query to calculate the average purchase amount of all orders. Return average purchase amount.

Sample table: orders

ord_no      purch_amt   ord_date    customer_id  salesman_id

----------  ----------  ----------  -----------  -----------

70001       150.5       2012-10-05  3005         5002

70009       270.65      2012-09-10  3001         5005

70002       65.26       2012-10-05  3002         5001
```sql
select avg(purch_amt) as AVERAGE
from orders;
```

**Output:**

<img width="342" height="360" alt="image" src="https://github.com/user-attachments/assets/cf7a686a-4da3-4c39-b331-029509717a1e" />

**Question 7**
---
Write a SQL query to calculate the total number of working hours of all employees

Sample table: employee1
```sql
select sum(workhour) as 'Total working hours'
from employee1;
```

**Output:**

<img width="503" height="360" alt="image" src="https://github.com/user-attachments/assets/9f32db61-4954-414d-8835-c6c071a10b3d" />

**Question 8**
---
Write the SQL query that achieves the grouping of data by occupation, calculates the average work hours for each occupation, and includes only those occupations where the average work hour falls between 10 and 12.

Sample table: employee1
```sql
select occupation, AVG(workhour)
from employee1
group by occupation
having AVG(workhour)between 10 and 12;
```

**Output:**

<img width="597" height="436" alt="image" src="https://github.com/user-attachments/assets/2bc92819-51e7-4316-8f6a-cb527f83de3c" />

**Question 9**
---
Write the SQL query that accomplishes the grouping of data by joining date (jdate), calculates the maximum work hours for each date, and excludes dates where the maximum work hour is not greater than 12.

Sample table: employee1
```sql
select jdate,MAX(workhour)
from employee1
group by jdate
having max(workhour) >12;
```

**Output:**

<img width="597" height="436" alt="image" src="https://github.com/user-attachments/assets/15312872-f4f9-413b-8af0-89466723f49c" />

**Question 10**
---
Write the SQL query that achieves the grouping of data by city, calculates the average income for each city, and includes only those cities where the average income is greater than 500,000.

Sample table: employee
```sql
select city, AVG(income)
from employee
group by city
having avg(income)>500000;
```

**Output:**

<img width="566" height="492" alt="image" src="https://github.com/user-attachments/assets/3d12b53b-4dfd-4329-a83a-7dfc9b41adf8" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
