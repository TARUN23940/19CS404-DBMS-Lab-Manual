# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
--
Write a SQL statement to update the product_name as 'Grapefruit' whose product_id is 4 in the products table.

products table

---------------
product_id
product_name
category_id
availability
```sql
UPDATE products
SET product_name= 'Grapefruit'
WHERE product_id=4;
```

**Output:**

<img width="1197" height="298" alt="image" src="https://github.com/user-attachments/assets/e9b8a334-86e4-4a68-95d7-59b49abb0aa1" />

**Question 2**
---
Write a SQL statement to Update the product_name to 'Premium Bread' whose product ID is 5 in the products table.

Products table

---------------
product_id
product_name
category
cost_price
sell_price
reorder_lvl
quantity
supplier_id
```sql
UPDATE Products
SET product_name='Premium Bread'
WHERE product_id=5;
```

**Output:**

<img width="1208" height="470" alt="image" src="https://github.com/user-attachments/assets/c4399fa3-6fbc-4361-97d5-a79f408df19f" />

**Question 3**
---
Increase the reorder level by 30% for products from 'Food' category having quantity in stock less than 50% of existing reorder level in the products table
name               type
--------------  ----------
product_id         INT
product_name       VARCHAR(10)
category           VARCHAR(50)
cost_price         DECIMAL(10)
sell_price         DECIMAL(10)
reorder_lvl        INT
quantity              INT
supplier_id           INT
```sql
UPDATE products
SET reorder_lvl=reorder_lvl+reorder_lvl*0.3
WHERE category='Food' AND quantity<50;
```

**Output:**

<img width="1203" height="470" alt="image" src="https://github.com/user-attachments/assets/9d151770-7d53-487f-b6a0-41e60ecc5a91" />

**Question 4**
---
Write a SQL statement to Update the reorder level to 20 where the quantity in stock is less than 10 and product category is 'Snacks' in the products table.

Products table

---------------
product_id
product_name
category
cost_price
sell_price
reorder_lvl
quantity
supplier_id
```sql
UPDATE Products
SET reorder_lvl=20
WHERE quantity<10 AND category='Snacks';
```

**Output:**

<img width="1202" height="640" alt="image" src="https://github.com/user-attachments/assets/48646ca8-cacc-4c48-9a8f-b7d1462bf879" />

**Question 5**
---
Write a SQL statement to Update the grade of all customers in Chennai city as  5. 

Customer table (customer_id,cust_name,city,grade,salesman_id)
```sql
UPDATE Customer
SET grade=5
WHERE city='Chennai';
```

**Output:**

<img width="1207" height="548" alt="image" src="https://github.com/user-attachments/assets/7dd7433c-010d-4a88-9c03-24350a0093b9" />

**Question 6**
---
Write a SQL query to Delete a Specific Surgery whose ID is 3 or surgeon ID is 4.

Sample table: Surgeries

```sql
DELETE FROM Surgeries
WHERE surgery_id=3 OR surgeon_id=4;
```

**Output:**

<img width="1200" height="845" alt="image" src="https://github.com/user-attachments/assets/61a371e8-07fd-4afa-9b86-69bf37230831" />

**Question 7**
---
Write a SQL query to Delete customers whose 'GRADE' is greater than 2 and have a 'PAYMENT_AMT' less than the average 'PAYMENT_AMT' for all customers, or whose 'OUTSTANDING_AMT' is greater than 8000:

Sample table: Customer
```sql
DELETE FROM Customer
WHERE GRADE>2 AND PAYMENT_AMT<(SELECT AVG(PAYMENT_AMT) FROM Customer) OR OUTSTANDING_AMT>8000;
```

**Output:**

<img width="1198" height="738" alt="image" src="https://github.com/user-attachments/assets/db438273-1cd4-4ba5-b2c5-2edadeec79ac" />

**Question 8**
---
Write a SQL query to Delete customers from 'customer' table where 'CUST_NAME' has exactly 6 characters.

Sample table: Customer
```sql
DELETE FROM Customer
WHERE LENGTH(CUST_NAME)=6;
```

**Output:**

<img width="1208" height="811" alt="image" src="https://github.com/user-attachments/assets/85445565-2653-421f-8eab-99b3f68cb3ff" />

**Question 9**
---
Write a SQL query to Delete a Specific Surgery which was made on 28th Feb 2024.

Sample table: Surgeries

attributes: surgery_id, patient_id, surgeon_id, surgery_date
```sql
DELETE FROM Surgeries
WHERE surgery_date='2024-02-28';
```

**Output:**

<img width="1206" height="452" alt="image" src="https://github.com/user-attachments/assets/4b2a0334-7e33-415a-be2d-ab6036d7cbe7" />

**Question 10**
---
Write a SQL query to Delete customers with 'GRADE' 2 and 'CUST_NAME' starting with 'M', and whose 'PAYMENT_AMT' is less than 3000

Sample table: Customer
```sql
DELETE FROM Customer
WHERE GRADE=2 AND CUST_NAME LIKE 'M%' AND PAYMENT_AMT<3000;
```

**Output:**

<img width="1207" height="465" alt="Screenshot 2026-12-01 151938" src="https://github.com/user-attachments/assets/6ce9ee16-2ebd-4f7c-81c1-6dec0f003c8e" />

## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
