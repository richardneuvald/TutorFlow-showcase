# Architecture

[Back to the overview](../README.md)

## System context

TutorFlow owns bookings, conversations and payment state. Card details are entered only on Stripe's page and never reach the TutorFlow server.

```mermaid
flowchart TB
    student(["Student"])
    tutor(["Tutor"])
    tf["TutorFlow<br/>API, web and mobile"]
    stripe["Stripe<br/>Checkout, invoices, refunds"]
    google["Google<br/>OAuth 2.0 and Meet"]
    fcm["Firebase Cloud Messaging"]
    smtp["SMTP server"]
    rates["Exchange rate API"]

    student -->|"search, book, chat"| tf
    tutor -->|"availability, approval, chat"| tf
    student -->|"card details"| stripe
    tf -->|"checkout, refund"| stripe
    stripe -->|"signed webhooks"| tf
    tf -->|"create meeting"| google
    tf -->|"push"| fcm
    tf -->|"email"| smtp
    tf -->|"fetch rates"| rates
```

## Containers

The API and its background workers run in one process. The web app is a static build served by Apache.

```mermaid
flowchart LR
    subgraph clients["Clients"]
        web["React web app"]
        mobile["Flutter app"]
    end
    subgraph server["Server side"]
        subgraph process["ASP.NET Core process"]
            api["REST API and SignalR hubs"]
            workers["Background workers"]
        end
        mq["RabbitMQ<br/>send, retry and dead queues"]
        db[("MariaDB")]
        files[("Uploaded avatars")]
    end
    web -->|"HTTPS and WebSocket"| api
    mobile -->|"HTTPS and WebSocket"| api
    api --> db
    api --> files
    api -->|"publish email"| mq
    mq -->|"consume email"| workers
    workers --> db
```

| Background worker | Job | Runs |
| --- | --- | --- |
| Email | Sends queued emails and retries failures | Continuously |
| Payment expiry | Cancels accepted bookings that missed the payment deadline | Every minute |
| Tutor status | Broadcasts online status changes | Every 30 seconds |
| Exchange rates | Refreshes currency rates | Every 12 hours |
| Account purge | Processes accounts due for permanent deletion | Daily |

## Backend layers

```mermaid
flowchart TB
    api["<b>API</b><br/>controllers, SignalR hubs, authentication, rate limits"]
    app["<b>Application</b><br/>business services, validation, background workers"]
    domain["<b>Domain</b><br/>entities, statuses, refund and deadline rules"]
    infra["<b>Infrastructure</b><br/>EF Core repositories, RabbitMQ, Stripe gateway, JWT"]
    api --> app
    app --> domain
    app --> infra
    infra --> domain
```

- Controllers and hubs share the same application services, so a rule behaves the same over REST and WebSocket.
- Stripe sits behind a gateway interface. Tests replace it with a fake and never call Stripe.
- This is a layered monolith, not strict Clean Architecture: application services use some framework types directly.

## Real-time updates

The clients use SignalR hubs split by topic: schedule, tutors and chat, notifications, settings, sign-in and presence. After a booking changes, the server pushes the new state to both participants.

```mermaid
sequenceDiagram
    actor S as Student
    participant A as API
    participant D as Database
    actor T as Tutor
    S->>A: Request a lesson
    A->>A: Check availability and overlap
    A->>D: Save as pending
    A-->>S: Booking created
    A-->>T: Booking created and notification
    T->>A: Accept
    A->>D: Save as confirmed with a payment deadline
    A-->>S: Booking updated and notification
    A-->>T: Booking updated
```

## Clients

**Web.** The React app is organised by feature: home, authentication and dashboard. Shared code holds the API client, SignalR connections, route guards and translations. When a request gets a 401 response, the client refreshes the session once. Other failed requests wait for that same refresh and are then retried.

**Mobile.** The Flutter app is a companion to the web app. It shares the same API and keeps networking, real-time connections, notifications and navigation in a common core. Deep links open the QR sign-in screen.

## Security measures

- Access and refresh tokens are kept in HTTP-only, secure, same-site cookies
- Passwords are hashed with BCrypt
- Sign-in, registration, password change by reset link and payment creation are rate limited
- Stripe webhook signatures are verified
- Stored Google tokens are encrypted
- Password reset links are short-lived and stop working once the password changes
