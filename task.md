# Task Breakdown — E-Commerce Platform

> Format: `[ ]` open · `[x]` done  
> Priority: 🔴 P0 (blocker) · 🟡 P1 (core) · 🟢 P2 (nice-to-have)  
> Estimates in hours (solo dev). Halve for pair programming.

---

## PHASE 0 — Bootstrap

### BE-000 · Poly-Repo Setup & Service Scaffolding
- [ ] 🔴 Create `ecommerce-auth-service` repository as the **template service** · 2.5h
  - [ ] Init standalone Spring Boot 3.2 app (`spring-boot-starter-parent`); add Web, Actuator, Lombok, Validation starters
  - [ ] `application.yml` with `dev` / `staging` / `prod` profiles and service-specific port
  - [ ] Flyway `V1__init.sql` baseline migration (empty schema, confirms Flyway wiring)
  - [ ] `GlobalExceptionHandler` (`@RestControllerAdvice`): `{ code, message, timestamp, path }` error body
  - [ ] `logback-spring.xml` — JSON output via `logstash-logback-encoder`; include `traceId`, `spanId`, `serviceId`
  - [ ] `PageResponse<T>` and `ApiError` shared DTOs (defined locally per service, not a shared lib)
  - [ ] Actuator: expose `/actuator/health` + `/actuator/info`; lock all other endpoints to management port
  - [ ] Multi-stage `Dockerfile` (Maven build → `eclipse-temurin:21-jre-alpine`)
  - [ ] `.github/workflows/ci.yml` stub (lint + test)
- [ ] 🔴 Create remaining 7 service repositories by cloning auth-service structure: `ecommerce-product-service`, `ecommerce-inventory-service`, `ecommerce-cart-service`, `ecommerce-order-service`, `ecommerce-payment-service`, `ecommerce-review-service`, `ecommerce-notification-service`; customize `application.yml` (port, DB name, service-specific starters) · 3h
- [ ] 🔴 Define Kafka event POJOs independently in each service that produces or consumes events (Tolerant Reader pattern — each service defines only the fields it needs; no shared library) · 1h
- [ ] 🔴 Flyway `V1__init.sql` baseline in each service that has a relational DB (all except cart-service) · 0.5h
- [ ] 🔴 Expose `/actuator/health`, `/actuator/info`; lock all other actuator endpoints to management port · 0.5h
- [ ] 🔴 Create `ecommerce-infra` repository: `docker-compose.infra.yml` (Postgres 15 with one DB per service, 3× Redis 7 — `redis-ratelimit`, `redis-cache`, `redis-cart`, Kafka, Zookeeper, Elasticsearch 8); `docker-compose.yml` (full stack with all 9 application containers, health checks, `depends_on` ordering) · 2.5h
- [ ] 🔴 Verify: `docker-compose -f docker-compose.infra.yml up` starts infrastructure; each service starts from IDE and returns 200 on `/actuator/health`; full `docker-compose up` starts all 9 services healthy · 0.5h

**AC:** All 11 repos created; each service builds independently; `docker-compose.infra.yml` starts infrastructure; each service's `/actuator/health` returns UP.

---

### INFRA-001 · API Gateway
- [ ] 🔴 `api-gateway` module: Spring Cloud Gateway dependencies (spring-cloud-starter-gateway, spring-cloud-starter-circuitbreaker-reactor-resilience4j) · 0.5h
- [ ] 🔴 `RouteConfig`: route table mapping path prefixes to upstream services by Docker Compose service name · 1h
- [ ] 🔴 `JwtGlobalFilter` — RS256 JWT validation global filter · 2h
  - [ ] Extract `Authorization: Bearer <token>` from incoming request
  - [ ] Fetch RS256 public key from `GET /.well-known/jwks.json` on auth-service; cache response for 5 min; re-fetch on `kid` miss
  - [ ] Validate RS256 signature + expiry + issuer; return 401 on any failure
  - [ ] Inject `X-User-Id` (UUID) and `X-User-Roles` (comma-separated) headers into forwarded request
  - [ ] Strip original `Authorization` header before forwarding downstream
  - [ ] Bypass filter for `/api/v1/auth/**`, public GETs, and `POST /api/v1/payments/webhook`
- [ ] 🔴 `RedisRateLimiterConfig` — token bucket rate limiting via `redis-ratelimit` cluster · 1.5h
  - [ ] `/api/v1/auth/**` — 5 req/min per IP (brute-force protection)
  - [ ] `POST /api/v1/orders` — 10 req/min per user (prevent order spam)
  - [ ] `POST /api/v1/payments/intent` — 10 req/min per user (each creates a Stripe PaymentIntent)
  - [ ] `POST /api/v1/reviews` — 5 req/min per user (review spam protection)
  - [ ] Authenticated endpoints (all others) — 1 000 req/min per user
  - [ ] Public GET endpoints — 100 req/min per IP
- [ ] 🔴 Response filter: add security headers (HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, CSP) · 0.5h
- [ ] 🔴 CORS global config in gateway (explicit `allowedOrigins` from env; no `*`) · 0.25h
- [ ] 🔴 Unit test: `JwtGlobalFilterTest` (valid / expired / missing token) · 1h

**AC:** Requests with valid JWT are forwarded with `X-User-Id`; invalid JWT returns 401 at gateway.

---

### FE-000 · Next.js Project Init
- [ ] 🔴 `npx create-next-app` with TypeScript, App Router, Tailwind CSS · 0.5h
- [ ] 🔴 Install ShadCN UI: `npx shadcn-ui init`; add Button, Card, Input, Toast, Sheet, Dialog · 1h
- [ ] 🔴 Install: `@tanstack/react-query`, `zustand`, `next-auth`, `react-hook-form`, `zod`, `nuqs` · 0.5h
- [ ] 🔴 `lib/api.ts` — typed fetch wrapper: base URL from `NEXT_PUBLIC_API_URL`, reads `session.accessToken`, injects `Authorization: Bearer`, parses errors uniformly · 2h
- [ ] 🔴 `QueryClientProvider` + `SessionProvider` in root `layout.tsx` · 0.5h
- [ ] 🔴 `.env.local` template: `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL` · 0.25h
- [ ] 🔴 Blank homepage renders without errors · 0.5h
- [ ] 🟡 Sentry initialization (`@sentry/nextjs`) · 1h

