# E-Commerce Platform — Cloud Infrastructure & Deployment Architecture

This document details the production infrastructure, networking, deployment topology, and resilience strategies for the E-Commerce Platform.

## 1. High-Level AWS Architecture

The platform is deployed on AWS using a containerized microservices approach.

```mermaid
architecture-beta
    group aws(cloud)[AWS Cloud]
    
    service route53(server)[Route 53] in aws
    service cloudfront(server)[CloudFront CDN] in aws
    
    group vpc(cloud)[VPC] in aws
    group public_subnet(cloud)[Public Subnets] in vpc
    
    service alb(server)[Application Load Balancer] in public_subnet
    service nat(server)[NAT Gateway] in public_subnet
    
    group private_app(cloud)[Private App Subnets] in vpc
    service ecs(server)[ECS Fargate Cluster] in private_app
    service appmesh(server)[App Mesh Envoy] in private_app
    
    group private_data(cloud)[Private Data Subnets] in vpc
    service rds(server)[RDS Multi-AZ] in private_data
    service elasticache(server)[ElastiCache Redis] in private_data
    service msk(server)[MSK Kafka] in private_data
    
    route53 --> cloudfront
    route53 --> alb
    alb --> ecs
    ecs --> appmesh
    ecs --> rds
    ecs --> elasticache
    ecs --> msk
```

---

## 2. Network & VPC Design

The infrastructure follows a strict 3-tier VPC architecture across 3 Availability Zones (AZs) for high availability.

- **Public Subnets**: Contains the Application Load Balancer (ALB) and NAT Gateways.
- **Private App Subnets**: Contains all ECS Fargate tasks (microservices). No direct internet ingress. Outbound internet access via NAT Gateway.
- **Private Data Subnets**: Contains RDS Postgres instances, ElastiCache Redis clusters, and Amazon MSK (Kafka). No internet access, ingress only allowed from Private App Subnets.

```mermaid
graph TD
    Internet((Internet))
    
    subgraph VPC [AWS VPC]
        ALB[Public ALB]
        NAT[NAT Gateway]
        
        subgraph AppLayer [Private App Subnets]
            API_GW[API Gateway]
            Auth[Auth Service]
            Product[Product Service]
            Order[Order Service]
            Other[Other Services...]
        end
        
        subgraph DataLayer [Private Data Subnets]
            RDS[(RDS PostgreSQL)]
            Redis[(ElastiCache Redis)]
            Kafka[[Amazon MSK]]
            ES[(Elasticsearch)]
        end
    end
    
    Internet -->|HTTPS| ALB
    ALB --> API_GW
    API_GW --> Auth
    API_GW --> Product
    API_GW --> Order
    API_GW --> Other
    
    Auth & Product & Order & Other --> NAT
    NAT -->|Outbound| Internet
    
    Auth & Product & Order & Other --> RDS
    Auth & Product & Order & Other --> Redis
    Auth & Product & Order & Other --> Kafka
```

---

## 3. Compute Layer (ECS Fargate)

All 9 backend services and the Next.js frontend are packaged as Docker containers and deployed via **Amazon ECS on Fargate**.

### Service Configuration
- Each service has its own dedicated ECS Task Definition.
- Auto-scaling policies are defined per service based on CPU/Memory utilization (target 70%).
- AWS Cloud Map handles internal service discovery.

### Inter-Service Communication (App Mesh)
Service-to-service communication within the VPC is routed through **AWS App Mesh**.
- **Envoy Sidecar**: Every ECS task runs an Envoy sidecar.
- **mTLS**: All internal traffic is encrypted via mTLS using certificates issued by AWS Certificate Manager (ACM) Private CA.
- **Access Control**: App Mesh enforces strict rules (e.g., only `cart-service` and `order-service` can call `product-service`).

---

## 4. Data Layer Topology

### Databases (RDS PostgreSQL)
- **Multi-AZ**: Production uses Multi-AZ deployments for automatic failover.
- **Isolation**: Each service connects to its own dedicated database instance or logically separated database.

### Caching & Session (ElastiCache Redis)
Three distinct Redis clusters to prevent noisy-neighbor issues and ensure appropriate eviction policies:
1. **redis-ratelimit**: `noeviction` (Losing rate limits compromises security).
2. **redis-cache**: `allkeys-lru` (Used by Product/Inventory for performance).
3. **redis-cart**: `noeviction` + AOF persistence (Cart data is authoritative here).

### Event Streaming (Amazon MSK)
- Managed Apache Kafka for asynchronous communication and saga choreography.
- 3 brokers spread across 3 AZs.
- Retention policies set per topic (e.g., `order.created` retained for 7 days).

---

## 5. Security Architecture

