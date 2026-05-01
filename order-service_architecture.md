# Order Service — Service Architecture

## Overview

Manages the full order lifecycle from creation through delivery. Creates orders by fetching cart contents and snapshotting product data, drives the `OrderStatus` state machine, publishes saga events to Kafka, and runs a scheduled job to cancel abandoned PENDING orders.

- **Port**: 8085
- **Module**: `order-service`
- **Database**: `order_db` (PostgreSQL)
- **Main class**: `com.ecommerce.order.OrderServiceApplication`

---

## Responsibilities

| Concern | Detail |
|---------|--------|
| Order creation | Fetch cart, snapshot prices, **reserve stock synchronously**, create Order(PENDING) |
| Status machine | Enforce `PENDING → PAID → PROCESSING → SHIPPED → DELIVERED \| CANCELLED` |
| Saga participation | Publish `order.created`, `order.cancelled`; consume `payment.captured`, `payment.failed` |
| Abandoned orders | ShedLock-guarded scheduled job cancels PENDING orders > 30 min with no captured payment |
| Cart clearing | Cart is cleared only after `payment.captured` is consumed (not at order creation) |
| Order history | Paginated list by user; detail with line items |
| Internal verification | Expose `GET /internal/orders/{id}/verify` for payment-service to confirm order is PENDING |
| Idempotency | `Idempotency-Key` header on `POST /orders` prevents duplicate order creation on retries |

---

## Module Structure

```
order-service/src/main/java/com/ecommerce/order/
├── OrderServiceApplication.java
├── config/
│   ├── SecurityConfig.java
│   ├── KafkaConfig.java
│   ├── WebClientConfig.java              # WebClient for cart + product clients
│   ├── Resilience4jConfig.java
│   └── OpenAPIConfig.java
├── controller/
│   ├── OrderController.java              # /api/v1/orders/**
│   └── InternalOrderController.java     # /internal/orders/** (no gateway exposure)
├── service/impl/
│   └── OrderServiceImpl.java
├── statemachine/
│   └── OrderStatusTransition.java       # Valid transition map + guard method
├── consumer/
│   ├── PaymentCapturedConsumer.java      # payment.captured → PAID + clear cart
│   └── PaymentFailedConsumer.java        # payment.failed → CANCELLED
├── scheduler/
│   └── AbandonedOrderCleanupJob.java     # @Scheduled + ShedLock — cancel stale PENDING orders
├── client/
│   ├── CartServiceClient.java            # Fetch cart + clear cart (on payment.captured)
│   ├── ProductServiceClient.java         # Snapshot product name + price
│   └── InventoryServiceClient.java       # Reserve stock synchronously at order creation
├── repository/
│   ├── OrderRepository.java
│   ├── OrderItemRepository.java
│   └── OutboxEventRepository.java
├── domain/
│   ├── Order.java
│   ├── OrderItem.java
│   ├── OrderStatus.java                  # Enum
│   └── OutboxEvent.java
├── dto/
│   ├── request/
│   │   ├── CreateOrderRequest.java       # { shippingAddress }
│   │   └── UpdateOrderStatusRequest.java # ADMIN only
│   └── response/
│       ├── OrderResponse.java
│       ├── OrderSummaryResponse.java
│       ├── OrderItemResponse.java
│       └── OrderVerifyResponse.java      # { orderId, status, amount } for payment-service
├── mapper/
│   └── OrderMapper.java
├── exception/
│   ├── GlobalExceptionHandler.java
│   ├── OrderNotFoundException.java
│   ├── InvalidStatusTransitionException.java
│   └── CartEmptyException.java
├── outbox/
│   └── OutboxPoller.java
└── security/
    └── JwtClaimsExtractor.java
```

---

## API Endpoints

### Customer-facing

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/v1/orders` | CUSTOMER | Paginated order history (own orders) |
| POST | `/api/v1/orders` | CUSTOMER | Create order from cart |
| GET | `/api/v1/orders/{id}` | CUSTOMER | Order detail with line items |

### Admin

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/v1/admin/orders` | ADMIN | All orders with filters (status, date, userId) |
| PATCH | `/api/v1/admin/orders/{id}/status` | ADMIN | Manual status transition (PROCESSING→SHIPPED→DELIVERED) |