**AC:** `npm run dev` → homepage loads; no console errors; React Query devtools visible in dev mode.

---

### INFRA-000 · CI Pipeline (Per-Repo)
- [ ] 🔴 Enable branch protection on `main` (require PR + green CI) in all 11 repositories · 0.5h
- [ ] 🔴 Per-repo `.github/workflows/ci.yml` in each backend service repository: lint (Checkstyle) + unit tests (no path filters needed — each repo is a single service) · 1.5h
- [ ] 🔴 `ecommerce-frontend` repo: `.github/workflows/ci.yml` — ESLint + Vitest + type-check · 0.5h
- [ ] 🔴 Multi-stage `Dockerfile` per backend service (Maven build → `eclipse-temurin:21-jre-alpine`), stored in each service's own repo · 1.5h
- [ ] 🔴 Multi-stage `Dockerfile` for Next.js (standalone output) in `ecommerce-frontend` repo · 1h
- [ ] 🔴 Trivy security scan step in each service CI workflow · 0.5h

**AC:** Opening a PR in any service repo triggers CI for that service; all steps pass on a clean branch.

---

## PHASE 1 — Auth

### BE-100 · User & Token Entities
- [ ] 🔴 `User` entity: `id (UUID)`, `email UNIQUE`, `passwordHash`, `role`, `oauth2Provider`, `oauth2Id`, `createdAt`, `updatedAt` · 1h
- [ ] 🔴 `Role` enum: `CUSTOMER`, `ADMIN` · 0.25h
- [ ] 🔴 `RefreshToken` entity: `id`, `userId FK`, `tokenHash`, `expiresAt`, `revoked` · 0.5h
- [ ] 🔴 Flyway `V2__users.sql` in auth-service · 0.5h
- [ ] 🔴 `UserRepository`, `RefreshTokenRepository` (Spring Data JPA) · 0.5h

### BE-101 · JWT Service (auth-service)
- [ ] 🔴 Add `jjwt` dependency to auth-service · 0.25h
- [ ] 🔴 RSA keypair setup and JWKS endpoint · 1h
  - [ ] Generate RSA-2048 keypair; store private key in AWS Secrets Manager under auth-service secret
  - [ ] Expose `GET /.well-known/jwks.json` returning current + previous public key, each with a unique `kid`
  - [ ] Load private key from Secrets Manager on startup (fail fast if unavailable)
  - [ ] Key rotation procedure: generate new pair → deploy → old key remains in JWKS 24 h → remove old key
- [ ] 🔴 `JwtService.generateAccessToken(user)` — 15 min TTL, **RS256** (asymmetric); claims: `sub`, `email`, `roles`, `iss`, `kid` · 1h
- [ ] 🔴 `JwtService.generateRefreshToken()` — 30-day UUID; stored as BCrypt hash in DB · 1h
- [ ] 🔴 `JwtService.validateToken(token)` — RS256 signature + expiry + issuer check; private key loaded from Secrets Manager · 1h
- [ ] 🔴 Unit test: `JwtServiceTest` (valid / expired / tampered / wrong-kid tokens) · 1h

### BE-102 · Auth Endpoints
- [ ] 🔴 `POST /api/v1/auth/register` — validate email uniqueness, BCrypt-12, return 201 · 1h
- [ ] 🔴 `POST /api/v1/auth/login` — verify credentials, return `{ accessToken, user }`, set refresh cookie · 1h
- [ ] 🔴 `POST /api/v1/auth/refresh` — validate refresh cookie, rotate token, return new `accessToken` · 1.5h
- [ ] 🔴 `POST /api/v1/auth/logout` — revoke refresh token, clear cookie · 0.5h
- [ ] 🟡 `GET /api/v1/auth/me` — return current user profile from `X-User-Id` header · 0.5h
- [ ] 🟡 `POST /api/v1/auth/forgot-password` · 1.5h
  - [ ] Accept `{ email }`; generate 256-bit `SecureRandom` token; BCrypt hash stored in `password_reset_tokens` with 1 h TTL
  - [ ] Send reset link via SendGrid (link contains raw token as query param)
  - [ ] Always return HTTP 200 regardless of whether email exists (prevents user enumeration)
- [ ] 🟡 `POST /api/v1/auth/reset-password` · 1.5h
  - [ ] Accept `{ token, newPassword }`; hash the incoming token and look up `password_reset_tokens`
  - [ ] Reject if token not found, expired (`expires_at < NOW()`), or `used_at IS NOT NULL`
  - [ ] BCrypt-12 the new password; update `users.password_hash`; set `used_at = NOW()`
  - [ ] Invalidate all existing `refresh_tokens` for the user; return 200
- [ ] 🟡 `POST /api/v1/auth/google` — OAuth2 social login · 2h
  - [ ] Configure `spring-security-oauth2-client` with Google provider
  - [ ] On callback: upsert `User` with `oauth2Provider = GOOGLE`, `oauth2Id`; generate access + refresh tokens
  - [ ] Return same `{ accessToken, user }` shape as `/login`; set HttpOnly refresh cookie
- [ ] 🔴 auth-service `SecurityFilterChain`: permit all (rate limiting + JWT validation live in api-gateway) · 0.5h
- [ ] 🔴 Integration test: `AuthControllerIT` (register → login → `X-User-Id` extracted → refresh → logout) · 2h

### BE-103 · JWT Claims Extractor (all downstream services)
- [ ] 🔴 `JwtClaimsExtractor` bean in each downstream service: reads `X-User-Id` (UUID) and `X-User-Roles` (comma-separated) from request headers · 0.5h per service = 3h total
- [ ] 🔴 `@EnableMethodSecurity` + custom `@PreAuthorize` expressions using extracted role in each service · 0.5h
- [ ] 🔴 Unit test: `JwtClaimsExtractorTest` · 0.5h

