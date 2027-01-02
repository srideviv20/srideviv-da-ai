# PayWave – Business Story



PayWave is a digital wallet application used by customers in the Kochi region.



1. When a customer registers in the PayWave app, their details are stored in the `users` table.

2. Merchant information is maintained in the `merchants` table.

3. Campaign details, including cashback offers, are stored in the `campaigns` table.

4. When a customer makes a payment, the transaction details are recorded in the `transactions` table.

5. Transaction records contain details such as user, merchant, amount, payment type, status, bank partner, and cashback.

6. If a successful payment is refunded, the refund details are stored in the `refunds` table and linked to the original transaction.




```mermaid
erDiagram
    USERS ||--o{ TRANSACTIONS : makes
    MERCHANTS o|--o{ TRANSACTIONS : receives
    CAMPAIGNS o|--o{ USERS : signup_campaign
    CAMPAIGNS o|--o{ TRANSACTIONS : cashback_campaign
    TRANSACTIONS ||--o{ REFUNDS : has
    USERS o|--o{ USERS : referred_by

    USERS {
        VARCHAR user_id PK
        VARCHAR referred_by FK
        VARCHAR signup_campaign FK
        DATE signup_date
        VARCHAR city
    }

    MERCHANTS {
        VARCHAR merchant_id PK
        VARCHAR merchant_name
        VARCHAR category
        VARCHAR city
        DECIMAL mdr_pct
    }

    CAMPAIGNS {
        VARCHAR campaign_id PK
        VARCHAR campaign_name
        DATE start_date
        DATE end_date
    }

    TRANSACTIONS {
        BIGINT txn_id PK
        VARCHAR user_id FK
        VARCHAR merchant_id FK
        VARCHAR campaign_id FK
        DECIMAL amount
        VARCHAR status
    }

    REFUNDS {
        VARCHAR refund_id PK
        BIGINT txn_id FK
        DECIMAL refund_amount
        DATE refund_date
    }
```


## Table Relationships


1. Users to Transactions: One user can make many transactions.

2. Merchants to Transactions: One merchant can receive many transactions.

3. Campaigns to Users: A campaign can be linked to many users.

4. Campaigns to Transactions: A campaign can be linked to many transactions.

5. Transactions to Refunds: A transaction can have refund records.

6. Users to Users: A user can refer other users.
