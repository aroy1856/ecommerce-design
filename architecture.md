# Architecture — E-Commerce Platform

## 1. High-Level Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT LAYER                                   │
│   Next.js 14 (App Router)  ·  React  ·  Tailwind CSS  ·  ShadCN UI        │
│   Server Components · Client Components · React Query · Zustand             │
└─────────────────────────┬───────────────────────────────────────────────────┘
                          │  HTTPS / REST
                          ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    API GATEWAY  (Spring Cloud Gateway :8080)                │
│        JWT validation · routing · rate limiting · TLS termination           │
│        X-User-Id / X-User-Roles headers injected downstream                │
└──┬──────────┬──────────┬──────────┬──────────┬──────────┬──────────┬───────┘
   │          │          │          │          │          │          │
   ▼          ▼          ▼          ▼          ▼          ▼          ▼
┌──────┐ ┌────────┐ ┌─────────┐ ┌──────┐ ┌───────┐ ┌─────────┐ ┌────────┐
│ Auth │ │Product │ │Inventory│ │ Cart │ │ Order │ │Payment  │ │Review  │
│:8081 │ │ :8082  │ │  :8083  │ │:8084 │ │ :8085 │ │  :8086  │ │ :8087  │
└──┬───┘ └───┬────┘ └────┬────┘ └──┬───┘ └───┬───┘ └────┬────┘ └───┬────┘
   │         │           │         │          │           │          │
   ▼         ▼           ▼         ▼          ▼           ▼          ▼
auth_db  product_db  inv_db     Redis      order_db   payment_db  review_db
              │                                                        │
           Elastic-                    Kafka Event Bus ◄──────────────┘
           search                           │
                                    ┌───────┴──────────┐
                                    ▼                  ▼
                              Notification          (other
                               Service :8088       consumers)