### FE-100 · Auth UI
- [ ] 🔴 Login page: email + password form; Zod schema; call `POST /auth/login`; NextAuth `signIn()` · 2h
- [ ] 🔴 Register page: name, email, password, confirm; Zod schema; call `POST /auth/register` · 1.5h
- [ ] 🔴 NextAuth `callbacks.jwt`: store Spring Boot `accessToken`; refresh via `POST /auth/refresh` when < 2 min from expiry · 1.5h
- [ ] 🔴 `middleware.ts`: redirect unauthenticated from `/cart`, `/orders`, `/admin/**` to `/login` · 1h
- [ ] 🔴 Zustand `useAuthStore`: `user`, `isAuthenticated`, `setUser`, `clearUser` · 1h
- [ ] 🔴 React Query hooks: `useLogin`, `useRegister`, `useLogout` · 1h
- [ ] 🔴 Toast on auth errors (wrong password, email taken) · 0.5h
- [ ] 🟡 "Sign in with Google" button · 1h
- [ ] 🟡 Forgot-password page: email input form; call `POST /auth/forgot-password`; show "check your email" confirmation regardless of result · 1h
- [ ] 🟡 Reset-password page (`/reset-password?token=...`): new-password + confirm form; Zod min-8 + complexity; call `POST /auth/reset-password`; redirect to `/login` on success; show error on invalid/expired token · 2h

**AC:** Full register → login → protected route → silent refresh → logout cycle; JWT validated at gateway only.

---

## PHASE 2 — Product Catalog & Inventory

### BE-200 · Category Module (product-service)
- [ ] 🔴 `Category` entity: `id`, `name`, `slug UNIQUE`, `parentId` (self-ref FK), `displayOrder` · 1h
- [ ] 🔴 Flyway `V2__catalog.sql` in product-service · 1h
- [ ] 🔴 `CategoryController`: `GET /api/v1/categories/tree`, `POST`, `PATCH /{id}`, `DELETE /{id}` · 1.5h
- [ ] 🔴 `CategoryService.getTree()` — recursive tree from flat list · 1h
- [ ] 🔴 `@Cacheable("p:category:tree")` + `@CacheEvict` on mutation · 0.5h
- [ ] 🔴 `CategoryMapper` (MapStruct) · 0.5h

### BE-201 · Product Module (product-service)
- [ ] 🔴 `Product` entity: `id`, `name`, `slug UNIQUE`, `description`, `categoryId FK`, `status`, `averageRating DECIMAL(3,2) DEFAULT 0`, `reviewCount INT DEFAULT 0`, `createdAt`, `updatedAt` · 1h
- [ ] 🔴 `ProductVariant` entity: `id`, `productId FK`, `sku UNIQUE`, `price DECIMAL(10,2)`, `attributes JSONB` · 1h
- [ ] 🔴 `ProductImage` entity: `id`, `productId FK`, `url`, `displayOrder` · 0.5h
- [ ] 🔴 `ProductController`: paginated `GET`, `GET /{id}`, `POST` (ADMIN), `PATCH /{id}` (ADMIN), `DELETE /{id}` (ADMIN) · 2h
- [ ] 🔴 `ProductService` — core business logic · 1.5h
  - [ ] Slug generation (lowercase, hyphenated, unique; retry with numeric suffix on collision)
  - [ ] Variant validation (at least one variant required; SKU uniqueness enforced at DB level)
  - [ ] On product creation: call inventory-service REST `POST /api/v1/inventory/init` to seed stock at 0
- [ ] 🔴 `ProductRepository`: JPA queries with `Page<Product>`, filter by category/status/price range · 1.5h
- [ ] 🔴 `@Cacheable("p:product:{id}")`, `@CacheEvict` on mutations · 0.5h
- [ ] 🔴 `ProductMapper` (MapStruct) · 1h
- [ ] 🔴 `@Valid` on all request DTOs; custom `@ValidSlug` constraint · 1h
- [ ] 🔴 DB indexes: `products(slug)`, `products(category_id, status)`, `product_variants(sku)` · 0.5h
- [ ] 🔴 `ReviewCreatedConsumer`: consumes `review.created`, updates `averageRating` + `reviewCount` on `Product` · 1h
- [ ] 🔴 Integration test: `ProductControllerIT` · 2h

### BE-202 · S3 Image Upload (product-service)
- [ ] 🟡 `S3Service.generatePresignedUrl(key, contentType)` — 10 min PUT URL · 1.5h
- [ ] 🟡 `POST /api/v1/products/{id}/images/upload-url` — returns pre-signed URL · 0.5h
- [ ] 🟡 `POST /api/v1/products/{id}/images` — confirm URL after browser upload · 0.5h

### BE-203 · Elasticsearch Search (product-service)
- [ ] 🟡 `spring-data-elasticsearch` dependency + `ElasticsearchConfig` · 1h
- [ ] 🟡 `ProductDocument` (ES index document: id, name, description, categorySlug, price range, averageRating) · 0.5h
- [ ] 🟡 `ProductSearchService.search(query, filters, pageable)` · 1.5h
- [ ] 🟡 `SearchController`: `GET /api/v1/search?q=&category=&minPrice=&maxPrice=&sort=&page=` · 1h
- [ ] 🟡 Outbox-based ES sync · 2h
  - [ ] `ProductService` saves `product.indexed` outbox event on every create / update / delete
  - [ ] `ProductSearchSyncConsumer` inside product-service consumes `product.indexed` and calls ES client
  - [ ] Wrap ES write in Resilience4j circuit breaker (ES unavailability must not block the write path)
- [ ] 🟡 Integration test: `SearchServiceIT` with Testcontainers Elasticsearch · 1.5h

### BE-204 · Inventory Service (full)
- [ ] 🔴 `InventoryItem` entity: `id UUID PK`, `variantId UUID UNIQUE`, `quantity INT`, `reserved INT DEFAULT 0`, `version INT DEFAULT 0` · 0.5h
- [ ] 🔴 `StockReservation` entity: `id UUID PK`, `orderId UUID`, `variantId UUID`, `quantity INT`, `status VARCHAR`, `expiresAt`, `createdAt` · 1h
- [ ] 🔴 Flyway `V2__inventory.sql` in inventory-service · 0.5h
- [ ] 🔴 `InventoryService.initStock(variantId, qty)` — called via REST from product-service on product creation · 0.5h
- [ ] 🔴 `InventoryService.checkAvailability(variantId, qty)` — read-only; returns boolean · 0.5h
- [ ] 🔴 `InventoryService.reserve(orderId, variantId, qty)` · 1.5h
  - [ ] Create `StockReservation` (status = PENDING, `expiresAt = NOW() + 30 min`)
  - [ ] Use JPA `@Version` optimistic locking on `InventoryItem`; catch `OptimisticLockException` → retry or 409
  - [ ] Throw 409 if `quantity - reserved < qty` (insufficient available stock)
