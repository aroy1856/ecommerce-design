# Notification Service — Service Architecture

## Overview

Pure event consumer — no REST API (except `/actuator`), no outgoing Kafka events, no Flyway schema migrations beyond an idempotency table. Listens to five Kafka topics and dispatches emails via SendGrid (and optionally push notifications via Firebase). Guarantees exactly-once delivery using a `processed_events` table.

- **Port**: 8088
- **Module**: `notification-service`
- **Database**: `notif_db` (PostgreSQL — idempotency table only)
- **Main class**: `com.ecommerce.notification.NotificationServiceApplication`

---

## Responsibilities

| Event | Action |
|-------|--------|
| `payment.captured` | Send order confirmation email to customer |
| `payment.failed` | Send payment failure alert to customer |
| `order.cancelled` | Send order cancellation email to customer |
| `order.status.updated` | Send status-change email (SHIPPED, DELIVERED) |
| `inventory.low` | Send low-stock admin alert to configured admin email |

---

## Module Structure

```
notification-service/src/main/java/com/ecommerce/notification/
├── NotificationServiceApplication.java
├── config/
│   ├── KafkaConfig.java
│   ├── SendGridConfig.java               # SendGrid API client bean
│   ├── FirebaseConfig.java               # Firebase Admin SDK (optional)
│   └── OpenAPIConfig.java
├── consumer/
│   ├── PaymentCapturedConsumer.java      # payment.captured → confirmation email
│   ├── PaymentFailedConsumer.java        # payment.failed → failure alert
│   ├── OrderCancelledConsumer.java       # order.cancelled → cancellation email
│   ├── OrderStatusUpdatedConsumer.java   # order.status.updated → status email
│   └── InventoryLowConsumer.java         # inventory.low → admin alert
├── service/
│   ├── EmailService.java                 # Interface
│   └── impl/
│       ├── SendGridEmailService.java
│       └── FirebasePushService.java      # Optional push notification
├── template/
│   ├── EmailTemplateService.java         # Builds HTML from Thymeleaf templates
│   └── templates/                        # Thymeleaf .html templates
│       ├── order-confirmation.html
│       ├── order-cancellation.html
│       ├── order-status-update.html
│       ├── payment-failed.html
│       └── inventory-low.html
├── repository/
│   └── ProcessedEventRepository.java
├── domain/
│   └── ProcessedEvent.java
└── exception/
    └── GlobalExceptionHandler.java
```

No `controller/`, `service/impl/` business logic, `mapper/`, or `dto/` packages beyond what's needed for email building.

---

## Domain Model

### `processed_events` (idempotency table)

```sql
CREATE TABLE processed_events (
    event_id     UUID PRIMARY KEY,
    topic        VARCHAR(100) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_processed_events_topic ON processed_events(topic, processed_at);
```

Before sending any notification, the consumer checks this table. If `event_id` already exists, the message is acknowledged and skipped. This prevents duplicate emails on Kafka at-least-once redelivery.

---

## Idempotency Pattern (every consumer)

```java
@KafkaListener(topics = "payment.captured", groupId = "notification-payment-captured")
@Transactional
public void onPaymentCaptured(PaymentCapturedEvent event) {
    if (processedEventRepo.existsById(event.eventId())) {
        return;   // already handled — skip
    }

    // 1. Resolve user email (strategy TBD — see note below)
    // 2. Build email content
    // 3. Call SendGrid API (with idempotency key = event.eventId())

    try {
        processedEventRepo.save(new ProcessedEvent(event.eventId(), "payment.captured"));
    } catch (DataIntegrityViolationException e) {
        // Another instance processed this event concurrently — safe to ignore.
        // The PRIMARY KEY constraint on event_id catches the TOCTOU race
        // between existsById() and save() during Kafka consumer group rebalances.
        return;
    }
}
```

The `processedEventRepo.save()` and the email send are NOT in the same DB transaction as each other (SendGrid is external). The safe order is: send email first, then save `ProcessedEvent`. If the DB save fails after email is sent, the consumer will retry and SendGrid will receive a duplicate API call — SendGrid's own idempotency key is set to `event.eventId()` to handle this.

**TOCTOU guard:** The `try/catch DataIntegrityViolationException` on the `save()` call catches the race condition where two consumer instances both pass `existsById()` before either commits. The `PRIMARY KEY` constraint on `event_id` guarantees exactly-once processing even under concurrent rebalances.

**Email resolution (TBD):** Whether event payloads include `userEmail` directly or notification-service resolves `userId → email` via a REST call to auth-service is a design decision deferred to implementation. Both approaches will be prototyped; the chosen strategy will be documented here.

---

## Kafka Consumers

### `PaymentCapturedConsumer`

```
Topic:  payment.captured
Group:  notification-payment-captured

Payload: { orderId, userId, amount, currency }

Actions:
  ├─ Idempotency check
  ├─ Fetch user email (from event payload — must include email)
  ├─ Render order-confirmation.html template
  │     { orderId, amount, currency, orderUrl }
  └─ SendGrid: send transactional email to user
```

### `PaymentFailedConsumer`

```
Topic:  payment.failed
Group:  notification-payment-failed

Payload: { orderId, userId, userEmail, failureCode, failureMessage }

Actions:
  ├─ Idempotency check
  ├─ Render payment-failed.html
  │     { orderId, reason: mapped from failureCode }
  └─ Send to user email
```

