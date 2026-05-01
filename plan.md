# Development Plan — E-Commerce Platform

## Overview

Eight phases (0–7) across ~20 weeks, moving from a working skeleton to a production-ready microservices platform. Each phase delivers a shippable increment.

---

## Phase 0 — Project Bootstrap (Week 1)

**Goal:** Every developer can run the full stack locally in 10 minutes.

### Backend
- Create **11 separate Git repositories**: `ecommerce-api-gateway`, `ecommerce-auth-service`, `ecommerce-product-service`, `ecommerce-inventory-service`, `ecommerce-cart-service`, `ecommerce-order-service`, `ecommerce-payment-service`, `ecommerce-review-service`, `ecommerce-notification-service`, `ecommerce-frontend`, `ecommerce-infra`
- No shared library — each service defines its own Kafka event POJOs, `PageResponse<T>`, and error DTOs independently (Tolerant Reader pattern: producers and consumers define their own event classes with only the fields they need)
- Each service: standalone Spring Boot app (inherits `spring-boot-starter-parent` 3.2 directly); add Web, Actuator, Lombok, Validation and domain-specific starters per service
- Services with a relational DB (all except cart-service): Flyway `V1__init.sql` baseline migration
- `ecommerce-api-gateway`: Spring Cloud Gateway with pass-through routing, stubbed JWT filter (activated in Phase 1)
- Global `@RestControllerAdvice` in each service: `{ code, message, timestamp, path }` error body
- Logback `logback-spring.xml` with `logstash-logback-encoder` (JSON output, traceId included, per service)
- Expose `/actuator/health`, `/actuator/info` in each service; lock all other actuator endpoints to internal network
- `ecommerce-infra` repository: `docker-compose.infra.yml` (infrastructure only — Postgres, 3× Redis, Kafka, Zookeeper, Elasticsearch for local dev); `docker-compose.yml` (full stack with all 9 application containers, health checks, and startup ordering)

### Frontend
- Initialize Next.js 14 with App Router, TypeScript, Tailwind CSS
- Install ShadCN UI, TanStack Query v5, Zustand, React Hook Form, Zod, nuqs
- Configure `.env.local`: `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL`
- Set up typed API client (`lib/api.ts`) using native `fetch` with base URL and auth header injection
- Install NextAuth.js with placeholder JWT strategy
- Set up Sentry (`@sentry/nextjs`)

### Infra / CI
- GitHub repositories (one per service) with branch protection on `main`
- Per-repo `.github/workflows/ci.yml` in each service repository: lint + unit test on every PR (no path filters needed — each repo is a single service)

- Multi-stage `Dockerfile` per backend service (Maven build → minimal JRE image), stored in each service's own repo
- Multi-stage `Dockerfile` for Next.js (standalone output) in `ecommerce-frontend` repo
- Trivy security scan step in every service CI workflow

**Exit Criteria:** `docker-compose -f docker-compose.infra.yml up` starts all infrastructure; each service starts from IDE and `/actuator/health` returns `{"status":"UP"}`; full `docker-compose up` (from `ecommerce-infra`) starts all 9 services; Next.js renders a blank homepage.

---

## Phase 1 — Auth & User Management (Weeks 2–3)

**Goal:** Users can register, log in, and maintain sessions with JWT validated at the API Gateway.

### Backend
- auth-service: `User` entity (with `oauth2_provider`, `oauth2_id` fields), `Role` enum (`CUSTOMER`, `ADMIN`), `RefreshToken` entity; Flyway `V2__users.sql`
- `JwtService`: issue / validate / parse claims (JJWT library); **RS256 (asymmetric)** — auth-service holds RSA private key, gateway uses public key via JWKS endpoint
- `AuthController`: `POST /api/v1/auth/register`, `/login`, `/refresh`, `/logout`, `/me`; `GET /.well-known/jwks.json` (public key endpoint)
- BCrypt encoder (strength 12); refresh token rotation; HttpOnly Secure cookie for refresh token
- Google OAuth2 social login (`spring-security-oauth2-client`)
- **api-gateway**: activate `JwtGlobalFilter` — fetch RS256 public key from auth-service JWKS endpoint (cached, refresh on `kid` miss), validate signature + expiry + issuer, inject `X-User-Id` and `X-User-Roles` headers, strip `Authorization` before forwarding
- **api-gateway**: route-level Redis token bucket rate limiting (using `redis-ratelimit` cluster) — `/api/v1/auth/**` 5 req/min/IP; `POST /orders` 10 req/min/user; `POST /payments/intent` 10 req/min/user; `POST /reviews` 5 req/min/user; public endpoints 100 req/min/IP; authenticated 1 000 req/min/user
- **All downstream services**: `JwtClaimsExtractor` bean reads `X-User-Id` / `X-User-Roles` from headers; no JWT key needed in these services; `@PreAuthorize` annotations use extracted claims. Inter-service trust guaranteed by mTLS (see Infra section)
- Unit tests: `AuthServiceTest`, `JwtServiceTest`; integration test: `AuthControllerIT` (register → login → protected → refresh → logout)