- [ ] 🔴 `InventoryService.release(orderId)` — set PENDING reservations → RELEASED; `reserved -= qty`; available increases · 1h
- [ ] 🔴 `InventoryService.commit(orderId)` — set PENDING reservations → COMMITTED; `quantity -= qty`; `reserved -= qty` · 1h
- [ ] 🔴 Internal REST: `GET /api/v1/inventory/{variantId}/availability`, `POST /api/v1/inventory/reserve`, `POST /api/v1/inventory/release`, `POST /api/v1/inventory/init` · 1.5h
- [ ] 🔴 Admin REST: `GET /api/v1/admin/inventory`, `PATCH /api/v1/admin/inventory/{variantId}` · 1h
- [ ] 🔴 `PaymentCapturedConsumer`: consumes `payment.captured` → `commit(orderId)` (idempotent) · 1h
- [ ] 🔴 `PaymentFailedConsumer`: consumes `payment.failed` → `release(orderId)` (idempotent) · 0.5h
- [ ] 🔴 `OrderCancelledConsumer`: consumes `order.cancelled` → `release(orderId)` (idempotent) · 0.5h
- [ ] 🔴 `LowStockPublisher`: after each stock mutation, if `quantity - reserved < 5`, save `inventory.low` outbox event · 0.5h
- [ ] 🔴 `OutboxPoller` in inventory-service (**ShedLock-guarded**) · 0.5h
- [ ] 🔴 Scheduled cleanup (**ShedLock-guarded**): purge RELEASED/COMMITTED reservations > 7 days; auto-release PENDING past `expiresAt` · 1h
- [ ] 🔴 Idempotent consumers via `processed_events` table · 0.5h
- [ ] 🔴 DB indexes: `inventory_items(variant_id)`, `stock_reservations(order_id)`, `stock_reservations(expires_at)` · 0.5h
- [ ] 🔴 Integration test: `InventoryReserveIT` (concurrent reservation — optimistic lock catches oversell) · 2h
- [ ] 🔴 Integration test: `InventoryConsumerIT` (PaymentCaptured commits, PaymentFailed releases) · 1h

**AC:** Concurrent reserve calls for last unit of stock — only one succeeds; payment.captured commits reservation and decrements quantity.

---

## PHASE 3 — Cart & Checkout

### BE-300 · Cart Service (Redis — no JPA, no Flyway)
- [ ] 🔴 Redis `LettuceConnectionFactory` config; `RedisTemplate<String, String>` bean with JSON serialization · 0.5h
- [ ] 🔴 `CartController`: `GET /api/v1/cart`, `POST /items`, `PATCH /items/{variantId}`, `DELETE /items/{variantId}`, `POST /coupon` · 1.5h
- [ ] 🔴 `CartService.getOrCreateKey()` — resolve Redis key: `cart:user:{userId}` (JWT) or `cart:session:{sessionId}` (cookie) · 0.5h
- [ ] 🔴 `CartService.addItem()`: call product-service REST (validate variant, snapshot `productName`, `sku`, `currentPrice`); call inventory-service REST (availability check); refuse add if out of stock; `HSET cart:{key} {variantId} {json}` + `EXPIRE 30d` · 1.5h
- [ ] 🔴 `CartService.getCart()`: `HGETALL cart:{key}`; re-snapshot prices via **batch endpoint** `POST /api/v1/products/variants/batch` (single call instead of N individual calls); reset TTL · 1h
- [ ] 🔴 **Implement batch endpoint** `POST /api/v1/products/variants/batch` in product-service: accepts list of `variantId`s, returns current price + name + SKU for each · 1h
- [ ] 🔴 `CartService.updateQuantity()` / `removeItem()`: validate new quantity against availability · 0.5h
- [ ] 🔴 `CartService.merge(sessionKey, userId)`: copy all fields from guest hash to user hash; `DEL` guest key · 1h
- [ ] 🔴 `CartService.clear(userId)`: `DEL cart:user:{userId}` — called by order-service `PaymentCapturedConsumer` (not at order creation) · 0.25h
- [ ] 🔴 `CartService.applyCoupon(couponCode)`: call product-service REST to validate + fetch discount; store `couponCode` + `discountAmount` fields in cart hash · 1h
- [ ] 🔴 WebClient → product-service; WebClient → inventory-service; both with Resilience4j (circuit breaker + retry + bulkhead) · 1h
- [ ] 🔴 Integration test: `CartControllerIT` (add, update, delete, merge, price re-snapshot via batch, coupon apply) · 2h

### BE-301 · Order Service
- [ ] 🔴 `Order` entity: `id UUID PK`, `userId UUID`, `status VARCHAR`, `totalAmount DECIMAL(10,2)`, `discountAmount DECIMAL(10,2)`, `shippingAddress JSONB`, `createdAt`, `updatedAt` · 1h
- [ ] 🔴 `OrderItem` entity: `id UUID PK`, `orderId FK`, `variantId UUID`, **`productId UUID`** (for verified-purchase lookups by review-service), `productName VARCHAR` (snapshot), `sku VARCHAR` (snapshot), `quantity INT`, `unitPrice DECIMAL(10,2)` (snapshot) · 0.5h
- [ ] 🔴 `OrderStatus` enum state machine: `PENDING → PAID → PROCESSING → SHIPPED → DELIVERED | CANCELLED` · 0.5h
- [ ] 🔴 Flyway `V2__orders.sql` in order-service (include `idempotency_keys` table: `key_hash VARCHAR(64) PK`, `response_body JSONB`, `created_at`, `expires_at DEFAULT NOW() + INTERVAL '24 hours'`) · 0.5h
- [ ] 🔴 `OrderController`: `POST /api/v1/orders` (accepts `Idempotency-Key` header), `GET /api/v1/orders` (paginated), `GET /{id}`, `PATCH /{id}/cancel` · 1.5h
- [ ] 🔴 `OrderService.createFromCart()` — transactional checkout orchestration · 3h
  - [ ] Check `Idempotency-Key` header: SHA-256 hash lookup in `idempotency_keys`; return cached 201 if duplicate
  - [ ] Call cart-service REST → fetch cart contents + coupon discount; reject if cart is empty
  - [ ] Call product-service REST → snapshot `productName`, `sku`, `unitPrice` per variant (point-in-time)
  - [ ] Call inventory-service REST `POST /api/v1/inventory/reserve` → propagate 409 to client immediately if insufficient stock
  - [ ] Call product-service REST → claim coupon (atomic `current_uses` increment via DB update-with-check)
  - [ ] Persist `Order` + `OrderItem`s (with `productId` snapshot for verified-purchase) + `idempotency_keys` row — all in one `@Transactional` block
  - [ ] Save `order.created` outbox event (`partition_key = orderId`) in same transaction
  - [ ] **Cart is NOT cleared here** — `PaymentCapturedConsumer` clears it after `payment.captured`
