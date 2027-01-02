# Day 07 – SQL Foundations and TrustBank Overview



## 1. SQL vs MySQL vs RDBMS vs MySQL Workbench


- **SQL:** SQL stands for Structured Query Language. It is used to communicate with databases and retrieve or manage data.

- **MySQL:** MySQL is a relational database management system that uses SQL to store and manage data.

- **RDBMS:** A Relational Database Management System stores data in related tables using keys.

- **MySQL Workbench:** It is a graphical tool used to write SQL queries, execute them, and view query results.



## 2. Client vs Server



A client sends requests, and a server processes those requests and returns results.


For example, MySQL Workbench acts as a client. MySQL Server processes the SQL query and sends the result back to Workbench.



## 3. Primary Key vs Foreign Key


- **Primary Key (PK):** A unique value used to identify each record in a table.

- **Foreign Key (FK):** A column that connects one table to another table by referencing its primary key.


**TrustBank Example:**


The `customer_id` column in the `customers` table is a Primary Key. The same `customer_id` in the `accounts` table acts as a Foreign Key.


This relationship helps connect customers with their accounts.



## 4. Savings Account vs Current Account vs Fixed Deposit


- **Savings Account:** Used by individuals to save money and manage everyday transactions. It usually earns interest.

- **Current Account:** Mainly used by businesses for frequent transactions. It generally does not earn interest.

- **Fixed Deposit (FD):** Money is deposited for a fixed period and earns interest at an agreed rate.



## 5. CASA and NPA


- **CASA:** CASA stands for Current Account and Savings Account. It represents the deposits held in these two types of accounts.
- **NPA:** NPA stands for Non-Performing Asset. A loan becomes an NPA when the repayment remains overdue for more than 90 days.



## 6. TrustBank Database Understanding


TrustBank is a South Indian bank with 12 branches across 7 cities. It moved its data from separate Excel reports into a MySQL database in 2024.


The database contains six main tables:


1. Branches

2. Customers

3. Accounts

4. Transactions

5. Loans

6. Cards


These tables are connected through primary and foreign keys.



## 7. Understanding the Customer Data Flow


A customer can have multiple accounts, transactions, loans, and cards.


For example, when a customer opens an account, a record is stored in the `accounts` table. Whenever money is deposited or withdrawn, a new record is stored in the `transactions` table.


This structure helps the bank maintain organised data and analyse customer activities.



## 8. Data Quality Issues in TrustBank


Some data quality issues identified in the TrustBank story include:


- Different spellings for city names.

- Old transaction channel codes.

- Duplicate customer records with the same PAN.

- Loans that are overdue but not marked as NPA.

- Zero or negative transaction amounts.

- Transaction dates beyond the expected extract date.


These issues need to be identified and analysed using SQL.



## 9. Learning Outcome


Through this task, I understood the basic banking concepts, database fundamentals, client-server architecture, and relationships between tables. I also learned how SQL and MySQL are used to manage and analyse real-world banking data.