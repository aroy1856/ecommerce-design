# Cart Service — Service Architecture

## Overview

Manages guest and authenticated shopping carts stored entirely in Redis — no relational database, no JPA, no Flyway. Cart data is ephemeral and benefits from O(1) hash operations. Calls product-service and inventory-service synchronously (Resilience4j-wrapped WebClient) to validate items and snapshot prices. Supports coupon application via product-service REST.

- **Port**: 8084
- **Module**: `cart-service`
- **Primary store**: Redis (`redis-cart` dedicated cluster — `noeviction` policy, AOF persistence)
- **Main class**: `com.ecommerce.cart.CartServiceApplication`

---

## Responsibilities

| Concern | Detail |
|---------|--------|
| Add / update / remove items | Manage cart hash entries in Redis |
| Price snapshot | Call product-service to get current variant price at add-to-cart time |
| Stock pre-check | Call inventory-service to verify available > 0 before add |
| Guest → user merge | Merge `cart:{sessionId}` into `cart:{userId}` on login |
| Coupon application | Call product-service `/coupons/validate`; store discount in cart hash |
| Cart retrieval | Return enriched cart (prices re-validated via batch endpoint, total, coupon discount) |
| Fetch for order | Internal endpoint used by order-service to read cart at checkout |
| Cart clearing | Cart is cleared by order-service calling `DELETE /cart` after `payment.captured` — not during order creation |

---

## Module Structure

```
cart-service/src/main/java/com/ecommerce/cart/
├── CartServiceApplication.java
├── config/
│   ├── SecurityConfig.java
│   ├── RedisConfig.java                  # RedisTemplate<String, String> bean
│   ├── WebClientConfig.java              # WebClient builders for product + inventory
│   ├── Resilience4jConfig.java           # CircuitBreaker + Retry + Bulkhead per client
│   └── OpenAPIConfig.java
├── controller/
│   └── CartController.java               # /api/v1/cart/**
├── service/impl/
│   └── CartServiceImpl.java             # All cart operations via RedisTemplate
├── client/
│   ├── ProductServiceClient.java         # WebClient → product.internal:8082
│   └── InventoryServiceClient.java       # WebClient → inventory.internal:8083
├── model/
│   └── CartItem.java                     # POJO — serialised as JSON in Redis hash value
├── dto/
│   ├── request/
│   │   ├── AddItemRequest.java
│   │   ├── UpdateItemRequest.java
│   │   ├── MergeCartRequest.java
│   │   └── ApplyCouponRequest.java
│   └── response/
│       ├── CartResponse.java
│       └── CartItemResponse.java
├── exception/
│   ├── GlobalExceptionHandler.java
│   ├── CartItemNotFoundException.java
│   └── InsufficientStockException.java
└── security/
    └── JwtClaimsExtractor.java
```

No `domain/`, `repository/`, `mapper/` packages — there are no JPA entities in this service.

---

## API Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/v1/cart` | Guest or CUSTOMER | Fetch current cart |
| POST | `/api/v1/cart/items` | Guest or CUSTOMER | Add item (or increment qty) |
| PATCH | `/api/v1/cart/items/{variantId}` | Guest or CUSTOMER | Update quantity |
| DELETE | `/api/v1/cart/items/{variantId}` | Guest or CUSTOMER | Remove item |
| DELETE | `/api/v1/cart` | Guest or CUSTOMER | Clear entire cart |
| POST | `/api/v1/cart/merge` | CUSTOMER | Merge guest cart into user cart after login |
| POST | `/api/v1/cart/coupon` | CUSTOMER | Apply coupon code |
| DELETE | `/api/v1/cart/coupon` | CUSTOMER | Remove applied coupon |
| GET | `/api/v1/cart/checkout` | CUSTOMER (internal) | Fetch cart + mark for checkout (used by order-service) |

---

## Redis Data Model

### Cart Hash

```
Key:   cart:{userId}          (authenticated user)
       cart:{sessionId}       (guest user — sessionId from cookie)

Field  → Value (JSON string)
──────────────────────────────────────────────────────
{variantId}  → { "qty": 2, "priceSnapshot": 29.99,
                  "productName": "Classic T-Shirt",
                  "sku": "TSH-RED-M",
                  "productId": "uuid" }
__coupon__   → { "code": "SAVE10", "discountType": "PERCENTAGE",
                  "discountValue": 10.0, "discountAmount": 5.99 }
__meta__     → { "updatedAt": "2024-01-15T10:30:00Z" }
```

### TTL

- **30 days** sliding window — reset to 30 days on **every write operation** via `EXPIRE cart:{key} 2592000`
- Guest cart TTL: same. On merge, the guest cart key is deleted immediately.

