# Review Service — Service Architecture

## Overview

Manages product ratings and customer reviews with a moderation workflow. Enforces a verified-purchase gate by calling order-service to confirm the reviewer has a delivered order containing the reviewed product. Publishes `review.created` events so product-service can recalculate aggregate ratings.

- **Port**: 8087
- **Module**: `review-service`
- **Database**: `review_db` (PostgreSQL)
- **Main class**: `com.ecommerce.review.ReviewServiceApplication`

---

## Responsibilities

| Concern | Detail |
|---------|--------|
| Review submission | Accept review from CUSTOMER; validate product exists |
| Verified purchase gate | Call order-service to confirm DELIVERED order with the variant |
| Moderation | ADMIN can APPROVE or REJECT reviews; only APPROVED reviews are public |
| Rating events | Publish `review.created` after moderation APPROVE for product-service rollup |
| Public read | Return paginated, APPROVED reviews per product |
| Own review management | Customer can read/update/delete own PENDING or APPROVED review |

---

## Module Structure

```
review-service/src/main/java/com/ecommerce/review/
├── ReviewServiceApplication.java
├── config/
│   ├── SecurityConfig.java
│   ├── KafkaConfig.java
│   ├── WebClientConfig.java               # WebClient for order-service client
│   ├── Resilience4jConfig.java
│   └── OpenAPIConfig.java
├── controller/
│   ├── ReviewController.java              # /api/v1/reviews/**
│   └── AdminReviewController.java        # /api/v1/admin/reviews/**
├── service/impl/
│   └── ReviewServiceImpl.java
├── client/
│   └── OrderServiceClient.java           # Verify delivered order contains product
├── repository/
│   ├── ReviewRepository.java
│   └── OutboxEventRepository.java
├── domain/
│   ├── Review.java
│   ├── ReviewStatus.java                  # PENDING | APPROVED | REJECTED
│   └── OutboxEvent.java
├── dto/
│   ├── request/
│   │   ├── CreateReviewRequest.java
│   │   ├── UpdateReviewRequest.java
│   │   └── ModerationRequest.java         # { status: APPROVED | REJECTED, moderatorNote? }
│   └── response/
│       ├── ReviewResponse.java
│       └── ReviewSummaryResponse.java     # Rating distribution per product
├── mapper/
│   └── ReviewMapper.java
├── exception/
│   ├── GlobalExceptionHandler.java
│   ├── ReviewNotFoundException.java
│   ├── DuplicateReviewException.java      # One review per user per product
│   └── UnverifiedPurchaseException.java
├── outbox/
│   └── OutboxPoller.java
└── security/
    └── JwtClaimsExtractor.java
```

---

## API Endpoints

### Public

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/v1/reviews?productId=&page=&size=&sort=` | Public | Paginated APPROVED reviews for a product |
| GET | `/api/v1/reviews/summary/{productId}` | Public | Rating distribution (1–5 stars count) |

### Customer

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/v1/reviews` | CUSTOMER | Submit review (→ PENDING status) |
| GET | `/api/v1/reviews/mine` | CUSTOMER | Own reviews across all products |
| PUT | `/api/v1/reviews/{id}` | CUSTOMER | Update own PENDING review |
| DELETE | `/api/v1/reviews/{id}` | CUSTOMER | Delete own PENDING review |

### Admin

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/v1/admin/reviews?status=PENDING` | ADMIN | Reviews pending moderation |
| PATCH | `/api/v1/admin/reviews/{id}/moderate` | ADMIN | APPROVE or REJECT review |

---

## Domain Model

### `reviews`

```sql
CREATE TABLE reviews (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id        UUID NOT NULL,
    user_id           UUID NOT NULL,
    order_id          UUID,                -- set when verified_purchase = TRUE
    rating            SMALLINT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    title             VARCHAR(200),
    body              TEXT,
    status            VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    verified_purchase BOOLEAN NOT NULL DEFAULT FALSE,
    moderator_note    TEXT,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, product_id)            -- one review per user per product
);

CREATE INDEX idx_reviews_product_status ON reviews(product_id, status);
CREATE INDEX idx_reviews_user           ON reviews(user_id);
CREATE INDEX idx_reviews_status         ON reviews(status);  -- moderation queue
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

