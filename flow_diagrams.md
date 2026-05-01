# E-Commerce Platform — Flow Diagrams

---

## 1. High-Level Service Topology

```mermaid
graph TB
    Client["🌐 Next.js 14 Frontend\n(SSG · ISR · CSR · App Router)"]

    subgraph AWS_Public["☁️ AWS — Public Subnet"]
        ALB["Application Load Balancer\n(TLS Termination)"]
    end

    subgraph AWS_App["☁️ AWS — Private App Subnet (ECS Fargate + App Mesh / mTLS)"]
        GW["API Gateway :8080\n(JWT · Rate Limiting · Routing)"]
        Auth["Auth Service :8081\nRS256 · JWKS · OAuth2"]
        Product["Product Service :8082\nCatalog · S3 · Elasticsearch"]
        Inventory["Inventory Service :8083\nOptimistic Locking · Reservations"]
        Cart["Cart Service :8084\nRedis · Guest+Auth Carts"]
        Order["Order Service :8085\nSaga Orchestration · Idempotency"]
        Payment["Payment Service :8086\nStripe · Webhook · Refunds"]
        Review["Review Service :8087\nVerified Purchase Gate"]
        Notification["Notification Service :8088\nSendGrid · Firebase (Stateless)"]
    end

    subgraph AWS_Data["☁️ AWS — Private Data Subnet"]
        AuthDB[("auth_db\nPostgreSQL")]
        ProductDB[("product_db\nPostgreSQL + ES")]
        InvDB[("inv_db\nPostgreSQL")]
        OrderDB[("order_db\nPostgreSQL")]
        PaymentDB[("payment_db\nPostgreSQL")]
        ReviewDB[("review_db\nPostgreSQL")]
        NotifDB[("notif_db\nPostgreSQL")]
        RedisRL[("redis-ratelimit\nnoeviction")]
        RedisCache[("redis-cache\nallkeys-lru")]
        RedisCart[("redis-cart\nnoeviction + AOF")]
        Kafka[["Amazon MSK\n(Kafka)"]]
    end

    Client -->|HTTPS| ALB
    ALB --> GW
    GW -->|RS256 JWKS| Auth
    GW --> Product & Inventory & Cart & Order & Payment & Review

    Auth --> AuthDB
    Product --> ProductDB
    Inventory --> InvDB
    Cart --> RedisCart
    Order --> OrderDB
    Payment --> PaymentDB
    Review --> ReviewDB
    Notification --> NotifDB

    GW --> RedisRL
    Product & Inventory --> RedisCache

    Order & Payment & Review & Product & Inventory -->|outbox publish| Kafka
    Kafka --> Order & Inventory & Notification & Product

    style AWS_Public fill:#e8f4fd,stroke:#2196F3
    style AWS_App fill:#e8f5e9,stroke:#4CAF50
    style AWS_Data fill:#fff3e0,stroke:#FF9800
```

---

