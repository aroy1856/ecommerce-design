# Poly-Repo Strategy — E-Commerce Platform

## Repository Breakdown

Instead of one mono-repo with Maven multi-module, we'll have **12 separate repositories**:

| # | Repository | Contents | Language |
|---|-----------|----------|----------|
| 1 | `ecommerce-common` | Shared Kafka event POJOs, `PageResponse<T>`, error DTOs | Java (library JAR) |
| 2 | `ecommerce-api-gateway` | Spring Cloud Gateway, JWT filter, rate limiter | Java |
| 3 | `ecommerce-auth-service` | Registration, login, JWT, OAuth2 | Java |
| 4 | `ecommerce-product-service` | Catalog, categories, variants, ES search, S3 | Java |
| 5 | `ecommerce-inventory-service` | Stock levels, reservations, low-stock events | Java |
| 6 | `ecommerce-cart-service` | Redis-backed cart, price snapshots | Java |
| 7 | `ecommerce-order-service` | Order lifecycle, checkout orchestration | Java |
| 8 | `ecommerce-payment-service` | Stripe integration, webhook handling | Java |
| 9 | `ecommerce-review-service` | Ratings, verified-purchase gate | Java |
| 10 | `ecommerce-notification-service` | Email/push consumer, SendGrid | Java |
| 11 | `ecommerce-frontend` | Next.js 14 app | TypeScript |
| 12 | `ecommerce-infra` | Docker Compose, Terraform/CDK, GitHub Actions templates, k6 scripts, runbooks | YAML/HCL |

---

## Key Architectural Changes (vs Mono-Repo)

### 1. `ecommerce-common` → Published Library

In mono-repo, `common` was just a sibling Maven module. In poly-repo, it must be a **published artifact** that other services depend on.

**Options:**

| Approach | Pros | Cons |
|----------|------|------|
| **GitHub Packages** | Free for private repos, integrated with GitHub Actions | Requires `settings.xml` auth config |
| **JitPack** | Zero config — builds from Git tag | Slower first build; less control |
| **Local `mvn install`** | Simplest for solo dev | Breaks CI; no versioning |

> [!IMPORTANT]
> **Recommendation:** Use **GitHub Packages** for CI builds and **local `mvn install`** during development. Each service's `pom.xml` declares the common dependency with a version number. When you change `common`, bump version → push → GitHub Actions publishes the new JAR.

### 2. No Parent POM

Each service is a **standalone Spring Boot project** with its own `pom.xml`. Shared dependency versions are managed by:
- Spring Boot Starter Parent (inherits BOM)
- Explicit version properties in each service's `pom.xml`
- The `ecommerce-common` library version

```xml
<!-- Each service's pom.xml -->
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.5</version>
</parent>

<dependencies>
    <dependency>
        <groupId>com.ecommerce</groupId>
        <artifactId>ecommerce-common</artifactId>
        <version>1.0.0</version>
    </dependency>
    <!-- service-specific deps -->
</dependencies>
```

### 3. Docker Compose Lives in `ecommerce-infra`

The `docker-compose.yml` references each service's image. During local dev, you can either:

- **Option A:** Build images locally per service → run compose (production-like)
- **Option B:** Run infrastructure (Postgres, Redis, Kafka, ES) via compose, run services from IDE (faster iteration)

> [!TIP]
> **Recommendation:** Use **Option B** for daily dev — a `docker-compose.infra.yml` that only starts Postgres, 3× Redis, Kafka, Zookeeper, and Elasticsearch. Run each service from your IDE on its assigned port. Use the full `docker-compose.yml` (with all service images) for integration testing.

### 4. CI/CD — Simpler!

Each repo has its **own** `.github/workflows/ci.yml`. No path filters needed — any push triggers the pipeline for that service only. This is actually cleaner than mono-repo.

### 5. Shared Patterns (Boilerplate)

Code that's identical across services but **not shared as a library** (because it needs per-service customization):

- `@RestControllerAdvice` (GlobalExceptionHandler)
- `logback-spring.xml`
- `JwtClaimsExtractor` + `SecurityConfig`
- `OutboxEvent` entity + `OutboxPoller`
- `ProcessedEvent` entity + idempotent consumer base
- `WebClientConfig` + Resilience4j config
- `Dockerfile`

**Approach:** We'll build these in the first service (auth-service), then copy + adapt to each subsequent service. Consider creating a `ecommerce-service-template` repo later as a GitHub template.

---

## Updated Session 0.1 — Bootstrap (Revised for Poly-Repo)

### Session 0.1a · Common Library (1.5 h)
**Repo:** `ecommerce-common`
- Initialize standalone Maven project
- Kafka event POJOs: `OrderCreatedEvent`, `PaymentCapturedEvent`, `PaymentFailedEvent`, `OrderCancelledEvent`, `ReviewCreatedEvent`, `InventoryLowEvent`, `OrderStatusUpdatedEvent`
- `PageResponse<T>` wrapper
- Shared error DTOs: `ApiError`
- `mvn install` locally (publish to GitHub Packages later)

### Session 0.1b · First Service Scaffold — auth-service (2 h)
**Repo:** `ecommerce-auth-service`
- `pom.xml` with Spring Boot 3.2 parent + common dependency
- `application.yml` with profiles (`dev`/`staging`/`prod`)
- Flyway `V1__init.sql`
- `GlobalExceptionHandler` (`@RestControllerAdvice`)
- `logback-spring.xml` (JSON structured logging)
- Actuator health/info
- `Dockerfile` (multi-stage)
- **This becomes the template** for all other services

### Session 0.1c · Remaining Services (3 h)
**Repos:** All other 7 service repos
- Clone auth-service structure
- Customize `application.yml` (port, DB name, service-specific deps)
- Add service-specific starters (e.g., `spring-data-redis` for cart-service)
- Flyway `V1__init.sql` per service (skip for cart-service)

### Session 0.2 · API Gateway (3 h)
**Repo:** `ecommerce-api-gateway`
- Same as before

### Session 0.3 · Infra Repo (3 h)
**Repo:** `ecommerce-infra`
- `docker-compose.infra.yml` (infrastructure only — for dev)
- `docker-compose.yml` (full stack — for integration testing)
- GitHub Actions workflow templates

### Session 0.4 · Frontend Init (3 h)
**Repo:** `ecommerce-frontend`
- Same as before

---

## Decisions Needed

1. **GitHub org or personal repos?** (e.g., `github.com/abhishekroy/ecommerce-auth-service` vs `github.com/ecommerce-platform/auth-service`)

2. **Common library distribution:** GitHub Packages (recommended) or local `mvn install` only for now?

3. **Local dev approach:** IDE-based services + Docker infrastructure (Option B above)?

4. **Which service to scaffold first?** I recommend `auth-service` since it's on the critical path and will serve as the template for the rest.

5. **Where on disk?** Should each repo live under a common parent directory? e.g.:
   ```
   ~/Projects/ecommerce/
   ├── ecommerce-common/
   ├── ecommerce-api-gateway/
   ├── ecommerce-auth-service/
   ├── ecommerce-product-service/
   ├── ...
   ├── ecommerce-frontend/
   └── ecommerce-infra/
   ```
