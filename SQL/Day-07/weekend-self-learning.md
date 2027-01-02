# Day 07 – SQL Weekend Self-Learning


## 1. Project Overview

This self-learning task focuses on exploring the TrustBank database using SQL and MySQL Workbench.

## 2. Tools Used
- MySQL Server 8.0

- MySQL Workbench 8.0


## 3. SQL Queries Executed

```sql

SHOW DATABASES;

USE trustbank;

SHOW TABLES;

DESCRIBE customers;

DESCRIBE transactions;

SELECT * FROM branches;

SELECT * FROM customers LIMIT 10;

SELECT * FROM accounts LIMIT 10;

SELECT * FROM transactions LIMIT 20;

SELECT * FROM loans LIMIT 10;

SELECT COUNT(*) FROM transactions;
```

## 4. Answers to 5 Questions


### Q1. How many branches and cities are there?
**Answer:** The TrustBank database contains 12 branches across 7 cities:

- Chennai

- Coimbatore

- Madurai

- Bengaluru

- Hyderabad

- Kochi

- Tiruchirappalli

### Q2. What types of accounts does customer C00001 have?
**Answer:** Customer C00001 has two accounts:

- Savings Account

- Fixed Deposit (FD) Account


### Q3. What are the available transaction channels?


**Answer:** The TrustBank database contains the following transaction channels:

- NEFT

- NEFT-Out

- Card

- ATM

- Branch

- UPI

- IMPS

- CARD-POS

- RTGS

- BR-CASH

- IMPS-P2A

- ATM-WDL

- UPI-P2M

- POS

- UPI-P2P

- RTGS-Out

Some channel values represent similar transaction types with different descriptions.

### Q4. Which columns in the transactions table are dates, numbers, and text?


**Answer:**

Based on the output of the DESCRIBE transactions; command, the columns are classified as follows:



1. Date and Time Column:



- txn_datetime – DATETIME



2. Numeric Columns:


- txn_id – BIGINT

- amount – DECIMAL(12,2)


3. Text Columns:


- account_id – VARCHAR(12)

- txn_type – VARCHAR(6)

- channel – VARCHAR(10)

- category – VARCHAR(20)


Observation:


- txn_id is the Primary Key (PRI).

- account_id is indexed (MUL).

- category allows NULL values.

- amount stores transaction values with two decimal places.

### Q5. Explain one loan record.

**Answer:**


| Field | Details |

|:---|:---|

| Loan ID | LN000001 |

| Loan Type | Home Loan |

| Principal Amount | ?18,19,000 |

| Interest Rate | 9.13% |

| Tenure | 240 Months |

| EMI | ?16,518.41 |

| Outstanding Amount | ?14,80,211.25 |

| Overdue Days | 0 |

| Status | Active |

**Explanation:**

- **Principal:** Original loan amount.

- **EMI:** Monthly loan payment.

- **Outstanding:** Remaining loan balance.

- **Overdue Days:** Number of delayed payment days.

- **Status:** Active means the loan is ongoing.

## 5. Screenshot of Branches Query

The following screenshot shows the output of the SQL query executed in MySQL Workbench.

**SQL Query:**


```sql
SELECT * FROM branches;

```

![Branches Query Output](branches-output.png)

## 6. What I Learned

- Learned to connect to MySQL Server using MySQL Workbench.

- Practiced basic SQL commands.

- Explored the TrustBank database and its tables.

- Learned to retrieve and analyze data using SELECT queries.

- Understood basic customer, account, branch, transaction, and loan details.