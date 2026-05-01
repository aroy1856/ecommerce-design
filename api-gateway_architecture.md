# API Gateway — Service Architecture

## Overview

Spring Cloud Gateway (reactive, Netty-based) — the single entry point for all external traffic. Handles JWT validation, routing, rate limiting, TLS termination, CORS, and security response headers. Has no database, no JPA, and no business logic.

- **Port**: 8080 (public-facing ALB)
- **Module**: `api-gateway`
- **Main class**: `com.ecommerce.gateway.ApiGatewayApplication`

---

## Responsibilities

| Concern | Mechanism |
|---------|-----------|
| JWT validation | `JwtGlobalFilter` (pre-filter, highest precedence) |
| Routing | `RouteLocatorConfig` — path-prefix → upstream service |
| Rate limiting | Redis token bucket via `RequestRateLimiter` GatewayFilter |
| Security headers | `SecurityHeadersResponseFilter` (post-filter) |
| CORS | `CorsWebFilter` — explicit `allowedOrigins` per environment |
| Auth bypass | `/api/v1/auth/**`, public GETs, `/api/v1/payments/webhook` skip JWT filter |

---

## Module Structure

```
api-gateway/src/main/java/com/ecommerce/gateway/
├── ApiGatewayApplication.java
├── config/
│   ├── RouteLocatorConfig.java          # RouteLocator bean — full routing table
│   ├── RedisRateLimiterConfig.java      # KeyResolver beans (IP + user)
│   ├── CorsConfig.java                  # CorsWebFilter with env-specific origins
│   └── SecurityConfig.java             # WebFlux SecurityConfig — permit all (gateway delegates)
├── filter/
│   ├── JwtGlobalFilter.java             # GlobalFilter + Ordered (highest precedence)
│   └── SecurityHeadersResponseFilter.java # GlobalFilter (post — adds response headers)
└── util/
    └── JwtUtil.java                     # Validates token; extracts sub + roles (jjwt)
```

---

## JWT Validation Flow (`JwtGlobalFilter`)

```
Incoming request
    │
    ├─ Path in bypass list? (auth/**, public GET, /payments/webhook)
    │       └─ YES → chain.filter(exchange) — skip
    │
    ├─ Authorization: Bearer <token> present?
    │       └─ NO  → 401 Unauthorized
    │
    ├─ JwtUtil.validate(token)
    │       └─ FAIL (expired / bad sig / wrong issuer) → 401 Unauthorized
    │
    ├─ Extract sub (userId), roles
    ├─ Mutate ServerWebExchange — add headers:
    │       X-User-Id:    <userId UUID>
    │       X-User-Roles: ROLE_CUSTOMER,ROLE_ADMIN  (comma-separated)
    ├─ Strip original Authorization header before forwarding
    └─ chain.filter(mutatedExchange)
```

`JwtGlobalFilter` implements `Ordered` and returns `Ordered.HIGHEST_PRECEDENCE` so it runs before any route-specific filters.

`JwtUtil` fetches the public key from auth-service's `GET /.well-known/jwks.json` endpoint (cached with 5-minute TTL, re-fetched on `kid` miss). No shared secret is needed in the gateway.

---

## Routing Table (`RouteLocatorConfig`)

| Route ID | Path Predicate | Upstream (Cloud Map DNS) | Notes |
|----------|---------------|--------------------------|-------|
| `auth-route` | `/api/v1/auth/**` | `http://auth.internal:8081` | JWT bypass |
| `product-route` | `/api/v1/products/**`, `/api/v1/categories/**` | `http://product.internal:8082` | |
| `search-route` | `/api/v1/search/**` | `http://product.internal:8082` | JWT bypass on GET |
| `inventory-route` | `/api/v1/inventory/**` | `http://inventory.internal:8083` | ADMIN only |
| `cart-route` | `/api/v1/cart/**` | `http://cart.internal:8084` | Guest GET bypass |
| `order-route` | `/api/v1/orders/**` | `http://order.internal:8085` | |
| `payment-route` | `/api/v1/payments/**` | `http://payment.internal:8086` | Webhook bypass |
| `review-route` | `/api/v1/reviews/**` | `http://review.internal:8087` | GET bypass |
| `wishlist-route` | `/api/v1/wishlist/**` | `http://product.internal:8082` | |
| `admin-route` | `/api/v1/admin/**` | Routes to respective service | ADMIN only |

Each route applies the `RequestRateLimiter` GatewayFilter with the appropriate rate-limit tier.

---

## Rate Limiting (`RedisRateLimiterConfig`)

Three `KeyResolver` beans + matching `RedisRateLimiter` instances:

| Tier | Endpoint match | Limit | KeyResolver |
|------|---------------|-------|-------------|
| `authRateLimiter` | `/api/v1/auth/**` | 5 req/min per IP | `remoteAddr` |
| `publicRateLimiter` | Public GETs | 100 req/min per IP | `remoteAddr` |
| `userRateLimiter` | Authenticated endpoints | 1 000 req/min per user | `X-User-Id` header |
| `orderRateLimiter` | `POST /api/v1/orders` | 10 req/min per user | `X-User-Id` header |
| `paymentRateLimiter` | `POST /api/v1/payments/intent` | 10 req/min per user | `X-User-Id` header |
| `reviewRateLimiter` | `POST /api/v1/reviews` | 5 req/min per user | `X-User-Id` header |

Redis key pattern: `rl:{tier}:{key}` (token bucket counters stored in dedicated `redis-ratelimit` cluster with `noeviction` policy — rate-limit counters must never be evicted).

---

## Security Response Headers (`SecurityHeadersResponseFilter`)

Added on every response (post-filter):

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Content-Security-Policy: default-src 'self'; img-src 'self' data: https://cdn.ecommerce.com
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), microphone=()
```

---

## Dependencies & Configuration

### `application.yml` keys

```yaml
spring:
  cloud:
    gateway:
      routes: []  # programmatic via RouteLocatorConfig bean

jwt:
  secret: ${JWT_SECRET}
  issuer: ecommerce-service

redis:
  url: ${REDIS_URL}

services:
  auth:     http://auth.internal:8081
  product:  http://product.internal:8082
  inventory: http://inventory.internal:8083
  cart:     http://cart.internal:8084
  order:    http://order.internal:8085
  payment:  http://payment.internal:8086
  review:   http://review.internal:8087
  notification: http://notification.internal:8088
```

### Environment Variables

| Variable | Purpose |
|----------|---------|
| `AUTH_SERVICE_JWKS_URL` | URL for `/.well-known/jwks.json` (RS256 public key) |
| `REDIS_RATELIMIT_URL` | Dedicated rate-limiting Redis connection |
| `SERVICE_*_URL` | Overrides for local / staging routing |
| `ALLOWED_ORIGINS` | Comma-separated CORS origins |

---

## No-JPA / No-Kafka Guarantee

The `api-gateway` module must **not** include `spring-boot-starter-data-jpa` or Kafka dependencies. The only persistence dependency is `spring-boot-starter-data-redis-reactive` (for rate limiting, connecting to `redis-ratelimit` cluster). Violations should be caught by a `pom.xml` `<exclusion>` enforcement rule.

---

## Health & Observability

- `GET /actuator/health/readiness` — checks Redis connectivity
- `GET /actuator/health/liveness` — always UP if process is alive
- Access log: structured JSON via Logback, includes `traceId` from `traceparent` header
- Distributed tracing: `traceparent` header propagated downstream unchanged
- Metrics: request count + latency per route label via Micrometer → Prometheus
