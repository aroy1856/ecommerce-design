# Payment Service — Service Architecture

## Overview

Handles Stripe PaymentIntent creation, Stripe webhook processing, refund initiation, and payment record management. The service owns the Stripe API integration, validates Stripe webhook signatures, and drives the payment half of the checkout saga by publishing `payment.captured` and `payment.failed` events.

- **Port**: 8086
- **Module**: `payment-service`
- **Database**: `payment_db` (PostgreSQL)
- **Main class**: `com.ecommerce.payment.PaymentServiceApplication`

---

## Responsibilities

| Concern | Detail |
|---------|--------|
| PaymentIntent creation | Verify order is PENDING, create Stripe PaymentIntent, return `clientSecret` to frontend |
| Webhook processing | Receive Stripe events, validate `Stripe-Signature`, record payment outcome |
| Refund | Initiate Stripe refund; track refund record |
| Saga events | Publish `payment.captured` / `payment.failed` for downstream services |
| Idempotency | Stripe webhook events are idempotent — Stripe delivers with at-least-once guarantee |

---

## Module Structure

```
payment-service/src/main/java/com/ecommerce/payment/
├── PaymentServiceApplication.java
├── config/
│   ├── SecurityConfig.java
│   ├── KafkaConfig.java
│   ├── StripeConfig.java                  # Stripe.apiKey init from env
│   ├── WebClientConfig.java               # WebClient for order-service
│   ├── Resilience4jConfig.java
│   └── OpenAPIConfig.java
├── controller/
│   ├── PaymentController.java             # /api/v1/payments/**
│   └── WebhookController.java            # POST /api/v1/payments/webhook (public)
├── service/impl/
│   ├── PaymentServiceImpl.java
│   └── StripeWebhookServiceImpl.java     # Webhook event dispatch
├── client/
│   └── OrderServiceClient.java           # Verify order is PENDING
├── repository/
│   ├── PaymentRepository.java
│   ├── RefundRepository.java
│   └── OutboxEventRepository.java
├── domain/
│   ├── Payment.java
│   ├── PaymentStatus.java                 # PENDING | CAPTURED | FAILED | REFUNDED
│   ├── Refund.java
│   ├── RefundStatus.java                  # PENDING | SUCCEEDED | FAILED
│   └── OutboxEvent.java
├── dto/
│   ├── request/
│   │   ├── CreatePaymentIntentRequest.java  # { orderId }
│   │   └── RefundRequest.java              # { reason, amount (optional partial) }
│   └── response/
│       ├── PaymentIntentResponse.java       # { clientSecret, paymentIntentId }
│       └── PaymentResponse.java
├── mapper/
│   └── PaymentMapper.java
├── exception/
│   ├── GlobalExceptionHandler.java
│   ├── PaymentNotFoundException.java
│   ├── InvalidStripeSignatureException.java
│   └── OrderNotPendingException.java
├── outbox/
│   └── OutboxPoller.java
└── security/
    └── JwtClaimsExtractor.java
```

---

## API Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/v1/payments/intent` | CUSTOMER | Create Stripe PaymentIntent for an order |
| POST | `/api/v1/payments/webhook` | Public (Stripe-Signature) | Receive Stripe webhook events |
| GET | `/api/v1/payments/{orderId}` | CUSTOMER | Get payment status for own order |
| POST | `/api/v1/admin/payments/{orderId}/refund` | ADMIN | Initiate full or partial refund |
| GET | `/api/v1/admin/payments` | ADMIN | Paginated payment list with filters |

**Note**: The webhook path must bypass the API Gateway's JWT filter. Payment-service validates `Stripe-Signature` instead.

---

## Domain Model

### `payments`

```sql
CREATE TABLE payments (
    id                        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id                  UUID UNIQUE NOT NULL,
    stripe_payment_intent_id  VARCHAR(255) UNIQUE NOT NULL,
    status                    VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    amount                    DECIMAL(10,2) NOT NULL,
    currency                  VARCHAR(3) NOT NULL DEFAULT 'USD',
    stripe_customer_id        VARCHAR(255),
    failure_code              VARCHAR(100),
    failure_message           TEXT,
    created_at                TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at                TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_payments_order      ON payments(order_id);
CREATE INDEX idx_payments_intent_id  ON payments(stripe_payment_intent_id);
```

### `refunds`

```sql
CREATE TABLE refunds (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_id       UUID NOT NULL REFERENCES payments(id),
    stripe_refund_id VARCHAR(255),
    amount           DECIMAL(10,2) NOT NULL,
    reason           VARCHAR(100),
    status           VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_refunds_payment ON refunds(payment_id);
```

### `outbox_events`

```sql
CREATE TABLE outbox_events (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    topic        VARCHAR(100) NOT NULL,
    payload      JSONB NOT NULL,
    published_at TIMESTAMPTZ,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## PaymentIntent Creation Flow

```
POST /api/v1/payments/intent { orderId }
X-User-Id: {userId}
  │
  ├─ 1. OrderServiceClient.verifyOrder(orderId, userId)
  │         ├─ Returns { orderId, status, amount }
  │         └─ If status != PENDING → 409 OrderNotPendingException
  │         (NOTE: PENDING guarantees stock is reserved — order creation
  │          fails with 409 if sync inventory reservation fails)
  │
  ├─ 2. Check: payment row already exists for orderId?
  │         └─ YES (idempotent retry) → return existing clientSecret
  │
  ├─ 3. Stripe API: PaymentIntent.create({
  │         amount: order.amount * 100,  // Stripe uses cents
  │         currency: "usd",
  │         metadata: { orderId }
  │     })
  │
  ├─ 4. @Transactional:
  │       Save Payment(orderId, stripePaymentIntentId, status=PENDING, amount)
  │
  └─ 5. Return { clientSecret, paymentIntentId }
