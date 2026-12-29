# Data model

[Back to the overview](../README.md)

A simplified view of the main entities. Authentication data, tokens and external identifiers are left out.

```mermaid
erDiagram
    USER ||--|| USER_SETTINGS : has
    USER ||--o| TEACHER : "may be"
    USER ||--o{ BOOKING : "books as student"
    USER ||--o{ MESSAGE : "sends and receives"
    USER ||--o{ NOTIFICATION : receives
    TEACHER ||--o| TEACHER_ADDRESS : has
    TEACHER ||--o{ TEACHER_AVAILABILITY : "is available"
    TEACHER ||--o{ TEACHER_SUBJECT : teaches
    SUBJECT ||--o{ TEACHER_SUBJECT : "is taught"
    TEACHER ||--o{ BOOKING : gives
    BOOKING |o--o{ PAYMENT : "payment attempts"

    USER {
        guid id PK
        string full_name
        enum role
    }
    TEACHER {
        guid id PK
        guid user_id FK
        decimal hourly_price
        enum currency
        enum education_type
    }
    TEACHER_AVAILABILITY {
        guid id PK
        guid teacher_id FK
        enum day_of_week
        time start_time
        time end_time
    }
    BOOKING {
        guid id PK
        guid student_id FK
        guid teacher_id FK
        datetime start_at
        datetime end_at
        enum status
        enum payment_status
        datetime payment_due_at
        decimal base_price
        decimal final_price
        decimal applied_exchange_rate
        int rating
    }
    PAYMENT {
        guid id PK
        guid booking_id FK
        int attempt
        decimal amount
        enum currency
        decimal refunded_amount
        enum status
    }
    MESSAGE {
        guid id PK
        guid sender_id FK
        guid receiver_id FK
        string content
        bool is_read
    }
```

## Choices worth noting

- **Two statuses on a booking.** Lesson status and payment status change for different reasons, so they are stored separately.
- **One row per payment attempt.** A failed or expired checkout stays in the history. The booking and attempt number are unique together, which prevents parallel checkouts.
- **The price is a snapshot.** A booking stores its final price and exchange rate. Later rate changes do not affect it.
- **Payments can outlive bookings.** The link is optional, so removing a booking does not remove its payment record.
- **Time-ordered IDs.** Entities use UUID version 7, which keeps new keys roughly in insertion order.