- [ ] 🔴 `PaymentCapturedConsumer`: consumes `payment.captured` → transition `PENDING` → `PAID`; call cart-service REST to clear cart (best-effort); save `order.status.updated` outbox event · 1h
- [ ] 🔴 Abandoned order cleanup: **ShedLock-guarded** `@Scheduled(cron = "0 */5 * * * *")` — cancel PENDING orders older than 30 min with no captured payment; publish `order.cancelled` outbox event (inventory-service consumes to release reservations); cart is NOT cleared · 1.5h
- [ ] 🔴 Scheduled cleanup: purge expired `idempotency_keys` rows daily (ShedLock-guarded) · 0.25h
- [ ] 🔴 `@EnableJpaAuditing` + `@CreatedDate`, `@LastModifiedDate` · 0.25h
- [ ] 🔴 DB indexes: `orders(user_id, created_at)`, `orders(status)`, `orders(created_at)` (cleanup job), `order_items(product_id)` (verified-purchase lookups) · 0.5h
- [ ] 🔴 `OutboxPoller` in order-service (ShedLock-guarded) · 0.5h
- [ ] 🔴 Integration test: `OrderServiceIT` (create → cancel; insufficient stock 409; idempotency-key dedup; abandoned order cleanup) · 2h

### BE-302 · Payment Service
- [ ] 🔴 Add `stripe-java` dependency · 0.25h
- [ ] 🔴 `StripeConfig` — load secret key from Secrets Manager / env · 0.5h
- [ ] 🔴 `Payment` entity: `id UUID PK`, `orderId UUID UNIQUE`, `stripePaymentIntentId VARCHAR UNIQUE`, `status VARCHAR`, `amount DECIMAL(10,2)`, `createdAt`, `updatedAt` · 0.5h
- [ ] 🔴 `Refund` entity: `id UUID PK`, `paymentId FK`, `stripeRefundId VARCHAR`, `amount`, `status`, `createdAt` · 0.5h
- [ ] 🔴 Flyway `V2__payments.sql` in payment-service · 0.5h
- [ ] 🔴 `POST /api/v1/payments/intent`: call order-service REST (verify order exists and is PENDING); create Stripe `PaymentIntent`; return `{ clientSecret, paymentId }` · 1.5h
- [ ] 🔴 `POST /api/v1/payments/webhook`: verify `Stripe-Signature` (bypass API Gateway JWT filter — configured in gateway route) · 1h
- [ ] 🔴 Webhook handler: `payment_intent.succeeded` · 1h
  - [ ] Verify `Stripe-Signature` header (reject if invalid)
  - [ ] Record `Payment(CAPTURED)` in DB
  - [ ] Save `payment.captured` outbox event (`partition_key = orderId`)
- [ ] 🔴 Webhook handler: `payment_intent.payment_failed` · 0.5h
  - [ ] Record `Payment(FAILED)` in DB
  - [ ] Save `payment.failed` outbox event (`partition_key = orderId`)
- [ ] 🔴 WebClient → order-service with Resilience4j · 0.5h
- [ ] 🔴 `OutboxPoller` in payment-service · 0.5h
- [ ] 🔴 Integration test: `PaymentWebhookIT` (mock Stripe signature; verify outbox events saved) · 1.5h

### BE-303 · Transactional Outbox (all event-publishing services)
- [ ] 🔴 `OutboxEvent` entity + Flyway migration in each publishing service (order, payment, inventory, review, product) · 0.5h per service = 2.5h
  - [ ] Columns: `id UUID PK`, `topic VARCHAR`, `partition_key VARCHAR`, `payload JSONB`, `published_at TIMESTAMP NULL`, `created_at TIMESTAMP`
  - [ ] `partition_key` = `orderId` for saga events; `productId` for catalog events
  - [ ] Flyway migration per service (e.g. `V3__outbox_events.sql`)
- [ ] 🔴 **ShedLock-guarded** `OutboxPoller` per service (`@Scheduled(fixedDelay = 2000)`) · 0.5h per service = 2.5h
  - [ ] Query: `SELECT * FROM outbox_events WHERE published_at IS NULL ORDER BY created_at ASC LIMIT 100 FOR UPDATE SKIP LOCKED`
  - [ ] Publish each row to Kafka using `partition_key` as the message key
  - [ ] Mark `published_at = NOW()` after successful publish
  - [ ] `LIMIT 100` prevents memory spikes during Kafka outages
- [ ] 🔴 Add ShedLock to each service that has `@Scheduled` jobs · 0.25h per service = 1.25h
  - [ ] Add `net.javacrumbs.shedlock:shedlock-spring` + `shedlock-provider-jdbc-template` to `pom.xml`
  - [ ] Flyway migration for `shedlock` table per service
  - [ ] Annotate all `@Scheduled` methods with `@SchedulerLock`
- [ ] 🔴 Idempotent consumer pattern per consuming service · 0.5h per service = 2h
  - [ ] `ProcessedEvent` table: `event_id UUID PK`, `topic VARCHAR`, `processed_at TIMESTAMP`
  - [ ] Check `processed_events` before acting; insert with `event_id` (PRIMARY KEY constraint enforces uniqueness)
  - [ ] Catch `DataIntegrityViolationException` on duplicate insert as secondary TOCTOU guard
  - [ ] Flyway migration per consuming service
