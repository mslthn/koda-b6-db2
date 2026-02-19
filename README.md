---
title : e-wallet ERD
---
```mermaid

erDiagram
    direction TB
    
    USER {
        string id PK
        string name
        string gender
        string status
    }

    PROFILE {
        string id PK
        string userID FK
        string email
        string phone
        string address
    }

    ACCOUNT {
        string id PK
        string userID FK
        int balance
        string status
    }

    HISTORY {
        string id
        string date
        string type
        int amount
    }

    TRANSACTION {
        string id
        string userID FK
        string accountID FK
        string type
        int amount
        string status

    }

    USER ||--|| PROFILE : has
    USER ||--|| ACCOUNT : has
    USER ||--|{ HISTORY : has
    ACCOUNT ||--o{ TRANSACTION : do
```