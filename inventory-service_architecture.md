# Inventory Service — Service Architecture

## Overview

Manages stock levels and per-order reservations. Provides a **synchronous REST endpoint** for order-service to reserve stock at order creation time. Participates in the checkout saga as a Kafka consumer (commits on `payment.captured`, releases on `payment.failed` / `order.cancelled`). Uses JPA optimistic locking (`@Version`) to prevent overselling under concurrent writes.

- **Port**: 8083
- **Module**: `inventory-service`
- **Database**: `inv_db` (PostgreSQL)
- **Main class**: `com.ecommerce.inventory.InventoryServiceApplication`

---

## Responsibilities

| Concern | Detail |
|---------|--------|
| Stock management | Set and query stock levels per variant |
| Reservation | Reserve quantity for a pending order (PENDING state) |
| Commit | Confirm reservation after payment capture (COMMITTED state) |
| Release | Free reservation on payment failure or order cancellation |
| Low-stock alerts | Publish `inventory.low` when stock falls below threshold |
| Stale-reservation cleanup | Scheduled job expires PENDING reservations past `expires_at` |

---

## Module Structure

```
inventory-service/src/main/java/com/ecommerce/inventory/
├── InventoryServiceApplication.java
├── config/
│   ├── SecurityConfig.java
│   ├── KafkaConfig.java
│   └── OpenAPIConfig.java
├── controller/
│   └── InventoryController.java          # /api/v1/inventory/** (admin + internal)
├── service/impl/
│   └── InventoryServiceImpl.java         # Core business logic
├── consumer/
│   ├── PaymentCapturedConsumer.java      # payment.captured → commit
│   ├── PaymentFailedConsumer.java        # payment.failed → release
│   └── OrderCancelledConsumer.java       # order.cancelled → release
├── scheduler/
│   ├── ReservationCleanupJob.java        # ShedLock-guarded: expire stale PENDING reservations
│   └── OldReservationPurgeJob.java       # ShedLock-guarded: purge COMMITTED/RELEASED > 7 days
├── repository/
│   ├── InventoryItemRepository.java
│   ├── StockReservationRepository.java
│   └── OutboxEventRepository.java
├── domain/
│   ├── InventoryItem.java                # @Entity with @Version
│   ├── StockReservation.java             # @Entity
│   ├── ReservationStatus.java            # PENDING | COMMITTED | RELEASED
│   └── OutboxEvent.java
├── dto/
│   ├── request/
│   │   ├── SetStockRequest.java
│   │   └── BulkSetStockRequest.java
│   └── response/
│       ├── StockLevelResponse.java
│       └── StockCheckResponse.java
├── mapper/
│   └── InventoryMapper.java
├── exception/
│   ├── GlobalExceptionHandler.java
│   ├── InsufficientStockException.java   # → 409 Conflict
│   └── InventoryItemNotFoundException.java
├── outbox/
│   └── OutboxPoller.java
└── security/
    └── JwtClaimsExtractor.java
```

---

## API Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/v1/inventory/{variantId}` | Public (cached) | Get current stock level |
| GET | `/api/v1/inventory/batch?variantIds=` | Public | Batch stock check |
| POST | `/api/v1/inventory/reserve` | Internal (mTLS) | Reserve stock for an order (called by order-service) |
| POST | `/api/v1/inventory/release` | Internal (mTLS) | Release reservation for an order (called by order-service cleanup) |
| PUT | `/api/v1/inventory/{variantId}` | ADMIN | Set stock level |
| POST | `/api/v1/inventory/bulk` | ADMIN | Bulk stock import |
| GET | `/api/v1/inventory/low-stock` | ADMIN | List variants below threshold |

---

## Domain Model

### `inventory_items`

```sql
CREATE TABLE inventory_items (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    variant_id UUID UNIQUE NOT NULL,
    quantity   INT NOT NULL DEFAULT 0 CHECK (quantity >= 0),
    reserved   INT NOT NULL DEFAULT 0 CHECK (reserved >= 0),
    version    INT NOT NULL DEFAULT 0,    -- @Version for optimistic locking
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_inventory_variant ON inventory_items(variant_id);
```

`available = quantity - reserved`. The `reserved` counter is a fast pre-check; the actual reservation record is in `stock_reservations`.

### `stock_reservations`

```sql
CREATE TABLE stock_reservations (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id   UUID NOT NULL,
    variant_id UUID NOT NULL,
    quantity   INT NOT NULL,
    status     VARCHAR(20) NOT NULL DEFAULT 'PENDING',  -- PENDING | COMMITTED | RELEASED
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ NOT NULL DEFAULT NOW() + INTERVAL '35 minutes'
);

CREATE INDEX idx_reservations_order     ON stock_reservations(order_id);
CREATE INDEX idx_reservations_variant   ON stock_reservations(variant_id, status);
CREATE INDEX idx_reservations_expires   ON stock_reservations(expires_at) WHERE status = 'PENDING';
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

## Reservation State Machine

```
             order.created
                  │
                  ▼
             [ PENDING ]   ◄── created by OrderCreatedConsumer
               /     \
  payment.captured  payment.failed / order.cancelled
              │               │
              ▼               ▼
         [COMMITTED]      [RELEASED]
