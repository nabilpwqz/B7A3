# Football Ticket Booking System ERD

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : "places"
    MATCHES ||--o{ BOOKINGS : "has"
```