```

All services sit inside a private VPC subnet. Only the API Gateway has a public-facing load balancer. Services communicate with each other via internal DNS names (AWS Cloud Map) — never through the API Gateway.

---

## 2. Service Decomposition

| Service | Responsibility | Primary Store | Local Port |
|---------|---------------|--------------|------------|
| **api-gateway** | Routing, JWT validation, rate limiting | — | 8080 |
| **auth-service** | Registration, login, JWT issue/refresh, Google OAuth2 | PostgreSQL `auth_db` | 8081 |
| **product-service** | Catalog, categories, variants, images, ES search, S3 | PostgreSQL `product_db` + Elasticsearch | 8082 |
| **inventory-service** | Stock levels, reservations, low-stock events | PostgreSQL `inv_db` | 8083 |
| **cart-service** | Guest + authenticated cart, price snapshots | Redis | 8084 |
| **order-service** | Order lifecycle, status machine, history | PostgreSQL `order_db` | 8085 |
| **payment-service** | Stripe PaymentIntent, webhook handling, refunds | PostgreSQL `payment_db` | 8086 |
| **review-service** | Ratings, review moderation, verified-purchase gate | PostgreSQL `review_db` | 8087 |
| **notification-service** | Email / push consumer; stateless except idempotency table | PostgreSQL `notif_db` | 8088 |

---

## 3. Repository Layout

Poly-repo — each service lives in its own Git repository with a standalone `pom.xml`:

| # | Repository | Contents |
|---|-----------|----------|
| 1 | `ecommerce-api-gateway` | Spring Cloud Gateway, JWT filter, rate limiter |
| 2 | `ecommerce-auth-service` | Registration, login, JWT issue/refresh, Google OAuth2 |
| 3 | `ecommerce-product-service` | Catalog, categories, variants, images, ES search, S3 |
| 4 | `ecommerce-inventory-service` | Stock levels, reservations, low-stock events |
| 5 | `ecommerce-cart-service` | Redis-backed cart, price snapshots |
| 6 | `ecommerce-order-service` | Order lifecycle, checkout orchestration |
| 7 | `ecommerce-payment-service` | Stripe integration, webhook handling, refunds |
| 8 | `ecommerce-review-service` | Ratings, review moderation, verified-purchase gate |
| 9 | `ecommerce-notification-service` | Email/push consumer, SendGrid |
| 10 | `ecommerce-frontend` | Next.js 14 app (TypeScript) |
| 11 | `ecommerce-infra` | Docker Compose files, Terraform/CDK, GitHub Actions templates, k6 scripts, runbooks |

No shared library. Each service inherits `spring-boot-starter-parent` directly and defines its own event POJOs, `PageResponse<T>`, and error DTOs independently. Kafka events use the **Tolerant Reader** pattern: producers and consumers each define their own event classes with only the fields they need; Jackson ignores unknown fields during deserialization.

### Service Internal Layout

Every backend service follows the same internal structure:

```
ecommerce-<service>/
├── src/main/java/com/ecommerce/<service>/
│   ├── config/        (SecurityConfig, KafkaConfig, RedisConfig, OpenAPIConfig…)
│   ├── controller/    (REST controllers — HTTP layer only)
│   ├── service/impl/  (business logic, @Transactional)
│   ├── repository/    (Spring Data JPA)
│   ├── domain/        (JPA entities)
│   ├── dto/
│   │   ├── request/
│   │   └── response/
│   ├── mapper/        (MapStruct)
│   ├── exception/     (@RestControllerAdvice)
│   └── security/      (JwtClaimsExtractor — reads gateway-injected headers)
├── src/main/resources/
│   ├── application.yml
│   └── db/migration/  (Flyway, per-service V1, V2…)
├── src/test/
├── Dockerfile
├── pom.xml
└── .github/workflows/ci.yml  (per-repo CI pipeline)
```

### Local Development Setup

Infrastructure (Postgres, 3× Redis, Kafka, Zookeeper, Elasticsearch) runs via `docker-compose.infra.yml` from the `ecommerce-infra` repo. Services are run individually from the IDE on their assigned ports. A full `docker-compose.yml` with all service images is available for integration testing.

---

## 4. API Gateway

`api-gateway` is a Spring Cloud Gateway application. It is the **only** service with a public-facing ALB.

### Routing Table

| Path prefix | Upstream service | Auth required |
|-------------|-----------------|---------------|
| `/api/v1/auth/**` | auth-service | No |
| `/api/v1/products/**`, `/api/v1/categories/**`, `/api/v1/search/**` | product-service | No (reads); ADMIN (writes) |
| `/api/v1/inventory/**` | inventory-service | ADMIN |
| `/api/v1/cart/**` | cart-service | No (guest reads); CUSTOMER (writes) |
| `/api/v1/orders/**` | order-service | CUSTOMER |
| `/api/v1/payments/**` | payment-service | CUSTOMER (intent); public (webhook) |
| `/api/v1/reviews/**` | review-service | No (reads); CUSTOMER (writes) |
| `/api/v1/admin/**` | routes to respective service | ADMIN |
| `/api/v1/wishlist/**` | product-service | CUSTOMER |

### JWT Validation at the Gateway

1. Gateway extracts `Authorization: Bearer <token>`, validates signature + expiry + issuer.
2. On success, injects `X-User-Id` and `X-User-Roles` headers; strips the original `Authorization` header before forwarding.
3. Downstream services trust these internal headers. They do **not** re-validate the JWT (services are not reachable outside the VPC).
4. `/api/v1/auth/**` and public `GET` routes bypass JWT filter.
5. The Stripe webhook path (`POST /api/v1/payments/webhook`) bypasses JWT; payment-service validates the `Stripe-Signature` header instead.

### Rate Limiting

Implemented in the gateway via Redis token bucket (`redis-ratelimit` cluster, `RequestRateLimiter` filter):
- Public endpoints: 100 req/min per IP
- Authenticated endpoints: 1 000 req/min per user
- `/api/v1/auth/**`: 5 req/min per IP (brute-force protection)
- `POST /api/v1/orders`: 10 req/min per user (prevent order spam)
- `POST /api/v1/payments/intent`: 10 req/min per user (each creates a Stripe PaymentIntent)
- `POST /api/v1/reviews`: 5 req/min per user (review spam protection)

---

## 5. Security Architecture

### JWT Token Design

```
Access token  — 15 min TTL, RS256 (asymmetric), Authorization: Bearer header
Refresh token — 30 day TTL, HttpOnly Secure cookie, stored as BCrypt hash in auth_db
```

**Signing algorithm:** RS256 (RSA-SHA256, asymmetric). Auth-service holds the RSA private key; the API Gateway validates using the public key fetched from a JWKS endpoint. This eliminates shared-secret risk and supports zero-downtime key rotation.

**Key rotation:** Auth-service exposes `GET /.well-known/jwks.json` returning the current + previous public key. Every JWT includes a `kid` (Key ID) header. The gateway caches the JWKS with a 5-minute TTL and re-fetches on `kid` miss. To rotate: generate new keypair → deploy to auth-service → old key remains in JWKS for 24 h → remove old key.

Refresh token rotation: every `/auth/refresh` call issues a new pair and invalidates the previous refresh token.

### Claims

```json
// Header
{ "kid": "key-2024-01", "alg": "RS256" }
// Payload
{
  "sub": "uuid-of-user",
  "email": "user@example.com",
  "roles": ["ROLE_CUSTOMER"],
  "iss": "ecommerce-service",
  "exp": 1234567890
}
```

### Request Flow

```
Client request
  │
  ▼
[API Gateway: JwtGlobalFilter]
  │  fetch JWKS public key (cached, refresh on kid miss)
  │  validate RS256 signature, expiry, issuer
  │  inject X-User-Id, X-User-Roles
  ▼
[Downstream Service: SecurityConfig]
  │  permit all (trusts gateway headers — mTLS ensures only trusted callers)
  │  @PreAuthorize reads X-User-Roles via JwtClaimsExtractor
  ▼
[Controller / Service]
```

Roles: `ROLE_CUSTOMER`, `ROLE_ADMIN`, `ROLE_VENDOR` (VENDOR scope deferred to post-launch).

### Inter-Service Authentication (mTLS)

All service-to-service communication within the VPC uses mutual TLS (mTLS) via AWS App Mesh (Envoy sidecar). Each ECS task has a unique X.509 certificate issued by ACM Private CA.

- **Identity verification:** A compromised service cannot impersonate another. Envoy validates the caller's certificate CN against an allow-list per service.
- **Encrypted transport:** All internal traffic is encrypted, even within the VPC.
- **Header trust boundary:** `X-User-Id` / `X-User-Roles` headers are trusted only because mTLS guarantees the caller is the API Gateway or another legitimate service.

In local Docker Compose, mTLS is disabled; services communicate over plain HTTP with a `@Profile("!local")` guard.

### Other Security Controls

- BCrypt strength: 12
- CORS: explicit `allowedOrigins` list per service (no `*` in prod)
- HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, CSP — set in gateway response headers
- Trivy image scan in CI on every build

---

## 6. Inter-Service Communication

### Synchronous (REST — internal VPC, mTLS-authenticated)

Called via internal DNS names resolved by AWS Cloud Map. All calls secured via App Mesh mTLS:

| Caller | Called | When |
|--------|--------|------|
| cart-service | product-service | Validate variant exists; snapshot current price |
| cart-service | product-service | Validate coupon code |
| cart-service | inventory-service | Check stock availability before add-to-cart |
| order-service | cart-service | Fetch cart contents at order creation |
| order-service | product-service | Snapshot product name and price at order creation |
| order-service | inventory-service | **Reserve stock synchronously** at order creation (409 if insufficient) |
| order-service | product-service | Claim coupon (atomic use-count increment) |
| order-service | cart-service | Clear cart after payment.captured (called from PaymentCapturedConsumer) |
| payment-service | order-service | Verify order exists and is PENDING before creating PaymentIntent |
| review-service | order-service | Verify user has a DELIVERED order containing the product |

All inter-service HTTP clients use Resilience4j: circuit breaker + retry with exponential backoff + bulkhead (dedicated thread pool per downstream service).

### Asynchronous (Kafka — event-driven)

See Section 8 (Checkout Flow) and Section 9 (Event Bus).

---

## 7. Layered Flow (per service)

```
HTTP Request
    │
    ▼
[Controller]          ← parse validated request, return ResponseEntity<T>
    │
    ▼
[Service]             ← business rules, @Transactional orchestration
    │
    ├──▶ [Repository]           ← JPA / Spring Data
    ├──▶ [Internal REST Client] ← Resilience4j-wrapped WebClient
    ├──▶ [External Client]      ← Stripe, S3, SendGrid (Resilience4j-wrapped)
    └──▶ [OutboxEventRepository]← saved in same transaction; poller publishes to Kafka
```

---

## 8. Order Checkout Flow

Inventory reservation is **synchronous** at order creation time. This eliminates the race condition where payment could be captured before stock is reserved. The cart is **not cleared until payment is confirmed**, so abandoned orders do not cause data loss.

### Happy Path

```
1. Client        POST /cart/items               → cart-service (add items)
2. Client        POST /orders                   → order-service
                  ├─ calls cart-service REST (fetch cart + coupon discount)
                  ├─ calls product-service REST (snapshot prices)
                  ├─ calls inventory-service REST (reserve stock synchronously)
                  │     └─ 409 Conflict if insufficient stock → returned to client
                  ├─ calls product-service REST (claim coupon, atomic increment)
                  ├─ creates Order(PENDING) + outbox event  (@Transactional)
                  └─ publishes order.created
                        (NOTE: cart is NOT cleared yet)
3. Client        POST /payments/intent          → payment-service
                  ├─ calls order-service (verify PENDING — stock is guaranteed
                  │     reserved because order creation fails with 409 otherwise)
                  ├─ creates Stripe PaymentIntent
                  └─ returns { clientSecret }
4. Client        stripe.confirmPayment(clientSecret) with card
5. Stripe        POST /payments/webhook         → payment-service
                  ├─ verifies Stripe-Signature
                  ├─ records Payment(CAPTURED)
                  └─ publishes payment.captured ──────────────────────────────┐
6. Order Svc      consumes payment.captured                                   │◄─┘
                  ├─ transitions Order → PAID
                  └─ calls cart-service REST to clear cart (best-effort)
7. Inventory Svc  consumes payment.captured → commit reservations             │◄─┘
8. Notif Svc      consumes payment.captured → sends confirmation email        │◄─┘
```

### Failure: Insufficient Stock (Synchronous — No Saga Needed)

```
2b. order-service calls inventory-service REST → 409 Conflict
    └─ order-service returns 409 to client immediately
       No order is created. No events are published. Cart remains intact.
```

### Failure: Payment Failed

```
5b. Stripe        POST /payments/webhook (payment_intent.payment_failed)
                   └─ payment-service publishes payment.failed ──────────────┐
6b. Order Svc      consumes payment.failed → Order(CANCELLED)              │◄─┘
7b. Inventory Svc  consumes payment.failed → release reservations          │◄─┘
8b. Notif Svc      consumes payment.failed → customer alert                │◄─┘
    Cart remains intact — customer can retry checkout.
```

### Failure: Abandoned Order (30-Minute Timeout)

```
AbandonedOrderCleanupJob (ShedLock-guarded, every 5 min):
  ├─ finds PENDING orders older than 30 min with no captured payment
  ├─ transitions each → CANCELLED
  └─ publishes order.cancelled
Inventory Svc  consumes order.cancelled → release reservations
Notif Svc      consumes order.cancelled → cancellation email
    Cart remains intact — customer can retry.
```

### Idempotency

`POST /api/v1/orders` accepts an `Idempotency-Key` header (client-generated UUID). Order-service stores the key in an `idempotency_keys` table with a 24-hour TTL. Duplicate requests with the same key return the cached 201 response without creating a second order. This prevents duplicate orders on network retries.

---

## 9. Event Bus (Kafka Topics)

| Topic | Publisher | Consumers | Partition Key | Purpose |
|-------|-----------|-----------|--------------|---------|
| `order.created` | order-service | notification-service | `orderId` | Order placed notification |
| `order.status.updated` | order-service | notification-service | `orderId` | Status-change email |
| `order.cancelled` | order-service | inventory-service, notification-service | `orderId` | Release reservations + cancellation email |
| `inventory.low` | inventory-service | notification-service | `variantId` | Admin low-stock alert |
| `payment.captured` | payment-service | order-service, inventory-service, notification-service | `orderId` | Confirm order + commit stock + clear cart + confirmation email |
| `payment.failed` | payment-service | order-service, inventory-service, notification-service | `orderId` | Cancel + release + alert |
| `review.created` | review-service | product-service | `productId` | Update `average_rating`, `review_count` (incremental) |
| `product.indexed` | product-service | product-service (self) | `productId` | Sync product data to Elasticsearch |

**Partition keys:** All saga-related events use `orderId` as the Kafka partition key. This guarantees that `payment.captured`, `payment.failed`, and `order.cancelled` for the same order are consumed in order by the same consumer instance, preventing state machine conflicts.

**Transactional Outbox:** Every service saves events to its own `outbox_events` table inside the same database transaction as the business write. A ShedLock-guarded `@Scheduled` poller (2 s fixed delay) reads unpublished rows and publishes to Kafka, then marks them published:

```sql
SELECT * FROM outbox_events
WHERE published_at IS NULL
ORDER BY created_at ASC
LIMIT 100
FOR UPDATE SKIP LOCKED;
```

The `FOR UPDATE SKIP LOCKED` clause prevents duplicate publishing across multiple ECS instances. The `LIMIT 100` prevents memory spikes during Kafka outages. ShedLock ensures only one instance runs the poller at a time as an additional safety layer.

**Idempotent consumers:** Every consumer checks `processed_events(event_id)` before acting. The `event_id` column has a `PRIMARY KEY` constraint; consumers catch `DataIntegrityViolationException` on duplicate insert as a secondary guard against TOCTOU races during Kafka consumer group rebalances. Failed messages route to a `<topic>.dlq` dead-letter topic.

**Event payload convention (email resolution — TBD):** Whether event payloads include `userEmail` directly (denormalized) or notification-service resolves `userId → email` via a REST call to auth-service is a design decision deferred to implementation. Both approaches will be prototyped; the chosen strategy will be documented here.

---

## 10. Database Schemas (per service)

### auth-service (`auth_db`)

```sql
users           (id UUID PK, email UNIQUE, password_hash, role, oauth2_provider, oauth2_id,
                 created_at, updated_at)
refresh_tokens       (id UUID PK, user_id FK→users, token_hash, expires_at, revoked BOOLEAN)
password_reset_tokens(id UUID PK, user_id FK→users, token_hash, expires_at, used_at TIMESTAMP NULL)
outbox_events        (id UUID PK, topic, payload JSONB, published_at, created_at)
```

### product-service (`product_db`)

```sql
categories      (id UUID PK, name, slug UNIQUE, parent_id FK→categories, display_order)
products        (id UUID PK, name, slug UNIQUE, description, category_id FK→categories,
                 status, average_rating DECIMAL(3,2) DEFAULT 0, review_count INT DEFAULT 0,
                 created_at, updated_at)
product_variants(id UUID PK, product_id FK→products, sku UNIQUE, price DECIMAL(10,2),
                 attributes JSONB)
product_images  (id UUID PK, product_id FK→products, url, display_order)
wishlists       (user_id UUID, product_id FK→products, created_at, PRIMARY KEY(user_id, product_id))
outbox_events   (id UUID PK, topic, payload JSONB, published_at, created_at)
```

Indexes: `products(slug)`, `products(category_id, status)`, `product_variants(sku)`

Elasticsearch is a secondary read store for product-service. Product writes are synced to ES via the outbox: the `ProductSearchSyncConsumer` inside product-service listens to its own `product.indexed` internal topic and calls the ES client. This decouples the write path from ES latency.

### inventory-service (`inv_db`)

```sql
inventory_items    (id UUID PK, variant_id UUID UNIQUE, quantity INT NOT NULL,
                    reserved INT NOT NULL DEFAULT 0, version INT NOT NULL DEFAULT 0,
                    updated_at)
stock_reservations (id UUID PK, order_id UUID, variant_id UUID, quantity INT,
                    status VARCHAR,   -- PENDING | COMMITTED | RELEASED
                    created_at, expires_at)
outbox_events      (id UUID PK, topic, payload JSONB, published_at, created_at)
```

`inventory_items.version` is the `@Version` column for JPA optimistic locking. `stock_reservations` tracks per-order stock holds; committed on `payment.captured`, released on `payment.failed` / `order.cancelled`.

**Inventory accounting:**
- **Reserve:** `reserved += qty` (available = `quantity - reserved` decreases)
- **Commit (payment.captured):** `quantity -= qty`, `reserved -= qty` (available stays same; real stock permanently decremented to reflect sale)
- **Release (payment.failed / order.cancelled):** `reserved -= qty` (available increases back; `quantity` unchanged — no stock was sold)

Scheduled jobs (all ShedLock-guarded for multi-instance safety):
- Purge `RELEASED` / `COMMITTED` reservations older than 7 days
- Auto-release `PENDING` reservations older than `expires_at`

Indexes: `inventory_items(variant_id)`, `stock_reservations(order_id)`, `stock_reservations(expires_at)` (for cleanup job)

### cart-service (Redis only)

Carts are stored as Redis hashes. No relational DB.

```
cart:{userId}       Hash — field: variantId → JSON{qty, price_snapshot, product_name, sku}
cart:{sessionId}    Hash — same structure for guest carts
```

TTL: 30 days (sliding, reset on any write). Guest carts are merged into user cart on login via `CartService.merge(sessionId, userId)`.

### order-service (`order_db`)

```sql
orders       (id UUID PK, user_id UUID, status VARCHAR, total_amount DECIMAL(10,2),
              discount_amount DECIMAL(10,2) DEFAULT 0, shipping_address JSONB,
              created_at, updated_at)
order_items  (id UUID PK, order_id FK→orders, variant_id UUID,
              product_id UUID,        -- stored for verified-purchase lookups by review-service
              product_name VARCHAR,   -- snapshot at creation time
              sku VARCHAR,            -- snapshot at creation time
              quantity INT, unit_price DECIMAL(10,2))
idempotency_keys (key_hash VARCHAR(64) PK, response_body JSONB, created_at,
                  expires_at DEFAULT NOW() + INTERVAL '24 hours')
outbox_events (id UUID PK, topic, payload JSONB, published_at, created_at)
```

`OrderStatus` state machine: `PENDING → PAID → PROCESSING → SHIPPED → DELIVERED | CANCELLED`  
No backwards transitions enforced at service layer.

`idempotency_keys` stores SHA-256 hashes of client-provided `Idempotency-Key` headers. On duplicate POST, returns cached `response_body`. A scheduled job purges expired keys daily.

Scheduled job (ShedLock-guarded): cancel PENDING orders where `created_at < NOW() - INTERVAL '30 minutes'` and no associated payment captured. Publishes `order.cancelled` event so inventory releases reservations. Cart is NOT cleared — remains intact for retry.

Indexes: `orders(user_id, created_at)`, `orders(status)`, `orders(created_at)` (cleanup job), `order_items(product_id)` (for verified-purchase lookups)

### payment-service (`payment_db`)

```sql
payments  (id UUID PK, order_id UUID UNIQUE, stripe_payment_intent_id VARCHAR UNIQUE,
           status VARCHAR, amount DECIMAL(10,2), created_at, updated_at)
refunds   (id UUID PK, payment_id FK→payments, stripe_refund_id VARCHAR, amount DECIMAL(10,2),
           status VARCHAR, created_at)
outbox_events (id UUID PK, topic, payload JSONB, published_at, created_at)
```

### review-service (`review_db`)

```sql
reviews  (id UUID PK, product_id UUID, user_id UUID, order_id UUID,
          rating SMALLINT CHECK(rating BETWEEN 1 AND 5),
          body TEXT, status VARCHAR,   -- PENDING | APPROVED | REJECTED
          verified_purchase BOOLEAN DEFAULT FALSE,
          created_at)
outbox_events (id UUID PK, topic, payload JSONB, published_at, created_at)
```

`verified_purchase` set to TRUE when `ReviewService` confirms the user has a DELIVERED order containing the product (via synchronous call to order-service).

### notification-service (`notif_db`)

Stateless consumer; only needs idempotency table:

```sql
processed_events (event_id UUID PK, topic VARCHAR, processed_at)
```

All email sends use SendGrid. `processed_events` is checked before every send to guarantee exactly-once delivery.

---

## 11. Caching & Redis Topology

### Redis Cluster Separation

Three dedicated ElastiCache Redis clusters in production, each with its own eviction policy and durability guarantees:

| Cluster | Services | `maxmemory-policy` | Persistence | Rationale |
|---------|----------|--------------------|-------------|----------|
| **redis-ratelimit** | api-gateway | `noeviction` | None | Rate-limit counters must never be evicted; losing them disables brute-force protection |
| **redis-cache** | product-service, inventory-service | `allkeys-lru` | None | Cache misses are tolerable; LRU eviction under memory pressure is acceptable |
| **redis-cart** | cart-service | `noeviction` | AOF (appendonly) | Cart data is the source of truth (no DB backing); eviction = data loss = customer support tickets |

In local Docker Compose, three separate Redis containers replicate this topology.

### Cache Keys

| Service | Cache Key | TTL | Invalidation | Redis Cluster |
|---------|-----------|-----|-------------|---------------|
| product-service | `p:product:{id}` | 30 min | `@CacheEvict` on PATCH/DELETE | redis-cache |
| product-service | `p:list:{params_hash}` | 10 min | Evict all `p:list:*` on any product change | redis-cache |
| product-service | `p:category:tree` | 1 hour | `@CacheEvict` on category change | redis-cache |
| inventory-service | `inv:{variantId}` | 2 min | `@CachePut` on every stock update | redis-cache |

**Note on list cache invalidation:** "Evict all `p:list:*`" uses `SCAN` + `UNLINK` (non-blocking) rather than `KEYS` to avoid blocking Redis. Should be replaced with a cache-aside pattern (short TTL, no explicit eviction) if bulk imports become frequent.

No local in-memory caches in production (multi-instance deployments lose consistency).

---

## 12. Frontend Architecture (Next.js 14)

### NextAuth.js + Spring Boot JWT Integration

```
1. Login form → NextAuth.js credentials provider
2. NextAuth calls POST /api/v1/auth/login on auth-service
3. auth-service returns { accessToken, user } + sets HttpOnly refresh cookie
4. NextAuth stores accessToken in its encrypted JWT session
5. lib/api.ts reads session.accessToken, sends Authorization: Bearer <token>
6. API Gateway validates the Spring Boot JWT
7. Token refresh: NextAuth callbacks.jwt checks expiry;
   if < 2 min remaining, calls POST /api/v1/auth/refresh before forwarding
```

### App Router Structure

```
app/
├── (public)/
│   ├── page.tsx                    # Homepage — SSG
│   ├── products/
│   │   ├── page.tsx                # Listing — ISR (60 s)
│   │   └── [slug]/page.tsx         # Detail — ISR (60 s)
│   ├── search/page.tsx             # CSR (dynamic filters)
│   └── categories/[slug]/page.tsx
├── (auth)/
│   ├── login/page.tsx
│   └── register/page.tsx
├── (shop)/
│   ├── cart/page.tsx
│   ├── checkout/page.tsx           # Client component (Stripe Elements)
│   └── orders/
│       ├── page.tsx
│       └── [id]/page.tsx
├── (admin)/
│   ├── layout.tsx                  # ROLE_ADMIN guard
│   ├── dashboard/page.tsx
│   ├── products/page.tsx
│   └── orders/page.tsx
├── api/auth/[...nextauth]/route.ts # NextAuth.js handler
└── layout.tsx                      # Root layout: providers, fonts, toasts
```

### State Management

| Concern | Solution |
|---------|----------|
| Server data + caching | TanStack Query v5 |
| Cart drawer, modals, UI state | Zustand |
| Auth session | NextAuth.js (wraps Spring Boot JWT) |
| Forms | React Hook Form + Zod |
| URL state (filters, pagination) | `nuqs` |

### Rendering Strategy

| Page | Strategy | Reason |
|------|----------|--------|
| Homepage | SSG | Static, rarely changes |
| Product listing | ISR (60 s) | High traffic, moderate change |
| Product detail | ISR (60 s) | SEO critical |
| Search results | CSR | Dynamic filters |
| Cart / Checkout | CSR | User-specific, real-time |
| Admin pages | CSR | Auth-gated, no SEO need |

### Key Libraries

```
next@14              App Router, Server Actions, ISR
@tanstack/react-query v5    Data fetching, caching, optimistic updates
zustand              Client UI state
next-auth            Session management wrapping Spring Boot JWT
react-hook-form      Forms
zod                  Schema validation (shared type contracts with API)
@stripe/stripe-js    Stripe Elements for PCI-compliant card input
tailwindcss          Styling
shadcn/ui            Component library (Radix primitives)
```

### Environment Variables (frontend `.env.local`)

```
NEXT_PUBLIC_API_URL=http://localhost:8080
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
NEXTAUTH_SECRET=<random 32+ char string>
NEXTAUTH_URL=http://localhost:3000
```

---

## 13. Infrastructure & DevOps

### Environments

```
dev      → Local Docker Compose (all services + infra on one machine)
staging  → AWS (mirrors prod topology; used for E2E tests and canary validation)
prod     → AWS ECS Fargate per service (independent auto-scaling)
```

### Local Docker Compose Services

```yaml
services:
  postgres:          image: postgres:15    # one instance, separate DBs per service
  redis-ratelimit:   image: redis:7        # API Gateway rate limiting (noeviction)
  redis-cache:       image: redis:7        # Product/inventory caching (allkeys-lru)
  redis-cart:         image: redis:7        # Cart data (noeviction, AOF persistence)
  zookeeper:         image: confluentinc/cp-zookeeper:7
  kafka:             image: confluentinc/cp-kafka:7
  elasticsearch:     image: elasticsearch:8
  # application services — built from local Dockerfiles
  api-gateway, auth-service, product-service, inventory-service,
  cart-service, order-service, payment-service, review-service, notification-service
```

### AWS Services

| Service | Usage |
|---------|-------|
| ECS Fargate | One task definition per microservice; independent scaling |
| RDS PostgreSQL 15 | One RDS instance per service (Multi-AZ in prod) |
| ElastiCache Redis | **3 clusters:** redis-ratelimit (noeviction), redis-cache (allkeys-lru), redis-cart (noeviction + AOF) |
| MSK Kafka | Managed; one cluster, topics partitioned per service load |
| S3 | Product images, static assets |
| CloudFront | CDN for S3 + Next.js static |
| ACM | TLS certificates (public) + ACM Private CA (mTLS certificates) |
| App Mesh | Envoy sidecar per ECS task; mTLS for all service-to-service calls |
| Secrets Manager | Credentials per service (each service accesses only its own secret) |
| CloudWatch | Centralised logs + metrics |
| ECR | One image repository per service |
| Cloud Map | Internal service discovery (auth.internal, product.internal…) |
| ALB | One public ALB for api-gateway; internal ALBs for service-to-service |

### CI/CD Pipeline (GitHub Actions)

Each service repository contains its own `.github/workflows/ci.yml`. Since each service is in its own repo, no path filters are needed — any push triggers the pipeline for that service only.

```
push to PR (any push to service repo)
  ├── Lint (Checkstyle / ESLint)
  ├── Unit tests
  ├── Integration tests (Testcontainers)
  └── Trivy security scan

merge to main
  ├── Build JAR → Docker image (multi-stage)
  ├── Push to ECR (<service> repository)
  ├── Deploy to staging (ECS rolling update for that service only)
  ├── Run E2E tests (Playwright — full checkout flow)
  └── Canary deploy to prod: 10 % → 50 % → 100 %
```

The `ecommerce-frontend` repo has its own workflow (ESLint + type-check + Vitest + standalone Docker build). The `ecommerce-infra` repo has no application CI — only Terraform plan/apply workflows.

---

## 14. Observability

- **Structured logging**: Logback + logstash-logback-encoder → CloudWatch Logs. Every log line includes `traceId`, `spanId`, `serviceId`, `userId`.
- **Metrics**: Micrometer → Prometheus → Grafana. Key dashboards: request rate, P95 latency, error rate, cache hit rate, JVM heap, Kafka consumer lag per topic.
- **Distributed tracing**: Micrometer Tracing + Zipkin. `traceId` is propagated via `X-B3-TraceId` / `traceparent` headers across all service calls and Kafka messages.
- **Alerting**: Grafana → PagerDuty/Slack when P95 latency > 500 ms or error rate > 1 %.
- **Frontend monitoring**: Sentry (errors + Core Web Vitals).
- **Health probes** (each service): `GET /actuator/health/readiness`, `GET /actuator/health/liveness`. Actuator management port locked to internal network only.

---

## 15. Non-Functional Requirements

| NFR | Target | Mechanism |
|-----|--------|-----------|
| Availability | 99.9 % | Multi-AZ RDS per service, ECS multi-instance, ALB health checks |
| API latency (P95) | < 300 ms | Redis cache, DB indexes, Resilience4j bulkheads |
| Page load (LCP) | < 2.5 s | ISR, CloudFront CDN, `next/image` WebP |
| Throughput | 5 000 concurrent users | Independent ECS auto-scaling per service, HikariCP tuning, Redis-backed caching |
| Data durability | Zero loss | RDS Multi-AZ + automated backups, S3 versioning |
| Security | OWASP Top 10 | RS256 JWT, BCrypt-12, mTLS (App Mesh), CORS whitelist, CSP, Trivy |

---

## 16. Third-Party Integrations

| Integration | Service | Library |
|-------------|---------|---------|
| Stripe | payment-service | `stripe-java` |
| SendGrid | notification-service | `sendgrid-java` |
| AWS S3 | product-service | `aws-sdk-java-v2` |
| Google OAuth2 | auth-service | Spring Security OAuth2 Client |
| Elasticsearch | product-service | `spring-data-elasticsearch` |
| Firebase (optional) | notification-service | Firebase Admin SDK |

---

## 17. API Versioning Strategy

All endpoints are prefixed with `/api/v1/`. When breaking changes are required:

1. **New version prefix:** Add `/api/v2/` routes in the gateway alongside `/api/v1/`. Both versions run in the same service binary, dispatched by the controller layer.
2. **Deprecation header:** Old version responses include `Deprecation: true` and `Sunset: <date>` headers.
3. **Kafka event schemas:** All event payloads include a `version` field (default `1`). Consumers must handle unknown fields gracefully (forward compatibility). If a breaking schema change is needed, publish to a new topic (`order.created.v2`) and run both consumers during migration.
4. **Timeline:** Deprecated versions are supported for 6 months after the sunset announcement, then removed.

Schema Registry (Confluent) is not used in v1 but should be adopted when the team grows beyond 3 developers or when more than 2 event schema versions coexist.