- [ ] 🟡 Dead-letter queue: route failed messages to `<topic>.dlq`; admin replay `POST /api/v1/admin/dlq/replay` per service · 1.5h

### BE-304 · Inter-Service REST Clients
- [ ] 🔴 `WebClientConfig` bean per service with base URL from env, `connectTimeout` 2 s, `readTimeout` 5 s · 0.25h per service
- [ ] 🔴 Resilience4j `CircuitBreakerConfig` + `RetryConfig` (exponential backoff, 3 attempts, jitter) on each WebClient · 0.5h per client
- [ ] 🔴 Bulkhead: dedicated virtual-thread executor per downstream service · 0.5h per service
- [ ] 🔴 Inter-service WebClient clients — implement each client with Resilience4j · see estimates below
  - [ ] cart-service → product-service: variant validation + price snapshot · 1h
  - [ ] cart-service → inventory-service: availability check · 0.5h
  - [ ] cart-service → product-service: coupon validation · 0.5h
  - [ ] order-service → cart-service: fetch cart contents · 0.5h
  - [ ] order-service → product-service: price / name / SKU snapshot · 0.5h
  - [ ] order-service → inventory-service: reserve stock · 0.5h
  - [ ] order-service → inventory-service: release stock (on cancel / cleanup) · 0.25h
  - [ ] payment-service → order-service: verify order is PENDING · 0.5h
  - [ ] review-service → order-service: verify DELIVERED purchase · 0.5h
- [ ] 🔴 Integration test per client: circuit breaker opens on upstream 5xx · 0.5h per client = 3h

### FE-300 · Cart UI
- [ ] 🔴 Zustand `useCartStore`: `items`, `addItem`, `removeItem`, `updateQuantity`, `clearCart` · 1.5h
- [ ] 🔴 `useCart` React Query hook: `GET /api/v1/cart`, optimistic mutations · 1.5h
- [ ] 🔴 Cart drawer (ShadCN `<Sheet>`): line items, quantity controls, subtotal, checkout button · 2h
- [ ] 🔴 Cart page (`/cart`): full layout with order summary panel · 1.5h
- [ ] 🔴 Optimistic UI: item count updates instantly in navbar badge · 0.5h
- [ ] 🔴 Stock validation: disable "+" if at max stock; show "Out of stock" badge · 1h

### FE-301 · Checkout UI
- [ ] 🔴 Multi-step checkout layout (`/checkout`) · 1h
- [ ] 🔴 Step 1: Shipping address form (React Hook Form + Zod); save to session state · 2h
- [ ] 🔴 Step 2: `POST /api/v1/orders` (create order); then `POST /api/v1/payments/intent`; render Stripe `<PaymentElement>` · 2h
- [ ] 🔴 Step 3: order summary; "Place Order" → `stripe.confirmPayment(clientSecret)` · 1.5h
- [ ] 🔴 Success redirect to `/orders/[id]?success=true` with confirmation banner · 0.5h
- [ ] 🔴 Error handling: 409 from order-service (out of stock) → toast; declined card → Stripe error message · 0.5h

### FE-302 · Orders UI
- [ ] 🔴 Order history page (`/orders`): status badge, date, total · 1.5h
- [ ] 🔴 Order detail page (`/orders/[id]`): items (with snapshots), shipping, payment info, status timeline · 2h
- [ ] 🔴 Cancel order button (status = PENDING only) · 0.5h

**AC:** Guest and authenticated checkout; Stripe test cards; out-of-stock returns 409; order confirmation email arrives after `payment.captured` (not at order creation).

---

## PHASE 4 — Admin & Notifications

### BE-400 · Admin Order Endpoints (order-service)
- [ ] 🔴 `GET /api/v1/admin/orders` — all orders, filter by status/date/user, paginated · 1h
- [ ] 🔴 `PATCH /api/v1/admin/orders/{id}/status` — advance status; no backwards transitions; save `order.status.updated` outbox event · 1h
- [ ] 🔴 `POST /api/v1/admin/orders/{id}/refund` — Stripe refund via payment-service REST · 1.5h
- [ ] 🔴 Admin inventory (inventory-service): `GET /api/v1/admin/inventory`, `PATCH /api/v1/admin/inventory/{variantId}` (publish `inventory.low` if threshold crossed) · 1h

### BE-401 · Notification Service
- [ ] 🔴 SendGrid dependency + `SendGridConfig` (key from Secrets Manager) · 0.5h
- [ ] 🔴 `ProcessedEvent` table + Flyway `V2__processed_events.sql` in notification-service · 0.5h
- [ ] 🔴 Kafka consumers (all idempotent via `processed_events`) · 3.5h total
  - [ ] `PaymentCapturedConsumer` → send order confirmation email (triggered by payment, not by order creation) · 1h
  - [ ] `OrderStatusUpdatedConsumer` → send status-change email (include new status in SendGrid template) · 1h
  - [ ] `OrderCancelledConsumer` → send cancellation email · 0.5h
  - [ ] `PaymentFailedConsumer` → send payment failure alert to customer · 0.5h
  - [ ] `InventoryLowConsumer` → send low-stock alert email to admin · 0.5h
- [ ] 🟡 HTML email templates via SendGrid template API (order receipt, shipping notification, cancellation) · 2h
- [ ] 🟡 Firebase push notification on `order.status.updated` · 2h
- [ ] 🟡 Dead-letter queue handling in notification-service · 1h

### FE-400 · Admin Dashboard
- [ ] 🔴 `/admin/dashboard`: KPI cards (revenue today, orders today, low-stock count) · 2h
- [ ] 🔴 Recharts line chart: daily revenue for last 30 days · 1.5h
- [ ] 🔴 Recent orders table (last 10, clickable rows) · 1h

### FE-401 · Admin Orders
- [ ] 🔴 `/admin/orders`: filterable data table (status, date range, email search) · 2h
- [ ] 🔴 Order detail drawer: view items (with snapshots), update status, trigger refund · 2h

### FE-402 · Admin Inventory
- [ ] 🔴 `/admin/inventory`: stock levels table; low-stock rows highlighted in red · 1.5h
- [ ] 🔴 Inline quantity edit with optimistic update · 1h

**AC:** Admin updates order status; `order.status.updated` fires → email arrives; confirmation email triggered by `payment.captured`; low-stock alert fires when stock drops below threshold.