### Frontend
- NextAuth.js configured: credentials provider + Google provider
  - `callbacks.jwt`: stores Spring Boot `accessToken` in NextAuth session; refreshes silently when < 2 min from expiry
  - `callbacks.session`: exposes `accessToken` to client via `useSession()`
- `lib/api.ts`: reads `session.accessToken`, sends as `Authorization: Bearer` on all API calls
- Login page: email + password (React Hook Form + Zod)
- Register page: name, email, password, confirm password
- `middleware.ts`: redirect unauthenticated users from `/cart`, `/orders`, `/admin/**` to `/login`
- Zustand `useAuthStore`: `user`, `isAuthenticated`, `setUser`, `clearUser`
- Toast notifications for auth errors

**Exit Criteria:** Full register → login → protected route → refresh → logout cycle works end-to-end; JWT validated at gateway, not per service.

---

## Phase 2 — Product Catalog & Inventory (Weeks 4–6)

**Goal:** Admins can manage products and inventory; customers can browse the catalog and search.

### Backend — product-service
- `Category` (self-referential tree), `Product` (with `averageRating DECIMAL(3,2)`, `reviewCount INT`), `ProductVariant`, `ProductImage` entities; Flyway `V2__catalog.sql`
- `CategoryController`, `ProductController` (CRUD, S3 image upload)
- `ProductService`: slug generation, variant validation, SKU uniqueness; calls inventory-service REST to seed initial stock on product creation
- Redis cache: `p:product:{id}` (30 min), `p:list:{params_hash}` (10 min), `p:category:tree` (1 h)
- Elasticsearch sync via outbox: `ProductService` writes `product.indexed` outbox event; `ProductSearchSyncConsumer` inside product-service reads it and calls ES client (decouples write path from ES latency)
- `SearchController`: `GET /api/v1/search?q=&category=&minPrice=&maxPrice=&sort=&page=`
- S3 pre-signed PUT URL endpoint for direct browser upload
- Kafka: consume `review.created` → recalculate and cache `averageRating`, `reviewCount`

### Backend — inventory-service (full service)
- `InventoryItem` entity: `id`, `variantId`, `quantity`, `reserved`, `version` (`@Version` for optimistic locking); `StockReservation` entity: `id`, `orderId`, `variantId`, `quantity`, `status` (PENDING/COMMITTED/RELEASED), `expiresAt`
- Flyway `V2__inventory.sql`
- Internal REST: `GET /api/v1/inventory/{variantId}/availability`; `POST /api/v1/inventory/reserve` (called by order-service synchronously); `POST /api/v1/inventory/release`
- Admin REST: `GET /api/v1/admin/inventory`, `PATCH /api/v1/admin/inventory/{variantId}`
- `InventoryService.reserve()`: creates `StockReservation` (PENDING) with optimistic locking; throws 409 if insufficient
- Kafka consumers: `PaymentCapturedConsumer` (commit reservations — PENDING → COMMITTED, decrement `quantity`), `PaymentFailedConsumer` (release reservations — PENDING → RELEASED)
- Scheduled cleanup: purge RELEASED/COMMITTED reservations > 7 days; auto-release PENDING reservations past `expiresAt`
- Low-stock publisher: `inventory.low` event when `quantity - reserved < 5` after each stock mutation
- Idempotent consumers via `processed_events` table
- Integration tests: `InventoryReserveIT` (concurrent reservation, optimistic locking), `InventoryConsumerIT`

