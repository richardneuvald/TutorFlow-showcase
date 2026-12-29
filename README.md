# TutorFlow

**A platform where students find private tutors, book lessons, pay online and stay in touch, on web and mobile.**

TutorFlow is my BSc thesis project in Computer Science at the University of Pannonia, Hungary. It replaces the usual mix of calendar, chat app and spreadsheet with one system for tutors and their students.

> The source code is private. This repository presents the product, its architecture and the reasoning behind it.

[![Watch the TutorFlow demo video](docs/video/poster.png)](https://github.com/richardneuvald/TutorFlow-showcase/blob/main/docs/video/tutorflow-demo.mp4)

*One-minute walkthrough with English captions, recorded with demo data. The narration is AI-generated.*

## What it does

**Students**
- Search tutors by name or subject, and filter by subject, teaching mode and language
- Message a tutor, then book a free time slot for an online or in-person lesson
- See prices in HUF, EUR or USD, and pay by card through Stripe Checkout
- Open the invoice, cancel with a rule-based refund, and review a finished lesson

**Tutors**
- Set weekly availability, hourly rate, subjects and teaching mode
- Accept or reject booking requests
- Connect a Google account and create Google Meet links for lessons

**Everyone**
- Live updates for bookings, messages and notifications
- Sign in on the web by scanning a QR code with the mobile app
- English and Hungarian interface, with light and dark themes on the web

## Screenshots

All people and lessons shown are fictional demo data. The hours and student counts on tutor cards are placeholders.

| Find a tutor | Book a lesson |
| --- | --- |
| ![Tutor search with filters](docs/screenshots/web/teacher-search.png) | ![Booking form with free time slots and price](docs/screenshots/web/booking.png) |
| **Chat** | **Sign in with a password or QR code** |
| ![Conversation between a student and a tutor](docs/screenshots/web/chat.png) | ![Sign-in page with a QR code](docs/screenshots/web/sign-in.png) |
| **Confirmed lesson awaiting payment** | **Settings** |
| ![Weekly schedule with one lesson awaiting payment and one paid lesson](docs/screenshots/web/lessons-payment.png) | ![Theme, language and currency settings](docs/screenshots/web/settings.png) |
| **Schedule, dark theme** | **Tutor profile** |
| ![Schedule page in the dark theme](docs/screenshots/web/schedule-dark.png) | ![Tutor profile page](docs/screenshots/web/teacher-profile.png) |

### Mobile

<p>
  <img src="docs/screenshots/mobile/sign-in.png" width="180" alt="Mobile sign-in screen">
  <img src="docs/screenshots/mobile/home.png" width="180" alt="Mobile home screen with profile summary">
  <img src="docs/screenshots/mobile/messages.png" width="180" alt="List of conversations on mobile">
  <img src="docs/screenshots/mobile/chat.png" width="180" alt="Conversation with a tutor on mobile">
  <img src="docs/screenshots/mobile/qr-sign-in.png" width="180" alt="Confirmation of a QR code sign-in on mobile">
</p>

## How it fits together

```mermaid
flowchart LR
    web["Web app<br/>React + TypeScript"]
    mobile["Mobile app<br/>Flutter"]
    api["TutorFlow API<br/>ASP.NET Core"]
    db[("MariaDB")]
    mq["RabbitMQ"]
    ext["Stripe, Google Meet,<br/>Firebase, SMTP"]

    web -->|"REST + SignalR"| api
    mobile -->|"REST + SignalR"| api
    api --> db
    api <--> mq
    api <--> ext
```

## Tech stack

| Area | Technologies |
| --- | --- |
| Backend | .NET 10, ASP.NET Core, SignalR, Entity Framework Core, FluentValidation, Serilog |
| Web | React 19, TypeScript, Vite, Tailwind CSS, daisyUI, i18next |
| Mobile | Flutter, go_router, Dio, Firebase Cloud Messaging |
| Data and messaging | MariaDB, RabbitMQ, in-process hybrid cache |
| Integrations | Stripe Checkout and Invoicing, Google Meet API with OAuth 2.0, SMTP |
| Quality and delivery | Automated unit and integration tests, Docker, GitHub Actions for pull request and issue workflow |

## Read more

- [Architecture](docs/architecture.md): system context, containers, backend layers and clients
- [Decision flows](docs/flows.md): booking, payment deadline, refunds, webhooks and QR sign-in
- [Technology decisions](docs/decisions.md): what I chose, the alternatives and the costs
- [Data model](docs/data-model.md): simplified entity relationships

## Current scope

- Payments run in Stripe's sandbox. No real money moves through the system.
- Booking and payment are on the web. The mobile app covers chat, notifications, profile, settings and QR sign-in approval.
- There is no separate administrator interface.

## Author

Richard Neuvald · Computer Science BSc, University of Pannonia · [GitHub](https://github.com/richardneuvald)

© 2026 Richard Neuvald. All rights reserved. See [LICENSE](LICENSE).
