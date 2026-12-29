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
```