# Football Ticket Booking System ERD

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : "places"
    MATCHES ||--o{ BOOKINGS : "has"

    USERS {
        INTEGER user_id PK
        VARCHAR full_name
        VARCHAR email UK
        VARCHAR role
        VARCHAR phone_number
    }

    MATCHES {
        INTEGER match_id PK
        VARCHAR fixture
        VARCHAR tournament_category
        DECIMAL base_ticket_price
        VARCHAR match_status
    }
```