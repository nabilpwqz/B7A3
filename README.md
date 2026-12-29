# Football Ticket Booking System

<div align="center">

**A database design and SQL assignment for managing users, football matches, and ticket bookings.**

![SQL](https://img.shields.io/badge/SQL-PostgreSQL%20%7C%20SQLite-blue)
![Database](https://img.shields.io/badge/Database-Relational-green)
![Assignment](https://img.shields.io/badge/Status-Completed-success)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Database Schema](#database-schema)
- [Entity Relationship Diagram](#entity-relationship-diagram)
- [Sample Data](#sample-data)
- [SQL Solutions](#sql-solutions)
- [Theory Answers](#theory-answers)
- [How to Run](#how-to-run)
- [Project Structure](#project-structure)
- [Submission Checklist](#submission-checklist)

---

## Overview

The **Football Ticket Booking System** is a simplified relational database that connects:

- Registered users and platform administrators
- Upcoming football matches and ticket inventory
- Individual booking and payment records

This project demonstrates table design, primary and foreign keys, referential integrity, constraints, joins, subqueries, aggregation, null handling, pattern matching, and pagination.

---

## Database Schema

### 1. Users

Stores customers and ticket managers.

| Column | Type | Constraint | Description |
|---|---|---|---|
| `user_id` | `INTEGER` | Primary key | Unique user identifier |
| `full_name` | `VARCHAR(100)` | Not null | User's full name |
| `email` | `VARCHAR(150)` | Unique, not null | Login email address |
| `role` | `VARCHAR(20)` | Check constraint | `Ticket Manager` or `Football Fan` |
| `phone_number` | `VARCHAR(20)` | Nullable | Contact phone number |

### 2. Matches

Stores match details and ticket availability.

| Column | Type | Constraint | Description |
|---|---|---|---|
| `match_id` | `INTEGER` | Primary key | Unique match identifier |
| `fixture` | `VARCHAR(150)` | Not null | Competing teams |
| `tournament_category` | `VARCHAR(100)` | Not null | League or cup name |
| `base_ticket_price` | `DECIMAL(10,2)` | Not negative | Standard ticket price |
| `match_status` | `VARCHAR(20)` | Check constraint | Ticket availability status |

### 3. Bookings

Links users to matches and stores seat and payment information.

| Column | Type | Constraint | Description |
|---|---|---|---|
| `booking_id` | `INTEGER` | Primary key | Unique booking identifier |
| `user_id` | `INTEGER` | Foreign key | References `Users.user_id` |
| `match_id` | `INTEGER` | Foreign key | References `Matches.match_id` |
| `seat_number` | `VARCHAR(20)` | Nullable | Reserved stadium seat |
| `payment_status` | `VARCHAR(20)` | Check constraint | Payment resolution status |
| `total_cost` | `DECIMAL(10,2)` | Not negative | Final booking cost |

---

## Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : places
    MATCHES ||--o{ BOOKINGS : has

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

    BOOKINGS {
        INTEGER booking_id PK
        INTEGER user_id FK
        INTEGER match_id FK
        VARCHAR seat_number
        VARCHAR payment_status
        DECIMAL total_cost
    }
```

### Cardinality

- **One User → Many Bookings:** A fan may make multiple purchases.
- **Many Bookings → One Match:** A match may receive thousands of bookings.
- **Booking → User + Match:** Each booking row associates one seat reservation with one user and one match.

A standalone draw-ready ERD is available in [ERD.md](./ERD.md).

---

## Sample Data

### Users

| `user_id` | `full_name` | `email` | `role` | `phone_number` |
|---:|---|---|---|---|
| 1 | Tanvir Rahman | tanvir@mail.com | Football Fan | +8801711111111 |
| 2 | Asif Haque | asif@mail.com | Football Fan | +8801722222222 |
| 3 | Sajjad Rahman | sajjad@mail.com | Ticket Manager | +8801733333333 |
| 4 | Jannat Ara | jannat@mail.com | Football Fan | `NULL` |

### Matches

| `match_id` | `fixture` | `tournament_category` | `base_ticket_price` | `match_status` |
|---:|---|---|---:|---|
| 101 | Real Madrid vs Barcelona | Champions League | 150.00 | Available |
| 102 | Man City vs Liverpool | Premier League | 120.00 | Selling Fast |
| 103 | Bayern Munich vs PSG | Champions League | 130.00 | Available |
| 104 | AC Milan vs Inter Milan | Serie A | 90.00 | Sold Out |
| 105 | Juventus vs Roma | Serie A | 80.00 | Available |

### Bookings

| `booking_id` | `user_id` | `match_id` | `seat_number` | `payment_status` | `total_cost` |
|---:|---:|---:|---|---|---:|
| 501 | 1 | 101 | A-12 | Confirmed | 150.00 |
| 502 | 1 | 102 | B-04 | Confirmed | 120.00 |
| 503 | 2 | 101 | A-13 | Confirmed | 150.00 |
| 504 | 2 | 101 | `NULL` | `NULL` | 150.00 |
| 505 | 3 | 102 | C-20 | Pending | 120.00 |

---

## SQL Solutions

All schema statements, sample inserts, and solutions are in [QUERY.sql](./QUERY.sql).

### Query 1: Available Champions League matches

```sql
SELECT match_id, fixture, base_ticket_price
FROM Matches
WHERE tournament_category = 'Champions League'
  AND match_status = 'Available';
```

**Expected output**

| `match_id` | `fixture` | `base_ticket_price` |
|---:|---|---:|
| 101 | Real Madrid vs Barcelona | 150.00 |
| 103 | Bayern Munich vs PSG | 130.00 |

### Query 2: Search names with `LIKE` / `ILIKE`

```sql
SELECT user_id, full_name, email
FROM Users
WHERE full_name ILIKE 'Tanvir%'
   OR full_name ILIKE '%Haque%';
```

**Expected output**

| `user_id` | `full_name` | `email` |
|---:|---|---|
| 1 | Tanvir Rahman | tanvir@mail.com |
| 2 | Asif Haque | asif@mail.com |

### Query 3: Replace missing payment status

```sql
SELECT
    booking_id,
    user_id,
    match_id,
    COALESCE(payment_status, 'Action Required') AS systematic_status
FROM Bookings
WHERE payment_status IS NULL;
```

**Expected output**

| `booking_id` | `user_id` | `match_id` | `systematic_status` |
|---:|---:|---:|---|
| 504 | 2 | 101 | Action Required |

### Query 4: Booking details with `INNER JOIN`

```sql
SELECT
    b.booking_id,
    u.full_name,
    m.fixture,
    b.total_cost
FROM Bookings AS b
INNER JOIN Users AS u ON b.user_id = u.user_id
INNER JOIN Matches AS m ON b.match_id = m.match_id;
```

### Query 5: All users with or without bookings

```sql
SELECT
    u.user_id,
    u.full_name,
    b.booking_id
FROM Users AS u
LEFT JOIN Bookings AS b ON u.user_id = b.user_id
ORDER BY u.user_id, b.booking_id;
```

`Jannat Ara` appears once with `booking_id = NULL` because she has not made a booking.

### Query 6: Above-average booking costs

```sql
SELECT booking_id, match_id, total_cost
FROM Bookings
WHERE total_cost > (
    SELECT AVG(total_cost)
    FROM Bookings
);
```

### Query 7: Second and third most expensive matches

```sql
SELECT match_id, fixture, base_ticket_price
FROM Matches
ORDER BY base_ticket_price DESC
OFFSET 1
LIMIT 2;
```

This skips the highest-priced match and retrieves the next two:

| `match_id` | `fixture` | `base_ticket_price` |
|---:|---|---:|
| 103 | Bayern Munich vs PSG | 130.00 |
| 102 | Man City vs Liverpool | 120.00 |

---

## Theory Answers

### 1. Foreign keys and referential integrity

A foreign key in `Bookings` links `user_id` and `match_id` to existing rows in `Users` and `Matches`. The database prevents a booking from referencing a user or match that does not exist, protecting referential integrity.

### 2. `WHERE` versus `HAVING`

`WHERE` filters individual rows before grouping. Aggregate functions operate after rows are grouped, so `COUNT(booking_id)` cannot normally be used directly in `WHERE`. `HAVING` filters rows **after** aggregation.

```sql
SELECT match_id, COUNT(booking_id) AS booking_count
FROM Bookings
GROUP BY match_id
HAVING COUNT(booking_id) >= 2;
```

### 3. Primary keys and `NULL`

A primary key guarantees uniqueness and, in relational database implementations, disallows `NULL`. This ensures that every record has a definite, addressable identifier rather than an unknown value that could undermine uniqueness and relationships.

---

## How to Run

The submitted SQL uses PostgreSQL-style `ILIKE`, `OFFSET`, and `LIMIT` syntax.

### PostgreSQL

1. Open a PostgreSQL database client such as pgAdmin or the SQL Shell.
2. Open [QUERY.sql](./QUERY.sql).
3. Execute the complete file once.
4. Run individual queries from the **PART 2** section.

### SQLite

The DDL and data setup work in SQLite. For SQLite execution, replace:

```sql
full_name ILIKE 'Tanvir%'
OR full_name ILIKE '%Haque%'
```

with case-insensitive matching:

```sql
LOWER(full_name) LIKE 'tanvir%'
OR LOWER(full_name) LIKE '%haque%'
```

---

## Project Structure

```text
.
├── README.md       # Project documentation
├── QUERY.sql       # Database schema, sample data, queries, and theory answers
└── ERD.md          # Mermaid ERD source
```

---

#   B 7 A 3  
 