```

The frontend uses `clientSecret` with Stripe Elements to confirm payment client-side.

---

## Stripe Webhook Processing

### Security — Signature Validation

```java
@PostMapping("/api/v1/payments/webhook")
public ResponseEntity<Void> handleWebhook(
    @RequestBody byte[] payload,              // raw bytes — not parsed
    @RequestHeader("Stripe-Signature") String sig
) {
    Event event = Webhook.constructEvent(payload, sig, stripeWebhookSecret);
    // constructEvent throws SignatureVerificationException on invalid sig
    webhookService.dispatch(event);
    return ResponseEntity.ok().build();
}
```

`@RequestBody byte[]` (not `String` or DTO) is mandatory — Stripe's signature is computed over the raw bytes. Any intermediate deserialization will break the signature check.

### Webhook Event Dispatch

| Stripe event type | Action |
|-------------------|--------|
| `payment_intent.succeeded` | Update Payment(CAPTURED), save OutboxEvent(`payment.captured`) |
| `payment_intent.payment_failed` | Update Payment(FAILED), save OutboxEvent(`payment.failed`) |
| `charge.refunded` | Update Refund(SUCCEEDED) |
| `charge.refund.updated` (failed) | Update Refund(FAILED) |

All webhook handling is idempotent — Stripe may deliver the same event multiple times. `payments.stripe_payment_intent_id` is UNIQUE; duplicate events are no-ops.

---

## Refund Flow

```
POST /admin/payments/{orderId}/refund { reason, amount? }
  │
  ├─ 1. Load Payment by orderId; verify status = CAPTURED
  │
  ├─ 2. Stripe API: Refund.create({
  │         payment_intent: payment.stripePaymentIntentId,
  │         amount: request.amount ?? full amount
  │     })
  │
  └─ 3. @Transactional:
           Save Refund(paymentId, stripeRefundId, amount, status=PENDING)
           // Final status updated via charge.refunded webhook
```

---

## Event Publishing

| Topic | Trigger | Payload | Partition Key |
|-------|---------|---------|--------------|
| `payment.captured` | Stripe `payment_intent.succeeded` webhook | `{ orderId, userId, amount, currency, stripePaymentIntentId }` | `orderId` |
| `payment.failed` | Stripe `payment_intent.payment_failed` webhook | `{ orderId, userId, failureCode, failureMessage }` | `orderId` |

Both events are saved to `outbox_events` in the same transaction as the `Payment` row update, then published by `OutboxPoller`.

---

## Inter-Service Clients

### `OrderServiceClient`

```java
GET http://order.internal:8085/internal/orders/{orderId}/verify
```

Returns `{ orderId, status, amount, userId }`. Used to:
1. Confirm order is PENDING before creating PaymentIntent
2. Confirm the requesting user owns the order

Circuit breaker `order-client`:
- `slidingWindowSize`: 10
- `failureRateThreshold`: 50 %
- `waitDurationInOpenState`: 15 s
- If circuit is open → 503 (do not create orphaned PaymentIntents)

---

## Stripe Configuration

```yaml
stripe:
  api-key: ${STRIPE_SECRET_KEY}
  webhook-secret: ${STRIPE_WEBHOOK_SECRET}
```

`StripeConfig` calls `Stripe.apiKey = stripeApiKey` at bean initialization. The Stripe Java SDK is not a Spring bean — it uses a static global configuration.

### Test vs. Live Keys

- `pk_test_*` / `sk_test_*` in dev and staging
- `pk_live_*` / `sk_live_*` in prod (separate Secrets Manager secret)
- Webhook secrets differ per environment (Stripe generates per endpoint)

---

## PCI Compliance Notes

- Payment-service never receives raw card data. Stripe.js / Stripe Elements tokenizes card data entirely on the client → Stripe servers. The backend only handles PaymentIntent IDs and client secrets.
- `clientSecret` should be transmitted over HTTPS only and never logged.
- `STRIPE_SECRET_KEY` must only be in Secrets Manager; never in application.yml or code.

---

## Flyway Migrations

```
V1__baseline.sql
V2__payments.sql       -- payments, refunds
V3__outbox.sql         -- outbox_events
```

---

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | `jdbc:postgresql://localhost:5432/payment_db` |
| `DATABASE_USERNAME` / `DATABASE_PASSWORD` | DB credentials |
| `KAFKA_BROKERS` | Kafka bootstrap servers |
| `STRIPE_SECRET_KEY` | Stripe server-side API key |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook endpoint signing secret |
| `ORDER_SERVICE_URL` | `http://order.internal:8085` |

---

## Health & Observability

- `GET /actuator/health/readiness` — checks PostgreSQL
- Key metrics: PaymentIntent creation rate, webhook processing rate, capture success rate, refund rate, Stripe API error rate
- Alert: Stripe API error rate > 5 % over 5 min (may indicate key rotation or Stripe incident)
- Sensitive data in logs: `clientSecret` must never be logged; `failure_message` may be logged at DEBUG only