## 2. Order Checkout — Happy Path

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant GW as API Gateway
    participant Cart as Cart Service
    participant Product as Product Service
    participant Inventory as Inventory Service
    participant Order as Order Service
    participant Payment as Payment Service
    participant Stripe
    participant Kafka as Kafka (MSK)
    participant Notification as Notification Service

    Client->>GW: POST /cart/items
    GW->>Cart: Forward (X-User-Id injected)
    Cart->>Product: REST — validate variant, snapshot price
    Cart->>Inventory: REST — check availability
    Cart-->>Client: 200 Cart Updated

    Client->>GW: POST /orders (Idempotency-Key header)
    GW->>Order: Forward
    Order->>Order: Check Idempotency-Key (24h cache)
    Order->>Cart: REST — fetch cart contents + coupon
    Order->>Product: REST — snapshot productName, SKU, price
    Order->>Inventory: REST — reserve stock synchronously
    Note over Inventory: Creates StockReservation (PENDING)<br/>Optimistic Lock on InventoryItem
    Order->>Product: REST — claim coupon (atomic increment)
    Order->>Order: Persist Order(PENDING) + OrderItems<br/>+ idempotency_keys + outbox_event<br/>(single @Transactional)
    Order-->>Client: 201 Order Created {orderId}
    Note over Cart: Cart NOT cleared yet

    Client->>GW: POST /payments/intent
    GW->>Payment: Forward
    Payment->>Order: REST — verify Order is PENDING
    Payment->>Stripe: Create PaymentIntent
    Payment-->>Client: 200 { clientSecret }

    Client->>Stripe: stripe.confirmPayment(clientSecret)
    Stripe->>GW: POST /payments/webhook (bypasses JWT)
    GW->>Payment: Forward
    Payment->>Payment: Verify Stripe-Signature
    Payment->>Payment: Record Payment(CAPTURED) + outbox_event
    Payment->>Kafka: publish payment.captured (key=orderId)

    Kafka->>Order: consume payment.captured
    Order->>Order: Transition PENDING to PAID
    Order->>Cart: REST — clear cart (best-effort)
    Order->>Kafka: publish order.status.updated

    Kafka->>Inventory: consume payment.captured
    Inventory->>Inventory: Commit reservation (PENDING to COMMITTED, quantity -= qty)

    Kafka->>Notification: consume payment.captured
    Notification->>Notification: Check processed_events (idempotent)
    Notification->>Client: SendGrid — Order Confirmation Email
```

---

## 3. Checkout Failure Flows

### 3a. Insufficient Stock (Synchronous — No Saga Needed)

```mermaid
flowchart TD
    A([Client: POST /orders]) --> B[Order Service]
    B --> C[Fetch cart from Cart Service]
    C --> D[Snapshot prices from Product Service]
    D --> E{Inventory Service:\nReserve Stock}
    E -->|Stock available| F[Persist Order + Outbox]
    E -->|409 Conflict| G[Return 409 to Client]
    G --> H([Cart remains intact\nNo order created\nNo events published])
    F --> I([Proceed to payment...])
```

### 3b. Payment Failed

```mermaid
sequenceDiagram
    participant Stripe
    participant Payment as Payment Service
    participant Kafka as Kafka (MSK)
    participant Order as Order Service
    participant Inventory as Inventory Service
    participant Notification as Notification Service
    actor Client

    Stripe->>Payment: POST /webhook (payment_intent.payment_failed)
    Payment->>Payment: Verify Stripe-Signature
    Payment->>Payment: Record Payment(FAILED) + outbox_event
    Payment->>Kafka: publish payment.failed (key=orderId)

    Kafka->>Order: consume payment.failed
    Order->>Order: Transition Order to CANCELLED

    Kafka->>Inventory: consume payment.failed
    Inventory->>Inventory: Release reservations (PENDING to RELEASED)

    Kafka->>Notification: consume payment.failed
    Notification->>Client: SendGrid — Payment Failure Alert

    Note over Client: Cart remains intact. Customer can retry checkout.
```

### 3c. Abandoned Order (30-Minute Timeout)

```mermaid
flowchart TD
    Cron(["ShedLock-guarded Cron\nevery 5 min"]) --> Q{Find PENDING orders\nolder than 30 min\nwith no payment}
    Q -->|Found| T["Transition to CANCELLED\n+ save outbox_event order.cancelled"]
    Q -->|None| Z([No-op])
    T --> K[[Kafka: order.cancelled\npartition_key = orderId]]
    K --> I[Inventory Service\nconsume order.cancelled\nRelease PENDING reservations]
    K --> N[Notification Service\nconsume order.cancelled\nSend cancellation email]
    I & N --> C([Cart remains intact\nCustomer can retry])