### Frontend
- Same as before: product listing (ISR), product detail (ISR), filter sidebar, variant selector, search bar + results page, admin product management with S3 image upload

**Exit Criteria:** Admin creates product with variants; inventory seeds in inventory-service; customers browse, filter, search; concurrent stock checks do not oversell.

---

## Phase 3 — Cart & Checkout (Weeks 7–9)

**Goal:** Customers can add items to cart and complete a payment through a saga-based checkout.

### Backend — cart-service (Redis only — no JPA, no Flyway)
- Cart stored as Redis hash (key: `cart:{userId}` or `cart:{sessionId}`); TTL 30 days sliding; uses dedicated `redis-cart` cluster (noeviction + AOF)
- `CartController`: `GET /api/v1/cart`, `POST /items`, `PATCH /items/{variantId}`, `DELETE /items/{variantId}`, `POST /coupon`
- `CartService.addItem()`: calls product-service REST (validate variant, snapshot current price + name + SKU); calls inventory-service REST (check availability); refuses add if out of stock
- `CartService.getCart()`: re-snapshot prices via **batch endpoint** (`POST /products/variants/batch`) — single call instead of N individual calls
- `CartService.merge(sessionId, userId)`: merge guest cart on login
- `CartService.applyCoupon()`: calls product-service REST to validate coupon code; stores discount in cart hash
- **Cart clearing is NOT done during order creation.** Order-service calls `DELETE /cart` from its `PaymentCapturedConsumer` after payment is confirmed.
- WebClient for product-service and inventory-service, wrapped in Resilience4j (circuit breaker + retry + bulkhead)

### Backend — order-service
- `Order`, `OrderItem` entities; `OrderStatus` enum (`PENDING → PAID → PROCESSING → SHIPPED → DELIVERED | CANCELLED`); Flyway `V2__orders.sql`
- `order_items` includes `product_id` column (for verified-purchase lookups by review-service)
- `OrderController`: `POST /api/v1/orders` (with `Idempotency-Key` header), `GET /api/v1/orders`, `GET /{id}`, `PATCH /{id}/cancel`
- `OrderService.createFromCart()`:
  1. Check `Idempotency-Key` — return cached response if duplicate
  2. Calls cart-service REST (fetch cart + coupon discount)
  3. Calls product-service REST (snapshot `productName`, `sku`, current price per variant)
  4. Calls inventory-service REST (**reserve stock synchronously** — 409 if insufficient)
  5. Calls product-service REST (claim coupon, atomic increment of `current_uses`)
  6. Persists `Order` + `OrderItem`s with price/name/SKU/productId snapshots + `idempotency_keys` row (same transaction)
  7. Saves `outbox_events` row (same transaction) for `order.created` (partition key = orderId)
  8. **Cart is NOT cleared** — cleared by `PaymentCapturedConsumer` after `payment.captured`
- Abandoned order cleanup: ShedLock-guarded `@Scheduled` job cancels PENDING orders older than 30 min with no captured payment; publishes `order.cancelled` via outbox
- `@EnableJpaAuditing` + `@CreatedDate`, `@LastModifiedDate`
- WebClients: cart-service, product-service, inventory-service (all Resilience4j-wrapped)
- Kafka: publishes `order.created`, `order.status.updated`, `order.cancelled` via outbox (all with `orderId` partition key)
- Integration tests: `OrderServiceIT` (create → cancel; insufficient stock 409; idempotency key dedup)

### Backend — payment-service
- `Payment`, `Refund` entities; Flyway `V2__payments.sql`
- `POST /api/v1/payments/intent`: calls order-service REST (verify order PENDING — which guarantees stock is reserved), creates Stripe `PaymentIntent`, returns `clientSecret`
- `POST /api/v1/payments/webhook`: verifies `Stripe-Signature`; `payment_intent.succeeded` → records `Payment(CAPTURED)`, publishes `payment.captured` (with `orderId` partition key); `payment_intent.payment_failed` → publishes `payment.failed`
- WebClient for order-service (Resilience4j-wrapped)
- Integration test: `PaymentWebhookIT`