---

## PHASE 5 — Reviews & Wishlist

### BE-500 · Review Service (separate service)
- [ ] 🟡 `Review` entity: `id UUID PK`, `productId UUID`, `userId UUID`, `orderId UUID`, `rating SMALLINT CHECK(1..5)`, `body TEXT`, `status VARCHAR`, `verifiedPurchase BOOLEAN DEFAULT FALSE`, `createdAt` · 1h
- [ ] 🟡 Flyway `V2__reviews.sql` in review-service · 0.5h
- [ ] 🟡 `POST /api/v1/products/{id}/reviews` — create review with verified-purchase gate · 2h
  - [ ] Call order-service REST `GET /api/v1/orders?userId={userId}&productId={productId}&status=DELIVERED`
  - [ ] Set `verifiedPurchase = true` if a matching DELIVERED order is found
  - [ ] Persist `Review` (status = PENDING, awaiting admin approval)
  - [ ] Save `review.created` outbox event (`partition_key = productId`)
- [ ] 🟡 `GET /api/v1/products/{id}/reviews` — paginated, only APPROVED · 0.5h
- [ ] 🟡 `PATCH /api/v1/admin/reviews/{id}/status` — approve / reject · 0.5h
- [ ] 🟡 `OutboxPoller` + `processed_events` table in review-service · 0.5h
- [ ] 🟡 WebClient → order-service with Resilience4j · 0.5h
- [ ] 🟡 `ReviewCreatedConsumer` in product-service: recalculate `averageRating`, `reviewCount` on `Product`, evict `p:product:{id}` cache · 1h

### BE-501 · Wishlist & Coupons (product-service)
- [ ] 🟡 `Wishlist` entity: composite PK (`userId UUID`, `productId FK`), `createdAt` · 0.5h
- [ ] 🟡 `Coupon` entity: `code VARCHAR UNIQUE`, `discountType ENUM(PERCENT, FIXED)`, `value DECIMAL`, `maxUses INT`, `usedCount INT DEFAULT 0`, `expiresAt` · 1h
- [ ] 🟡 Flyway `V3__wishlist_coupons.sql` in product-service · 0.5h
- [ ] 🟡 `WishlistController`: `POST /api/v1/wishlist/{productId}`, `DELETE`, `GET /api/v1/wishlist` · 1h
- [ ] 🟡 `CouponController`: `POST /api/v1/admin/coupons` (admin create), `GET /api/v1/coupons/validate?code=` (called by cart-service) · 1h
- [ ] 🟢 cart-service: `CartService.applyCoupon()` calls product-service REST `GET /api/v1/coupons/validate`; stores discount in Redis cart hash; coupon use count incremented on order creation · 1.5h
- [ ] 🟢 `POST /api/v1/cart/coupon` endpoint in cart-service · 0.5h

### FE-500 · Reviews UI
- [ ] 🟡 Star rating input widget + review form on product detail page · 2h
- [ ] 🟡 Review list: star display, date, "Verified Purchase" badge · 1.5h
- [ ] 🟡 Pagination for reviews · 0.5h

### FE-501 · Wishlist & Coupons UI
- [ ] 🟡 Heart icon on `ProductCard`; toggle wishlist membership · 1h
- [ ] 🟡 `/wishlist` page: saved products list; "Move to Cart" action · 1.5h
- [ ] 🟢 Coupon code input in cart; displays discount amount on apply · 1h

---

## PHASE 6 — Hardening

### BE-600 · Performance, Resilience & Security
- [ ] 🔴 Per-service JaCoCo: `minimum-ratio = 0.80`; fail CI if not met · 0.5h per service = 4h
- [ ] 🔴 Resilience4j on all inter-service WebClient calls (see BE-304): tune `slidingWindowSize`, `failureRateThreshold`, `waitDurationInOpenState` based on load test results · 2h
- [ ] 🔴 Resilience4j circuit breakers on Stripe client (payment-service) and SendGrid client (notification-service) · 1h
- [ ] 🔴 Resilience4j circuit breaker on Elasticsearch writes (product-service) · 0.5h
- [ ] 🔴 Per-service HikariCP tuning: `maximum-pool-size = (vCPU × 2) + 1`; verify under load · 1h
- [ ] 🔴 GZIP compression per service (`server.compression.enabled=true`, `min-response-size=1024`) · 0.25h
- [ ] 🔴 HTTP cache headers: `Cache-Control`, `ETag` on public GET endpoints in product-service · 1h
- [ ] 🔴 Timeouts: `connectTimeout` + `readTimeout` on all WebClient instances; all Stripe/SendGrid/S3 HTTP clients · 0.5h
- [ ] 🔴 Per-service DB index audit: `EXPLAIN ANALYZE` on 10 most common queries; add missing indexes · 2h
- [ ] 🔴 Kafka consumer lag alert: Grafana alert if any consumer group lags > 1 000 messages · 0.5h
- [ ] 🔴 OWASP Top 10 self-review checklist · 2h
  - [ ] A01 Broken Access Control: verify all endpoints enforce `@PreAuthorize`; no IDOR gaps
  - [ ] A02 Cryptographic Failures: confirm BCrypt-12, RS256 JWT, HTTPS everywhere, no secrets in logs
  - [ ] A03 Injection: confirm all JPA queries use parameterised bindings; no native query string concat
  - [ ] A04 Insecure Design: review saga failure paths and idempotency edge cases
  - [ ] A05 Security Misconfiguration: confirm no actuator endpoints exposed publicly; no default passwords
  - [ ] A08 Insecure Deserialization: confirm Jackson `@JsonIgnoreProperties(ignoreUnknown = true)` on all consumers

### FE-600 · Performance & SEO
- [ ] 🔴 Replace all `<img>` with `next/image`; configure `remotePatterns` in `next.config.js` · 1h
- [ ] 🔴 `next/font` for all font imports · 0.5h
- [ ] 🔴 Bundle analysis: `ANALYZE=true npm run build`; trim largest chunks · 2h
- [ ] 🔴 Product page: `application/ld+json` structured data (Product, BreadcrumbList, AggregateRating) · 1.5h
- [ ] 🔴 `app/sitemap.ts` generating sitemap for all product slugs · 1h
- [ ] 🔴 `app/robots.ts` · 0.25h
- [ ] 🔴 Playwright E2E test suite · 3h
  - [ ] Register new user account
  - [ ] Browse product catalog and open a product detail page
  - [ ] Add item to cart; verify cart badge updates
  - [ ] Complete checkout with Stripe test card `4242 4242 4242 4242`
  - [ ] Assert order confirmation page and confirmation email delivery (via SendGrid sandbox)