```

State transitions are enforced in `InventoryServiceImpl`:
- **`PENDING → COMMITTED` (payment.captured):** Decrement `quantity -= qty` AND decrement `reserved -= qty`. Available (`quantity - reserved`) remains the same, but real stock is permanently decremented to reflect the sale.
- **`PENDING → RELEASED` (payment.failed / order.cancelled):** Decrement `reserved -= qty`. Available increases back to pre-reservation level. `quantity` is unchanged — no stock was sold.
- Only PENDING rows can transition; COMMITTED and RELEASED are terminal.

**Accounting trace example:**
```
Initial:      quantity=100, reserved=0,  available=100
After reserve: quantity=100, reserved=10, available=90
After commit:  quantity=90,  reserved=0,  available=90  (10 sold)
OR
After release: quantity=100, reserved=0,  available=100 (nothing sold)
```

---

## Optimistic Locking Strategy

`inventory_items.version` maps to `@Version` on the JPA entity. On a stock write:

```java
@Transactional
public void reserve(UUID variantId, int qty) {
    InventoryItem item = repo.findByVariantId(variantId)
        .orElseThrow(InventoryItemNotFoundException::new);

    int available = item.getQuantity() - item.getReserved();
    if (available < qty) {
        throw new InsufficientStockException(variantId, qty, available);
    }
    item.setReserved(item.getReserved() + qty);
    // @Version triggers OptimisticLockException on concurrent write
    repo.save(item);

    // Reservation row
    StockReservation res = new StockReservation(orderId, variantId, qty, PENDING);
    reservationRepo.save(res);
}
```

On `OptimisticLockException`, Spring's `@Retryable` (3 attempts, 50 ms exponential backoff) retries the transaction. After 3 failures, publishes `inventory.reservation_failed`.

---

## Kafka Consumers

Stock reservation is handled **synchronously** via REST (called by order-service during order creation). The following consumers handle post-payment lifecycle events:

### `PaymentCapturedConsumer`

```
Consumes: payment.captured
Group:    inventory-payment-captured

  ├─ Check processed_events(eventId) — idempotent (catch DataIntegrityViolationException)
  ├─ Find all PENDING stock_reservations WHERE order_id = event.orderId
  ├─ For each: quantity -= qty, reserved -= qty on inventory_items
  ├─ Transition reservations → COMMITTED
  └─ Publish inventory.low if any variant falls below LOW_STOCK_THRESHOLD

Idempotent: if rows already COMMITTED, no-op.
```

### `PaymentFailedConsumer`

```
Consumes: payment.failed
Group:    inventory-payment-failed

  ├─ Check processed_events(eventId) — idempotent (catch DataIntegrityViolationException)
  ├─ Find all PENDING stock_reservations WHERE order_id = event.orderId
  ├─ For each: reserved -= qty on inventory_items (quantity unchanged)
  ├─ Transition reservations → RELEASED
  └─ Publish inventory.low if any variant falls below LOW_STOCK_THRESHOLD
```

### `OrderCancelledConsumer`

```
Consumes: order.cancelled
Group:    inventory-order-cancelled

  └─ Same logic as PaymentFailedConsumer (release reservations, don't change quantity)
```

---

## Event Publishing

| Topic | Trigger | Payload | Partition Key |
|-------|---------|---------|--------------|
| `inventory.low` | Available stock < threshold after any release/commit | `{ variantId, sku, currentStock, threshold }` | `variantId` |

All published via `OutboxPoller` (2 s fixed delay) within the same DB transaction as the domain write.

---

## Scheduled Jobs

### `ReservationCleanupJob` (every 5 minutes, ShedLock-guarded)

```sql
-- Find expired PENDING reservations
SELECT * FROM stock_reservations
WHERE status = 'PENDING' AND expires_at < NOW();

-- For each: release inventory, transition → RELEASED
-- Publish order.cancelled-equivalent so order-service cancels the order
```

### `OldReservationPurgeJob` (daily at 02:00, ShedLock-guarded)

```sql
DELETE FROM stock_reservations
WHERE status IN ('COMMITTED', 'RELEASED')
  AND created_at < NOW() - INTERVAL '7 days';
```

---

## Caching

| Cache | Key | TTL | Notes |
|-------|-----|-----|-------|
| Stock level | `inv:{variantId}` | 2 min | `@CachePut` on every stock write — short TTL for freshness |

The 2-minute TTL means the cart's stock-availability check may show stale data briefly. This is acceptable; the hard constraint is enforced at reservation time within a transaction.

---

## Low-Stock Threshold

Configured per-service: `inventory.low-stock-threshold=10` (application.yml). Published as `inventory.low` when `available <= threshold` after any stock-reducing operation.

---

## Flyway Migrations

```
V1__baseline.sql
V2__inventory.sql       -- inventory_items, stock_reservations
V3__outbox.sql          -- outbox_events
```

---

## Inter-Service Dependencies

Inventory-service provides **synchronous REST endpoints** (`POST /reserve`, `POST /release`) for order-service to call during order creation and cleanup. It also receives asynchronous events (`payment.captured`, `payment.failed`, `order.cancelled`) for post-payment lifecycle management. Cart-service calls `GET /inventory/{variantId}` synchronously to check availability before adding to cart (read-only, cached).

---

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | `jdbc:postgresql://localhost:5432/inv_db` |
| `DATABASE_USERNAME` / `DATABASE_PASSWORD` | DB credentials |
| `REDIS_URL` | Cache backend |
| `KAFKA_BROKERS` | Kafka bootstrap servers |
| `LOW_STOCK_THRESHOLD` | Override default of 10 |

---

## Health & Observability

- `GET /actuator/health/readiness` — checks PostgreSQL + Redis
- Key metrics: reservation success/failure rate, `OptimisticLockException` retry rate, pending reservation count (lag indicator), cleanup job execution time
- Alert: pending reservation count > 500 (may indicate OrderCreatedConsumer lag)
