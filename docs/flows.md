# Decision flows

[Back to the overview](../README.md)

Time limits are configurable. The defaults are described below.

## 1. Requesting and accepting a lesson

A student must contact the tutor before booking. The price is fixed in the student's currency when the request is made.

```mermaid
flowchart TD
    start(["Student requests a lesson"]) --> contact{"Already in contact<br/>with the tutor?"}
    contact -->|No| r1["Rejected: message the tutor first"]
    contact -->|Yes| avail{"Within the tutor's<br/>available hours?"}
    avail -->|No| r2["Rejected: tutor unavailable"]
    avail -->|Yes| overlap{"Slot already taken<br/>or pending?"}
    overlap -->|Yes| r3["Rejected: time conflict"]
    overlap -->|No| pending["Pending<br/>price fixed"]
    pending --> decision{"Tutor's answer"}
    decision -->|Reject| canceled["Canceled<br/>student notified"]
    decision -->|Accept| started{"Has the lesson<br/>start time passed?"}
    started -->|Yes| r4["Cannot be accepted"]
    started -->|No| confirmed["Confirmed<br/>payment deadline set"]
```

## 2. Payment deadline

The deadline is 24 hours after acceptance or the start of the lesson, whichever comes first. A worker checks for overdue bookings every minute.

```mermaid
flowchart TD
    overdue(["Deadline passed, booking unpaid"]) --> attempt{"Payment attempt<br/>still pending?"}
    attempt -->|No| cancel["Cancel booking<br/>notify both sides"]
    attempt -->|Yes| state{"Stripe session state"}
    state -->|Complete| wait["Keep booking<br/>wait for the webhook"]
    state -->|Open| expire["Expire the session"]
    state -->|Expired| cancel
    state -->|Stripe unavailable| retry["Try again on the next run"]
    expire --> cancel
```

The *Complete* branch matters: a student may pay seconds before the deadline, before Stripe's confirmation arrives. The booking must not be canceled in that gap.

## 3. Cancellation and refund

By default, a student gets a full refund when canceling more than 24 hours before the lesson. A tutor's cancellation is always refunded.

```mermaid
flowchart TD
    cancel(["Participant cancels"]) --> paid{"Payment state"}
    paid -->|Paid| who{"Who canceled?"}
    paid -->|"Unpaid or pending"| close["Close any open checkout<br/>no refund needed"]
    who -->|Tutor| refund["Full refund through Stripe"]
    who -->|Student| cutoff{"Before the<br/>refund cutoff?"}
    cutoff -->|Yes| refund
    cutoff -->|No| none["No refund"]
    refund --> ok{"Stripe accepted?"}
    ok -->|No| active["Booking stays active<br/>cancellation can be retried"]
    ok -->|Yes| done["Booking canceled<br/>other participant notified"]
    close --> done
    none --> done
```

The refund happens before the status change, so a Stripe error cannot leave a canceled booking with a missing refund.

## 4. Stripe webhook

Stripe can deliver an event more than once. The event ID and the state change are saved in one transaction, so a repeated event has no second effect.

```mermaid
flowchart TD
    event(["Webhook received"]) --> sig{"Signature valid?"}
    sig -->|No| reject["Reject"]
    sig -->|Yes| seen{"Event already processed?"}
    seen -->|Yes| ack["Acknowledge, change nothing"]
    seen -->|No| type{"Event type"}
    type -->|"Checkout completed"| match{"Paid, and amount and<br/>currency match?"}
    type -->|"Checkout expired"| unpaid["Student can start a new payment"]
    type -->|"Invoice paid"| invoice["Make invoice available"]
    type -->|"Charge refunded"| refunded["Record refund"]
    type -->|"Dispute created"| dispute["Log for manual handling"]
    match -->|No| log["Log, do not mark as paid"]
    match -->|Yes| live{"Booking canceled<br/>in the meantime?"}
    live -->|Yes| auto["Refund automatically"]
    live -->|No| paid["Mark as paid<br/>notify both sides"]
```

## 5. QR sign-in

The browser gets a one-time session valid for two minutes. The QR code contains only the session ID. A separate secret stays in the browser, so a photo of the code is not enough to claim the session.

```mermaid
flowchart TD
    show(["Browser shows QR code"]) --> scan["Mobile app opens the code"]
    scan --> auth{"Signed in on<br/>the phone?"}
    auth -->|No| deny["Sign in on the phone first"]
    auth -->|Yes| valid{"Session unused<br/>and not expired?"}
    valid -->|No| fresh["Refused, a new code is needed"]
    valid -->|Yes| confirm["Session confirmed<br/>browser told over SignalR"]
    confirm --> secret{"Browser's secret<br/>matches?"}
    secret -->|No| deny2["Refused"]
    secret -->|Yes| signed["Browser signed in<br/>session deleted"]
```