### Backend — Outbox (all services that publish events)
- `outbox_events` table in each service's DB: `id`, `topic`, `partition_key`, `payload JSONB`, `published_at`, `created_at`
- `OutboxPoller` (ShedLock-guarded `@Scheduled(fixedDelay = 2000)`) per service: `SELECT ... WHERE published_at IS NULL ORDER BY created_at LIMIT 100 FOR UPDATE SKIP LOCKED`, publishes to Kafka with `partition_key` as the message key, marks `published_at`
- All Kafka consumers check `processed_events(event_id)` for idempotency; catch `DataIntegrityViolationException` on duplicate insert as secondary TOCTOU guard
- Failed messages routed to `<topic>.dlq`; admin replay endpoint per service

### Frontend
- Cart drawer (Zustand + ShadCN `<Sheet>`), cart page, optimistic mutations, stock validation badge
- Multi-step checkout: address form → Stripe `<PaymentElement>` → order summary + Place Order
- Success redirect; error toast on declined card
- Order history + order detail pages with status timeline; cancel button (PENDING only)

**Exit Criteria:** Guest and authenticated checkout works with Stripe test cards; order confirmation email arrives after payment captured (not at order creation).

---

## Phase 4 — Admin, Inventory Management & Notifications (Weeks 10–12)

**Goal:** Admins can manage orders; system sends email notifications triggered by the correct events.

### Backend
- order-service admin: `GET /api/v1/admin/orders` (filtered, paginated), `PATCH /{id}/status` (no backwards transitions), `POST /{id}/refund` (Stripe refund via API)
- inventory-service admin: stock adjustment endpoint, view reservations, `inventory.low` event when `qty - reserved < threshold`
- notification-service Kafka consumers:
  - `payment.captured` → order confirmation email (not `order.created`)
  - `order.status.updated` → status change email
  - `order.cancelled` → cancellation email
  - `payment.failed` → payment failure alert to customer
  - `inventory.low` → admin low-stock alert email
- All consumers idempotent via `processed_events` table; dead-letter queue for failures
- HTML email templates via SendGrid template API

### Frontend
- Admin dashboard: KPI cards (revenue, orders, low-stock count), Recharts revenue chart, recent orders table
- Admin orders page: filterable data table, order detail drawer (update status, trigger refund)
- Admin inventory page: stock levels table, low-stock highlights, inline quantity edit

**Exit Criteria:** Admin updates order status; confirmation email arrives after payment captured; low-stock alert fires when stock drops below threshold.

---

## Phase 5 — Reviews, Wishlist & Coupons (Weeks 13–14)

**Goal:** Verified buyers can review products; customers can save wishlists and apply discount codes.

### Backend
- **review-service** (separate service):
  - `Review` entity: `id`, `productId`, `userId`, `orderId`, `rating`, `body`, `status`, `verifiedPurchase`; Flyway `V2__reviews.sql`
  - `ReviewController`: `POST /api/v1/products/{id}/reviews`, `GET /api/v1/products/{id}/reviews`
  - `ReviewService.create()`: calls order-service REST to verify user has a DELIVERED order containing the product; sets `verifiedPurchase = true`
  - Admin: `PATCH /api/v1/admin/reviews/{id}/status`
  - Publishes `review.created`; product-service consumer updates `averageRating`, `reviewCount` on `Product`
- product-service: add `Wishlist` (composite PK: `userId`, `productId`) and `Coupon` (`code`, `discountType`, `value`, `maxUses`, `expiresAt`) entities; Flyway `V3__wishlist_coupons.sql`
- `WishlistController`: add, remove, get (`GET /api/v1/wishlist`)
- `CouponController`: `POST /api/v1/coupons` (admin create); validation endpoint called by cart-service
- cart-service: `CartService.applyCoupon()` calls product-service REST to validate + fetch discount; stores applied discount in Redis cart hash

### Frontend
- Star rating input + review form on product detail page; review list with "Verified Purchase" badge
- Heart icon on `ProductCard`; `/wishlist` page with "Move to Cart"
- Coupon code input in cart; displays discount amount on apply

**Exit Criteria:** Verified buyers submit reviews; review.created updates product rating; wishlist and discount codes work end-to-end.

---

## Phase 6 — Performance, SEO & Production Hardening (Weeks 15–17)

**Goal:** Platform is production-ready, performant, and fault-tolerant across all services.

