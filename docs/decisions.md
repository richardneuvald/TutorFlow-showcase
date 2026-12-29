# Technology decisions

[Back to the overview](../README.md)

Each entry covers the problem, the choice, the main alternatives and the cost of the choice.

## Layered monolith

- **Problem:** bookings, payments and notifications change together, and one person maintains the system.
- **Choice:** one ASP.NET Core application with separate API, application, domain and infrastructure layers.
- **Alternatives:** microservices would add network failures, distributed transactions and more deployments.
- **Cost:** the API and background workers are deployed and scaled together.

## MariaDB with Entity Framework Core

- **Problem:** bookings, users and payments are strongly related, and payment updates need transactions.
- **Choice:** a relational database, with schema changes kept as code migrations. Full-text indexes support tutor search.
- **Alternatives:** PostgreSQL would also fit well. A document database would move relationship checks into application code.
- **Cost:** search depends on a database-specific feature, so changing the database would take work.

## Stripe Checkout

- **Problem:** accept card payments without handling card data.
- **Choice:** Stripe's hosted payment page. A signed webhook confirms payment, not the browser's return to the site.
- **Alternatives:** an embedded card form gives more control over design but adds work and security responsibility.
- **Cost:** the student leaves the site to pay, and the system must handle late and repeated events.

## RabbitMQ for email

- **Problem:** a slow or unavailable mail server should not block registration or other requests.
- **Choice:** a durable queue. A failed email is retried up to three times, one minute apart, then moved to a dead-letter queue.
- **Alternatives:** sending within the request is simpler but fragile. An in-memory queue loses messages on restart.
- **Cost:** one more service to run and monitor.

## SignalR for live updates

- **Problem:** chat, bookings and payment status should update without reloading.
- **Choice:** SignalR, because it integrates with ASP.NET Core authentication and has clients for both apps.
- **Alternatives:** polling creates constant traffic. Raw WebSockets need custom reconnection and message routing.
- **Cost:** running several server instances would need a shared backplane.

## JWT in HTTP-only cookies

- **Problem:** keep users signed in without exposing tokens to browser scripts.
- **Choice:** short-lived access and longer-lived refresh tokens in HTTP-only, secure, same-site cookies.
- **Alternatives:** local storage is easier but readable by injected scripts. Server-side sessions are easier to revoke but need shared state.
- **Cost:** cookie rules constrain how the web app and API are hosted, and issued tokens cannot be revoked individually before they expire.

## Flutter for mobile

- **Problem:** support Android and iOS with limited development time.
- **Choice:** one Flutter codebase, focused on chat, notifications and QR sign-in.
- **Alternatives:** React Native would share a language with the web app. Native apps would mean two codebases.
- **Cost:** Dart is another language, and models are maintained separately from the web client.