- [ ] 🔴 Core Web Vitals audit on staging; target LCP < 2.5 s · 1h

### INFRA-600 · Production Infrastructure
- [ ] 🔴 Terraform / CDK — provision core AWS infrastructure · 6h
  - [ ] One ECS Fargate task definition + service per microservice; independent auto-scaling target tracking policy
  - [ ] One RDS PostgreSQL 15 Multi-AZ instance per service (separate security group, private subnet)
  - [ ] 3 dedicated ElastiCache Redis clusters: `redis-ratelimit` (noeviction), `redis-cache` (allkeys-lru), `redis-cart` (noeviction + AOF)
  - [ ] MSK Kafka cluster (multi-AZ, auto-scaling storage)
  - [ ] S3 bucket for product images + CloudFront distribution
  - [ ] ACM public certificate for api-gateway ALB; ACM Private CA for mTLS certificates
- [ ] 🔴 **AWS App Mesh** — mTLS for all service-to-service calls · 2h
  - [ ] Deploy Envoy sidecar proxy per ECS task definition
  - [ ] Issue unique X.509 certificate per ECS task via ACM Private CA
  - [ ] Configure Envoy to validate caller CN against per-service allow-list
  - [ ] Verify: a curl from outside the mesh to an internal service port is rejected
- [ ] 🔴 AWS Cloud Map: register each service; internal ALB per service for service-to-service DNS resolution · 1.5h
- [ ] 🔴 AWS Secrets Manager: per-service secret (DB credentials, Stripe/SendGrid keys); **auth-service alone** holds RSA private key; each service accesses only its own secret · 1h
- [ ] 🔴 Per-service GitHub Actions canary deploy workflow · 3h
  - [ ] On merge to `main`: build JAR → Docker image → push to ECR
  - [ ] ECS rolling update to staging; wait for service stable
  - [ ] Run Playwright E2E smoke tests against staging
  - [ ] Canary prod: shift 10 % traffic → observe 1 h → 50 % → observe 1 h → 100 %
  - [ ] Auto-rollback if error rate exceeds 1 % during canary window
- [ ] 🔴 Grafana dashboards per service: request rate, P95 latency, error rate, cache hit rate, JVM heap, Kafka consumer lag, outbox depth · 2h
- [ ] 🔴 Grafana alerts: PagerDuty/Slack on error rate > 1 % or P95 > 500 ms per service · 1h
- [ ] 🔴 Readiness probe: `GET /actuator/health/readiness`; liveness probe: `GET /actuator/health/liveness` per service · 0.5h
- [ ] 🔴 Graceful shutdown per service: `server.shutdown=graceful`, `spring.lifecycle.timeout-per-shutdown-phase=30s` · 0.25h

---

## PHASE 7 — Launch

- [ ] 🔴 Per-service staging smoke test with production-like data (seed scripts) · 2h
  - [ ] Write seed script per service (users, products, inventory, orders)
  - [ ] Run full happy-path smoke test: register → browse → add to cart → checkout → confirm
- [ ] 🔴 k6 load test — **5 000 concurrent users** · 2h
  - [ ] Write k6 script covering: product listing, product detail, add to cart, checkout, order history
  - [ ] Run against staging; assert P95 < 300 ms for all endpoints
  - [ ] Document bottlenecks found and fixes applied
- [ ] 🔴 Production rollout per service — **10 % → 25 % → 50 % → 100 %** · 2h
  - [ ] Shift 10 % traffic; observe Grafana dashboards for 1 h
  - [ ] Shift 25 %; observe 1 h; verify error rate < 0.5 %
  - [ ] Shift 50 %; observe 1 h; verify P95 < 300 ms
  - [ ] Shift 100 %; monitor 24 h post-launch
- [ ] 🔴 Monitor Grafana dashboards for 24 h post-launch · ongoing
- [ ] 🟡 Hotfix process documented (per-service rollback procedure) · 0.5h
- [ ] 🟡 Runbooks · 2h
  - [ ] Per-service DB failover (RDS Multi-AZ promotion procedure)
  - [ ] Stripe webhook replay (re-send from Stripe dashboard)
  - [ ] DLQ message replay (`POST /api/v1/admin/dlq/replay`)
  - [ ] ECS scale-out (manual desired-count override)
  - [ ] Cloud Map DNS failure (health check override + re-registration)
- [ ] 🟢 Roadmap doc: vendor multi-tenancy, recommendation engine (ML), mobile app (React Native) · 1h

---

## Dependency Map (critical path)

```
INFRA-000 ──► INFRA-001 (api-gateway)
BE-000 (poly-repo scaffold)
          │
          ┌───────────────────┤
          ▼                   ▼
   INFRA-001             BE-100 ──► BE-101 ──► BE-102
(gateway JWT on)                         │
                                         ▼
FE-000 ──► FE-100 ──────────────► BE-103 (claims extractor, all services)
               │
               ▼
         BE-200 ──► BE-201 ──► BE-203 (search)
               │
         BE-204 (inventory-service full)
               │
         BE-300 (cart, Redis) ──► BE-304 (inter-service clients)
               │                        │
               ▼                        ▼
         BE-301 (order) ──► BE-302 (payment) ──► BE-303 (outbox per service)
               │
         FE-300 ──► FE-301 ──► FE-302
               │
         BE-400 ──► BE-401 (notification, correct consumers)
               │
         BE-500 (review-service) ──► BE-501 (wishlist/coupons)
               │
         BE-600 / FE-600 / INFRA-600
```

---

## Definition of Done (per task)

1. Code reviewed and approved (or self-reviewed for solo dev)
2. Unit tests written and passing
3. Integration / E2E test passing where required
4. No new Checkstyle / ESLint violations
5. No new Trivy HIGH/CRITICAL vulnerabilities
6. Acceptance criteria in this file explicitly verified
7. Feature flagged behind env var if incomplete (no broken features in `main`)