```

---

## 4. JWT Authentication & Request Flow

```mermaid
flowchart TD
    A([Client Request\nAuthorization: Bearer JWT]) --> B[API Gateway\nJwtGlobalFilter]

    B --> PUB{Public route?\n/auth/** or public GET\nor /payments/webhook}
    PUB -->|Yes| BYPASS[Bypass JWT filter\nForward directly]
    PUB -->|No| C{JWKS public key\nin cache?}

    C -->|Yes - cache hit| D[Validate RS256\nsignature + expiry + issuer]
    C -->|No or kid miss| E["Fetch /.well-known/jwks.json\nfrom Auth Service\nCache with 5 min TTL"]
    E --> D

    D -->|Invalid| R401([Return 401 Unauthorized])
    D -->|Valid| F[Inject X-User-Id\nX-User-Roles headers]
    F --> G[Strip Authorization header]
    G --> H["Forward to Downstream Service\nvia mTLS (App Mesh Envoy sidecar)"]

    H --> I["Downstream Service\nSecurityConfig: permit all\n(trusts gateway headers)"]
    I --> J["@PreAuthorize reads X-User-Roles\nvia JwtClaimsExtractor"]
    J -->|Authorized| K([Business Logic])
    J -->|Forbidden| R403([Return 403 Forbidden])

    subgraph RateLimit["Rate Limiting — Redis Token Bucket"]
        RL["/auth/** — 5 req/min/IP\nPOST /orders — 10/min/user\nPOST /payments/intent — 10/min/user\nPOST /reviews — 5/min/user\nPublic GET — 100/min/IP\nAuthenticated — 1000/min/user"]
    end
    B -.->|checked before forwarding| RL
```

---

## 5. Transactional Outbox Pattern

```mermaid
sequenceDiagram
    participant App as Business Logic
    participant DB as PostgreSQL
    participant Poller as OutboxPoller (ShedLock-guarded, fixedDelay=2s)
    participant Kafka as Kafka (MSK)
    participant Consumer as Downstream Consumer
    participant ConsumerDB as Consumer DB

    App->>DB: BEGIN TRANSACTION
    App->>DB: INSERT INTO orders (...)
    App->>DB: INSERT INTO outbox_events (topic, partition_key, payload, published_at=NULL)
    DB-->>App: COMMIT — both writes atomic (zero data loss)

    loop Every 2 seconds — single instance via ShedLock
        Poller->>DB: SELECT FROM outbox_events WHERE published_at IS NULL ORDER BY created_at LIMIT 100 FOR UPDATE SKIP LOCKED
        DB-->>Poller: Unpublished rows
        Poller->>Kafka: Publish each event (key = partition_key)
        Poller->>DB: UPDATE outbox_events SET published_at = NOW()
    end

    Kafka->>Consumer: Deliver event
    Consumer->>ConsumerDB: BEGIN TRANSACTION
    Consumer->>ConsumerDB: INSERT INTO processed_events (event_id) — PRIMARY KEY constraint
    Note over ConsumerDB: DataIntegrityViolationException on duplicate = already processed
    Consumer->>ConsumerDB: Execute business logic
    ConsumerDB-->>Consumer: COMMIT
    Consumer-->>Kafka: ACK (commit offset)
```

---

## 6. CI/CD Deployment Pipeline (Per Service)

```mermaid
flowchart TD
    Dev([Developer pushes to PR]) --> CI

    subgraph CI["GitHub Actions — PR Build"]
        L[Checkstyle / ESLint Lint]
        UT[Unit Tests]
        IT[Integration Tests — Testcontainers]
        TV[Trivy Vulnerability Scan]
        L --> UT --> IT --> TV
    end

    TV -->|All green| Merge([Merge to main])
    TV -->|Failure| Block([PR Blocked])

    Merge --> Build

    subgraph Build["GitHub Actions — Main Build"]
        J[Build JAR - mvn package]
        D[Docker Build - multi-stage]
        E[Push to Amazon ECR]
        J --> D --> E
    end

    E --> Stage

    subgraph Stage["Staging Deployment"]
        S[ECS Rolling Update to Staging]
        P[Playwright E2E Tests - Full checkout flow]
        S --> P
    end

    P -->|E2E Pass| Canary
    P -->|E2E Fail| Block2([Deploy Blocked])

    subgraph Canary["Production Canary Deploy"]
        C1["10% Traffic\nObserve 1h\nError rate < 1%"]
        C2["50% Traffic\nObserve 1h\nP95 < 300ms"]
        C3["100% Traffic\nFully Deployed"]
        C1 -->|Healthy| C2
        C2 -->|Healthy| C3
        C1 -->|Error rate > 1%| RB([Auto-Rollback])
        C2 -->|Error rate > 1%| RB
    end
```

---

## 7. Development Phase Timeline

```mermaid
gantt
    title E-Commerce Platform — 20-Week Roadmap
    dateFormat  YYYY-MM-DD
    axisFormat  Week %W

    section Phase 0 — Bootstrap
    Poly-repo scaffold (11 repos)   :p0a, 2026-05-04, 5d
    Docker Compose infra            :p0b, after p0a, 2d
    CI pipeline per repo            :p0c, after p0b, 3d

    section Phase 1 — Auth
    JWT / JWKS / RS256              :p1a, 2026-05-15, 5d
    Auth endpoints + OAuth2         :p1b, after p1a, 5d
    Frontend auth UI + NextAuth     :p1c, after p1b, 3d

    section Phase 2 — Catalog & Inventory
    Product service (CRUD, S3, ES)  :p2a, 2026-05-29, 7d
    Inventory service (reservations):p2b, after p2a, 5d
    Frontend product listing/search :p2c, after p2b, 3d

    section Phase 3 — Cart & Checkout
    Cart service (Redis)            :p3a, 2026-06-19, 5d
    Order service (saga)            :p3b, after p3a, 5d
    Payment service (Stripe)        :p3c, after p3b, 3d
    Outbox + inter-service clients  :p3d, after p3c, 3d
    Frontend cart/checkout/orders   :p3e, after p3d, 4d

    section Phase 4 — Admin & Notifications
    Admin order and inventory APIs  :p4a, 2026-07-10, 4d
    Notification service consumers  :p4b, after p4a, 4d
    Admin dashboard UI              :p4c, after p4b, 4d

    section Phase 5 — Reviews & Wishlist
    Review service                  :p5a, 2026-07-31, 5d
    Wishlist and coupons            :p5b, after p5a, 3d
    Frontend reviews/wishlist UI    :p5c, after p5b, 3d

    section Phase 6 — Hardening
    Resilience4j tuning and tests   :p6a, 2026-08-21, 5d
    SEO Core Web Vitals E2E         :p6b, after p6a, 3d
    Terraform and App Mesh infra    :p6c, after p6b, 5d

    section Phase 7 — Launch
    Staging smoke tests and k6      :p7a, 2026-09-11, 3d
    Production canary rollout       :p7b, after p7a, 3d
    24h post-launch monitoring      :p7c, after p7b, 2d
```

---

## 8. Inventory Reservation State Machine

```mermaid
stateDiagram-v2
    [*] --> PENDING : order-service calls POST /inventory/reserve\n(synchronous — 409 if insufficient)

    PENDING --> COMMITTED : payment.captured consumed\nquantity -= qty, reserved -= qty\n(stock permanently decremented)

    PENDING --> RELEASED : payment.failed OR order.cancelled consumed\nOR expiresAt exceeded (auto-release)\nreserved -= qty (quantity unchanged)

    COMMITTED --> [*] : Purged after 7 days
    RELEASED --> [*] : Purged after 7 days
```

---

## 9. Review — Verified Purchase Flow

```mermaid
flowchart TD
    A([Customer: POST /products/:id/reviews]) --> B[Review Service]
    B --> C[Extract X-User-Id from header]
    C --> D["Call order-service REST:\nGET /orders?userId=X&productId=Y&status=DELIVERED"]
    D --> E{DELIVERED order\nfound?}
    E -->|Yes| F[Set verifiedPurchase = true]
    E -->|No| G[Set verifiedPurchase = false]
    F & G --> H["Persist Review\nstatus = PENDING (awaiting admin approval)"]
    H --> I["Save review.created outbox event\npartition_key = productId"]
    I --> J[[Kafka: review.created]]
    J --> K["Product Service Consumer:\nRecalculate averageRating + reviewCount"]
    K --> L["Evict p:product:{id} cache"]
    L --> M([Next GET returns updated rating])
```