```mermaid
sequenceDiagram
    participant User
    participant ALB
    participant API_GW as API Gateway
    participant Auth as Auth Service
    participant Downstream as Downstream Services
    
    User->>ALB: HTTPS Request (JWT)
    ALB->>API_GW: Forward
    
    Note over API_GW,Auth: 1. Validate JWT
    API_GW->>Auth: Fetch JWKS (if not cached)
    Auth-->>API_GW: Public Keys
    API_GW->>API_GW: Validate Signature & Expiry
    
    Note over API_GW,Downstream: 2. Inject Headers
    API_GW->>Downstream: Forward Request (X-User-Id, X-User-Roles) via mTLS
    
    Note over Downstream: 3. RBAC via Spring Security
    Downstream->>Downstream: @PreAuthorize("hasRole('CUSTOMER')")
```

- **Edge Security**: AWS WAF attached to the ALB for SQLi, XSS, and bot protection.
- **Secrets Management**: AWS Secrets Manager provides DB credentials and API keys at container boot time. No secrets in environment variables.
- **Network Isolation**: Security Groups ensure data layer is only accessible from specific App layer security groups.

---

## 6. Resilience & Fault Tolerance

To ensure 99.9% availability and prevent cascading failures, the following resilience patterns are implemented at the infrastructure and application levels:

### 6.1. Circuit Breakers & Bulkheads (Resilience4j)
All inter-service synchronous HTTP calls (e.g., `Order` -> `Inventory`) are wrapped in **Resilience4j** Circuit Breakers.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : Failure Rate > 50%
    Open --> HalfOpen : Wait Duration (e.g., 5s)
    HalfOpen --> Closed : Success Threshold Reached
    HalfOpen --> Open : Call Fails
```

- **Bulkheads**: Dedicated virtual-thread executors for downstream calls to prevent thread exhaustion if one service hangs.
- **Retries**: Configured for transient network errors (3 attempts, exponential backoff with jitter).

### 6.2. Transactional Outbox Pattern
Ensures zero data loss between database commits and Kafka event publishing.

```mermaid
graph LR
    subgraph Service[Order Service]
        App[Business Logic]
        DB[(PostgreSQL)]
        Poller[Outbox Poller]
    end
    
    Kafka[[Amazon MSK]]
    
    App -->|1. Local Transaction| DB
    Note over DB: order_table\noutbox_table
    
    Poller -->|2. Poll unpublished| DB
    Poller -->|3. Publish| Kafka
    Poller -->|4. Mark published| DB
```

### 6.3. Idempotency Mechanisms
- **Synchronous POSTs**: `order-service` requires an `Idempotency-Key` header. Requests are cached in `idempotency_keys` table for 24h to prevent duplicate orders/charges on client retry.
- **Asynchronous Consumers**: Every Kafka consumer writes processed `event_id`s to a `processed_events` table within the same transaction as its business logic, guaranteeing exactly-once processing (catching `DataIntegrityViolationException` on duplicate).

### 6.4. Distributed Task Locking (ShedLock)
- Since services run as multiple ECS instances, scheduled jobs (like abandoned order cleanup or outbox pollers) must not run concurrently.
- `ShedLock` is used with PostgreSQL/Redis to guarantee single-node execution of `@Scheduled` tasks across the cluster.

### 6.5. Dead Letter Queues (DLQ)
- Unprocessable Kafka messages are routed to `<topic>.dlq`.
- Alerts fire on DLQ depth > 0.
- Admin APIs allow manual replay of DLQ messages after bug fixes.

---

## 7. CI/CD & Deployment Pipeline

A poly-repo CI/CD strategy using GitHub Actions.

```mermaid
graph TD
    Code[Push to Main] --> Test[Run Tests & Linters]
    Test --> Scan[Trivy Vulnerability Scan]
    Scan --> Build[Docker Build]
    Build --> ECR[Push to Amazon ECR]
    ECR --> Staging[Deploy to Staging ECS]
    Staging --> E2E[Playwright E2E Tests]
    E2E --> Canary[Production Canary Deploy]
    Canary -->|10%| Obs1[Observe 15m]
    Obs1 -->|50%| Obs2[Observe 15m]
    Obs2 -->|100%| Done[Fully Deployed]
```

---

## 8. Observability & Monitoring

- **Logging**: Logback JSON encoder -> Amazon CloudWatch Logs via FireLens. Every log includes `traceId`, `spanId`, `serviceId`, and `userId`.
- **Metrics**: Micrometer -> Amazon Managed Prometheus -> Amazon Managed Grafana.
- **Distributed Tracing**: Micrometer Tracing (Zipkin format) propagated via B3 headers (`X-B3-TraceId`) across HTTP calls and Kafka messages.
- **Alerting**: Grafana Alerts -> PagerDuty/Slack for:
  - Error rate > 1%
  - P95 Latency > 500ms
  - MSK Consumer Lag > 1000 messages
  - Circuit Breakers entering OPEN state