## Review Submission Flow

```
POST /api/v1/reviews { productId, rating, title, body }
X-User-Id: {userId}
  │
  ├─ 1. Check UNIQUE(user_id, product_id) — duplicate → 409
  │
  ├─ 2. OrderServiceClient.findDeliveredOrderWithProduct(userId, productId)
  │         ├─ Returns { orderId } if found
  │         └─ Not found → set verified_purchase=FALSE, order_id=NULL
  │            (reviews allowed without purchase; just marked unverified)
  │
  ├─ 3. @Transactional:
  │       Save Review(status=PENDING, verified_purchase, order_id)
  │
  └─ 4. Return 201 { reviewId, status: 'PENDING' }
```

Reviews enter `PENDING` state regardless of verified purchase. Only ADMIN moderators transition them to `APPROVED` or `REJECTED`. This prevents spam from bypassing the queue.

---

## Moderation Flow

```
PATCH /admin/reviews/{id}/moderate { status: "APPROVED" }
  │
  ├─ Load review; verify current status is PENDING
  ├─ Transition → APPROVED (or REJECTED)
  │
  ├─ If APPROVED:
  │     @Transactional:
  │       Update review.status = APPROVED
  │       Save OutboxEvent(topic='review.created', payload={reviewId, productId, rating, userId})
  │
  └─ Return 200 updated review
```

`review.created` is only published on APPROVE, not on submission. This ensures product-service only recalculates ratings from approved content.

---

## Verified Purchase Logic (`OrderServiceClient`)

```java
GET http://order.internal:8085/internal/orders/verify-purchase
    ?userId={userId}&productId={productId}
```

Order-service query (internal endpoint):
```sql
SELECT o.id FROM orders o
JOIN order_items oi ON oi.order_id = o.id
WHERE o.user_id = :userId
  AND oi.product_id = :productId    -- product_id column added to order_items schema
  AND o.status = 'DELIVERED'
LIMIT 1;
```

If order-service returns 404 (no delivered order), `verified_purchase` is set to `false` — the review is still accepted. If the order-service call fails (circuit open), the review proceeds with `verified_purchase=false` (fail-open for UX; the gate is informational, not a hard block).

---

## Event Publishing

| Topic | Trigger | Payload |
|-------|---------|---------|
| `review.created` | ADMIN approves a review | `{ reviewId, productId, userId, rating, verifiedPurchase }` |

`product-service` consumes this event to update `products.average_rating` and `products.review_count`.

---

## Inter-Service Clients

### `OrderServiceClient`

```java
GET http://order.internal:8085/internal/orders/verify-purchase?userId=&productId=
```

Resilience4j circuit breaker `order-client`:
- Fail-open behaviour: on circuit open or timeout, `verified_purchase = false` (do not block review submission)
- Bulkhead: 15 concurrent calls
- Timeout: 3 s

---

## Rating Distribution Query

`GET /reviews/summary/{productId}` returns pre-computed distribution:

```sql
SELECT rating, COUNT(*) as count
FROM reviews
WHERE product_id = :productId AND status = 'APPROVED'
GROUP BY rating
ORDER BY rating;
```

This is intentionally not cached — it changes on each moderation action. If read volume becomes high, cache with 5-minute TTL and evict on moderation.

---

## Flyway Migrations

```
V1__baseline.sql
V2__reviews.sql        -- reviews table
V3__outbox.sql         -- outbox_events
```

---

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | `jdbc:postgresql://localhost:5432/review_db` |
| `DATABASE_USERNAME` / `DATABASE_PASSWORD` | DB credentials |
| `KAFKA_BROKERS` | Kafka bootstrap servers |
| `ORDER_SERVICE_URL` | `http://order.internal:8085` |

---

## Health & Observability

- `GET /actuator/health/readiness` — checks PostgreSQL
- Key metrics: review submission rate, moderation queue depth (PENDING count), approval/rejection ratio, verified purchase rate, `review.created` publish rate
- Alert: moderation queue > 100 PENDING reviews for > 24 h (backlog indicator)