### Backend
- Per-service JaCoCo: `minimum-ratio = 0.80`; fail CI if not met
- **Inter-service Resilience4j**: circuit breakers on all WebClient calls (order→cart, order→product, order→inventory, cart→product, cart→inventory, payment→order, review→order); retry with exponential backoff + jitter; bulkhead (dedicated thread pool per downstream service)
- Resilience4j circuit breakers on external clients: Stripe (payment-service), SendGrid (notification-service), Elasticsearch writes (product-service)
- Per-service HikariCP tuning based on load test results
- GZIP compression enabled per service (`min-response-size=1024`)
- HTTP cache headers: `Cache-Control`, `ETag` on all public GET endpoints (product-service, api-gateway)
- Security headers in api-gateway response filter: HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, CSP
- CORS: explicit `allowedOrigins` list from env vars in api-gateway; no `*` in prod
- Timeouts: `connectTimeout` + `readTimeout` on all WebClient instances
- Per-service DB index audit: `EXPLAIN ANALYZE` on the 10 most common queries
- Kafka consumer lag alert: fire when any consumer group lags > 1 000 messages
- OWASP Top 10 self-review checklist

### Frontend
- `next/image` for all product images; `next/font` for self-hosted fonts
- Bundle analysis; structured data (`application/ld+json`); `sitemap.ts`; `robots.ts`
- Playwright E2E: register → browse → cart → checkout (Stripe test card) → confirm order
- Core Web Vitals audit: LCP < 2.5 s

### Infrastructure
- Terraform / CDK: one ECS Fargate task definition per service; one RDS instance per service (Multi-AZ); **3 ElastiCache Redis clusters** (ratelimit, cache, cart); MSK; S3 + CloudFront; AWS Cloud Map for service discovery
- **AWS App Mesh**: Envoy sidecar per ECS task; mTLS via ACM Private CA for all service-to-service calls
- **ShedLock** (net.javacrumbs.shedlock): added to all `@Scheduled` jobs across services (outbox pollers, cleanup jobs) to prevent duplicate execution in multi-instance deployments
- AWS Secrets Manager: per-service secrets (each service accesses only its own; auth-service alone has RSA private key)
- GitHub Actions per-service canary deploy: 10 % → 50 % → 100 %
- Grafana dashboards: per-service request rate, P95 latency, error rate, cache hit rate, JVM heap, Kafka consumer lag, outbox depth
- Grafana alerts: PagerDuty/Slack on P95 > 500 ms or error rate > 1 %

**Exit Criteria:** Lighthouse ≥ 90 on product pages; P95 API latency < 300 ms under load; all service CI gates green; circuit breakers open correctly under fault injection.

---

## Phase 7 — Launch & Post-Launch (Weeks 18–20)

- Smoke tests on staging with production-like data (seed script per service)
- Load test: k6 script targeting **5 000 concurrent users** across all services; validate P95 < 300 ms
- Gradual rollout per service: 10 % → 25 % → 50 % → 100 % with 1 h observation at each step
- Monitor Grafana dashboards for 24 h post-launch per service
- Hotfix process documented (per-service rollback procedure)
- Runbooks: DB failover, Stripe webhook replay, DLQ message replay, ECS scale-out, Cloud Map DNS failure
- Roadmap items: vendor multi-tenancy, recommendation engine (ML), mobile app (React Native)

---

## Timeline Summary

| Phase | Weeks | Key Deliverable |
|-------|-------|-----------------|
| 0 — Bootstrap | 1 | All service stubs running, CI pipeline per service |
| 1 — Auth | 2–3 | Register, login, JWT at API Gateway, sessions |
| 2 — Catalog + Inventory | 4–6 | Product CRUD, search, full inventory-service |
| 3 — Cart & Checkout | 7–9 | Redis cart, saga-based checkout with Stripe |
| 4 — Admin & Notifications | 10–12 | Order management, event-driven email |
| 5 — Reviews & Wishlist | 13–14 | review-service, wishlist, coupons |
| 6 — Hardening | 15–17 | Resilience4j, SEO, per-service infra |
| 7 — Launch | 18–20 | Production rollout |

**Total: ~20 weeks (1 developer) or ~10 weeks (2-person team)**