### Internal (not exposed via gateway)

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/internal/orders/{id}/verify` | Service header | Payment-service verifies order is PENDING |

---

## Domain Model

### `orders`

```sql
CREATE TABLE orders (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id          UUID NOT NULL,
    status           VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    subtotal         DECIMAL(10,2) NOT NULL,
    discount_amount  DECIMAL(10,2) NOT NULL DEFAULT 0.00,
    total_amount     DECIMAL(10,2) NOT NULL,
    shipping_address JSONB NOT NULL,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_orders_user_created ON orders(user_id, created_at DESC);
CREATE INDEX idx_orders_status       ON orders(status);
CREATE INDEX idx_orders_created_at   ON orders(created_at);  -- for cleanup job
```

`discount_amount` captures coupon discount applied at order creation time.  
`shipping_address` is a JSONB snapshot (`{ street, city, state, postalCode, country }`).

### `order_items`

```sql
CREATE TABLE order_items (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id     UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    variant_id   UUID NOT NULL,
    product_id   UUID NOT NULL,             -- stored for verified-purchase lookups by review-service
    product_name VARCHAR(255) NOT NULL,   -- snapshot at creation time
    sku          VARCHAR(100) NOT NULL,   -- snapshot at creation time
    quantity     INT NOT NULL CHECK (quantity > 0),
    unit_price   DECIMAL(10,2) NOT NULL
);

CREATE INDEX idx_order_items_order ON order_items(order_id);
CREATE INDEX idx_order_items_product ON order_items(product_id);  -- for verified-purchase lookups
```

`product_name` and `sku` are immutable snapshots — they must not be updated even if the product changes later. `product_id` is stored alongside `variant_id` to support verified-purchase lookups from review-service without requiring a cross-service join.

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

## Order Status State Machine

```
                    ┌──────────┐
       POST /orders │  PENDING │ ◄── order created, awaiting inventory + payment
                    └────┬─────┘
                         │  payment.captured consumed
                    ┌────▼─────┐
                    │   PAID   │ ◄── payment confirmed
                    └────┬─────┘
                         │  admin PATCH /status
                    ┌────▼──────────┐
                    │  PROCESSING   │ ◄── being fulfilled
                    └────┬──────────┘
                         │  admin PATCH /status
                    ┌────▼─────┐
                    │ SHIPPED  │ ◄── dispatched
                    └────┬─────┘
                         │  admin PATCH /status
                    ┌────▼──────────┐
                    │  DELIVERED    │ (terminal)
                    └───────────────┘

PENDING → CANCELLED  (terminal) via:
  - inventory.reservation_failed event
  - payment.failed event
  - AbandonedOrderCleanupJob (> 30 min PENDING)
  - Admin manual cancel
```

`OrderStatusTransition.validate(from, to)` throws `InvalidStatusTransitionException` on illegal moves.

---

## Order Creation Flow

```
POST /api/v1/orders { shippingAddress }
Header: Idempotency-Key: {client-generated-UUID}
  │
  ├─ 0. Check Idempotency-Key:
  │         └─ Hash exists in idempotency_keys? → return cached response
  │
  ├─ 1. CartServiceClient.getCart(userId)
  │         └─ 404 → CartEmptyException
  │
  ├─ 2. For each cart item: ProductServiceClient.getVariant(variantId)
  │         └─ Build OrderItem list with product_id + product_name + sku snapshots
  │
  ├─ 3. InventoryServiceClient.reserve(orderId, items)
  │         └─ 409 Conflict if insufficient stock → propagated to client
  │
  ├─ 4. ProductServiceClient.claimCoupon(couponCode) if coupon applied
  │         └─ Atomic increment of current_uses; 409 if exhausted
  │
  ├─ 5. Calculate subtotal, apply coupon discount → total_amount
  │
  ├─ 6. @Transactional:
  │       ├─ Save Order(PENDING) + OrderItem rows (with product_id)
  │       ├─ Save OutboxEvent(topic='order.created', key=orderId)
  │       └─ Save idempotency_keys row (hash + response body)
  │
  └─ 7. Return 201 { orderId }
         (NOTE: cart is NOT cleared — cleared on payment.captured)
```

Steps 1–5 happen outside the transaction (read-only + stock reservation calls). Step 6 is the single atomic write. Cart clearing is deferred to `PaymentCapturedConsumer` to prevent data loss on payment failure or abandonment.

---

## Kafka Consumers

### `PaymentCapturedConsumer`

```
Consumes: payment.captured
Group:    order-payment-captured

  ├─ Check processed_events(eventId) — idempotent (catch DataIntegrityViolationException)
  ├─ Find order by orderId
  ├─ Transition PENDING → PAID (no-op if already PAID)
  ├─ Save OutboxEvent(topic='order.status.updated', key=orderId)
  ├─ CartServiceClient.clearCart(userId) — best-effort (cart cleared after payment, not before)
  └─ Commit
```

### `PaymentFailedConsumer`

```
Consumes: payment.failed
Group:    order-payment-failed

  ├─ Check processed_events(eventId) — idempotent
  ├─ Transition PENDING → CANCELLED
  └─ Save OutboxEvent(topic='order.cancelled', key=orderId, reason='PAYMENT_FAILED')
      (Cart is NOT cleared — customer can retry)
```

---

## Abandoned Order Cleanup (`AbandonedOrderCleanupJob`)

Runs every 5 minutes via `@Scheduled(fixedDelay = 300_000)`, guarded by ShedLock (only one instance executes across all ECS tasks).

```sql
SELECT id FROM orders
WHERE status = 'PENDING'
  AND created_at < NOW() - INTERVAL '30 minutes';
```

For each found order:
1. Transition → `CANCELLED` (via `OrderService.cancel()` — same state machine guard)
2. Save `OutboxEvent(topic='order.cancelled', reason='ABANDONED')`

The `inventory.reservation_failed` or `order.cancelled` event triggers inventory-service to release reservations.

---

## Event Publishing

| Topic | Trigger | Payload | Partition Key |
|-------|---------|---------|--------------|
| `order.created` | Order persisted in PENDING status | `{ orderId, userId, items: [{variantId, qty}], totalAmount }` | `orderId` |
| `order.status.updated` | Any status change (via admin or event consumer) | `{ orderId, userId, oldStatus, newStatus }` | `orderId` |
| `order.cancelled` | PENDING → CANCELLED by any path | `{ orderId, userId, reason: PAYMENT_FAILED \| ABANDONED \| ADMIN }` | `orderId` |

---

## Inter-Service Clients

### `CartServiceClient`

```java
GET    http://cart.internal:8084/api/v1/cart/checkout    // fetch cart
DELETE http://cart.internal:8084/api/v1/cart             // clear cart (called from PaymentCapturedConsumer)
```

Circuit breaker `cart-client`: 10-call window, 50% failure threshold, 10 s open wait.

### `ProductServiceClient`

```java
GET  http://product.internal:8082/api/v1/products/{productId}/variants/{variantId}
POST http://product.internal:8082/api/v1/coupons/{code}/claim  // atomic coupon use-count increment
```

Circuit breaker `product-client`: same settings. Snapshot data is critical — order creation fails (503) if product client is open.

### `InventoryServiceClient`

```java
POST http://inventory.internal:8083/api/v1/inventory/reserve  // { orderId, items: [{variantId, qty}] }
POST http://inventory.internal:8083/api/v1/inventory/release  // called by AbandonedOrderCleanupJob
```

Circuit breaker `inventory-client`: same settings. Stock reservation is critical — order creation fails (503) if inventory client is open.

---

## Flyway Migrations

```
V1__baseline.sql
V2__orders.sql         -- orders, order_items (with product_id column)
V3__outbox.sql         -- outbox_events
V4__idempotency.sql    -- idempotency_keys
```

---

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | `jdbc:postgresql://localhost:5432/order_db` |
| `DATABASE_USERNAME` / `DATABASE_PASSWORD` | DB credentials |
| `KAFKA_BROKERS` | Kafka bootstrap servers |
| `CART_SERVICE_URL` | `http://cart.internal:8084` |
| `PRODUCT_SERVICE_URL` | `http://product.internal:8082` |
| `INVENTORY_SERVICE_URL` | `http://inventory.internal:8083` |
| `ABANDONED_ORDER_TIMEOUT_MINUTES` | Default 30 |

---

## Health & Observability

- `GET /actuator/health/readiness` — checks PostgreSQL
- Key metrics: orders created/min, status transition counts by status, abandoned order cancellation rate, consumer lag (payment.captured, payment.failed)
- Distributed trace: `traceId` injected into `order.created` Kafka header for end-to-end saga visibility