### `OrderCancelledConsumer`

```
Topic:  order.cancelled
Group:  notification-order-cancelled

Payload: { orderId, userId, userEmail, reason: PAYMENT_FAILED | OUT_OF_STOCK | ABANDONED | ADMIN }

Actions:
  ├─ Idempotency check
  ├─ Render order-cancellation.html
  │     { orderId, reason (human-readable), supportUrl }
  └─ Send to user email
```

### `OrderStatusUpdatedConsumer`

```
Topic:  order.status.updated
Group:  notification-order-status

Payload: { orderId, userId, userEmail, oldStatus, newStatus }

Actions:
  ├─ Idempotency check
  ├─ Only send email for: newStatus IN (SHIPPED, DELIVERED)
  │     (PAID and PROCESSING transitions do not trigger customer email)
  ├─ Render order-status-update.html
  │     { orderId, status, trackingInfo (if SHIPPED) }
  └─ Send to user email
```

### `InventoryLowConsumer`

```
Topic:  inventory.low
Group:  notification-inventory-low

Payload: { variantId, sku, currentStock, threshold }

Actions:
  ├─ Idempotency check (use variantId + date as composite key to avoid daily spam)
  ├─ Render inventory-low.html
  │     { sku, currentStock, threshold, adminInventoryUrl }
  └─ Send to configured ADMIN_ALERT_EMAIL address (not a user email)
```

---

## Email Template System

Thymeleaf templates in `src/main/resources/templates/`. Each template receives a `Map<String, Object>` context from `EmailTemplateService.render(templateName, context)`.

Templates are designed to be:
- Mobile-responsive (inline CSS via mjml or table-based HTML)
- Plain-text fallback provided for every HTML email
- Branded with logo URL from `CDN_BASE_URL` environment variable

---

## SendGrid Integration

```java
@Service
public class SendGridEmailService implements EmailService {

    private final SendGrid sendGridClient;

    public void sendEmail(String to, String subject, String htmlBody, String textBody) {
        Email from = new Email(fromAddress, fromName);
        Content html = new Content("text/html", htmlBody);
        Content text = new Content("text/plain", textBody);
        Mail mail = new Mail(from, subject, new Email(to), html);
        mail.addContent(text);
        mail.setMailSettings(/* sandbox mode in non-prod */);

        Request request = new Request();
        request.setMethod(Method.POST);
        request.setEndpoint("mail/send");
        request.setBody(mail.build());

        Response response = sendGridClient.api(request);
        if (response.getStatusCode() >= 400) {
            throw new EmailDeliveryException(response.getStatusCode(), response.getBody());
        }
    }
}
```

On `EmailDeliveryException`, the `@KafkaListener` method does not commit offset — Kafka retries the message up to `max.poll.records` times before routing to the DLQ topic `<topic>.dlq`.

---

## Dead Letter Queue

Each consumer topic has a corresponding DLQ: `payment.captured.dlq`, `payment.failed.dlq`, etc.

A separate `DlqMonitoringJob` (`@Scheduled`, every 10 min) reads from DLQ topics and fires a Slack/PagerDuty alert if DLQ depth > 0. Failed DLQ messages require manual investigation.

---

## Kafka Consumer Group IDs

All consumer group IDs are distinct from those in other services to ensure notification-service gets its own offset position per topic:

```
notification-payment-captured
notification-payment-failed
notification-order-cancelled
notification-order-status
notification-inventory-low
```

---

## No-REST Guarantee

Notification-service exposes **no REST endpoints** to the API Gateway. There are no routes in the gateway routing table pointing to `:8088`. Only `/actuator/health/**` is accessible via the internal management port.

---

## Flyway Migrations

```
V1__baseline.sql
V2__idempotency.sql    -- processed_events
```

---

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | `jdbc:postgresql://localhost:5432/notif_db` |
| `DATABASE_USERNAME` / `DATABASE_PASSWORD` | DB credentials |
| `KAFKA_BROKERS` | Kafka bootstrap servers |
| `SENDGRID_API_KEY` | SendGrid API key |
| `EMAIL_FROM_ADDRESS` | Sender address (e.g. `noreply@ecommerce.com`) |
| `EMAIL_FROM_NAME` | Sender display name |
| `ADMIN_ALERT_EMAIL` | Email for inventory low-stock alerts |
| `CDN_BASE_URL` | Base URL for logo/image URLs in templates |
| `FRONTEND_BASE_URL` | For order detail links in emails |
| `FIREBASE_SERVICE_ACCOUNT_JSON` | Firebase Admin SDK credentials (optional) |
| `SENDGRID_SANDBOX_MODE` | `true` in local/staging (prevents actual sends) |

---

## Health & Observability

- `GET /actuator/health/readiness` — checks PostgreSQL and Kafka consumer group connectivity
- Key metrics: emails sent per topic per minute, DLQ depth per topic, consumer lag per group, idempotency skip rate (high skip rate = Kafka redelivery storm)
- Alert: consumer lag > 1 000 messages on any topic (notification backlog — users not receiving emails)
- Alert: DLQ depth > 0 on any notification topic