---

## Core Operations

### Get Cart (with batch price re-snapshot)

```
GET /api/v1/cart
  │
  ├─ 1. HGETALL cart:{key}
  │
  ├─ 2. Collect all variantIds from cart items
  │
  ├─ 3. Call ProductServiceClient.batchGetVariants(variantIds)
  │         └─ Single POST /api/v1/products/variants/batch call (not N individual calls)
  │         └─ On circuit open: return cart with cached priceSnapshot + stalePrice:true flag
  │
  ├─ 4. Update priceSnapshot for each item; flag items where price changed
  │
  └─ 5. EXPIRE cart:{key} 30 days; return enriched cart response
```

### Guest → User Merge (`POST /cart/merge`)

```
Body: { sessionId }
Header: X-User-Id (from gateway)
  │
  ├─ Read all fields from cart:{sessionId}
  ├─ For each item in guest cart:
  │     ├─ If variantId already in cart:{userId} → pick higher qty
  │     └─ Else → add item
  ├─ Copy __coupon__ if no coupon in user cart
  ├─ EXPIRE cart:{userId} 30 days
  └─ DEL cart:{sessionId}
```

### Apply Coupon

```
POST /cart/coupon { code }
  │
  ├─ Call ProductServiceClient.validateCoupon(code, cartTotal)
  │     └─ Returns { discountType, discountValue, discountAmount } or 422
  │
  ├─ Calculate discountAmount = min(coupon.max, cartTotal * pct)
  └─ HSET cart:{userId} __coupon__ <couponJson>
```

---

## Inter-Service Clients

### `ProductServiceClient`

```java
// Endpoints called:
GET  http://product.internal:8082/api/v1/products/{productId}/variants/{variantId}
POST http://product.internal:8082/api/v1/coupons/validate
```

Resilience4j configuration (per circuit breaker `product-client`):
- `slidingWindowSize`: 10
- `failureRateThreshold`: 50 %
- `waitDurationInOpenState`: 10 s
- Retry: 3 attempts, 200 ms / 400 ms / 800 ms backoff
- Bulkhead: 25 concurrent calls

### `InventoryServiceClient`

```java
// Endpoints called:
GET http://inventory.internal:8083/api/v1/inventory/{variantId}
GET http://inventory.internal:8083/api/v1/inventory/batch?variantIds=
```

Resilience4j configuration (per circuit breaker `inventory-client`):
- Same sliding window / failure threshold
- Bulkhead: 20 concurrent calls
- On circuit open: return `available = -1` (caller surfaces as "stock unavailable")

---

## No-Database / No-Kafka Guarantee

Cart-service has **no** JPA, **no** Flyway migrations, and **no** Kafka producer/consumer. It is purely Redis + REST. This simplifies deployment (no DB dependency in docker-compose for this service) and reduces failure modes.

Cart clearing is **not** initiated by cart-service itself during checkout. Order-service calls `DELETE /api/v1/cart` from its `PaymentCapturedConsumer` after payment is confirmed. This ensures the cart remains intact if payment fails or the order is abandoned.

If a cart-enrichment call to product-service fails, the cart is still returned with the cached `priceSnapshot` and a `stalePrice: true` flag in the response.

---

## Cart Checkout Handoff to Order Service

Order-service calls `GET /api/v1/cart/checkout` with `X-User-Id` header. This endpoint:
1. Returns the full cart JSON (items + coupon)
2. Does **not** immediately delete the cart (order-service calls `DELETE /cart` only after successful order creation)

This ensures the cart remains intact if the order-service call fails mid-flow, allowing retry.

---

## Configuration

```yaml
spring:
  data:
    redis:
      url: ${REDIS_URL}

cart:
  ttl-days: 30

resilience4j:
  circuitbreaker:
    instances:
      product-client:
        slidingWindowSize: 10
        failureRateThreshold: 50
      inventory-client:
        slidingWindowSize: 10
        failureRateThreshold: 50
```

---

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `REDIS_CART_URL` | Dedicated cart Redis connection (`redis-cart` cluster) |
| `PRODUCT_SERVICE_URL` | Override for local: `http://localhost:8082` |
| `INVENTORY_SERVICE_URL` | Override for local: `http://localhost:8083` |

---

## Health & Observability

- `GET /actuator/health/readiness` — checks Redis connectivity
- Key metrics: cart add success/failure rate, circuit breaker state (product/inventory), merge rate, coupon application rate, average cart size
- No PII in logs: `sessionId` and `userId` are logged as hashed values
