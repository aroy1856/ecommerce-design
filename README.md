# E-Commerce Platform Architecture Design

This repository contains the comprehensive architectural design, development plan, and infrastructure documentation for a production-grade, microservices-based e-commerce platform.

## 📚 Documentation Index

The documentation is split into several key areas for easier navigation:

### Core Architecture & Strategy
* **[Architecture Overview](architecture.md)**: High-level overview, service decomposition, security architecture (JWT, mTLS), inter-service communication, and data models.
* **[Development Plan](plan.md)**: 20-week, 8-phase timeline moving from project bootstrap to production rollout.
* **[Task Breakdown](task.md)**: Detailed, actionable task list with estimates and definition of done for the entire implementation.
* **[Infrastructure Design](infrastructure.md)**: AWS deployment topology, VPC design, compute layer (ECS Fargate), data layer, security, and resilience.
* **[Flow Diagrams](flow_diagrams.md)**: Mermaid diagrams covering service topology, checkout saga, failure flows, auth, outbox pattern, and CI/CD pipelines.
* **[Poly-repo Strategy](polyrepo_strategy.md)**: Details on the transition to a decentralized 12-repository architecture and CI/CD implications.

### Service-Specific Documentation
Deep-dives into the responsibilities, APIs, and databases of individual microservices:
* **[API Gateway](api-gateway_architecture.md)**
* **[Auth Service](auth-service_architecture.md)**
* **[Product Service](product-service_architecture.md)**
* **[Inventory Service](inventory-service_architecture.md)**
* **[Cart Service](cart-service_architecture.md)**
* **[Order Service](order-service_architecture.md)**
* **[Payment Service](payment-service_architecture.md)**
* **[Review Service](review-service_architecture.md)**
* **[Notification Service](notification-service_architecture.md)**

### Visualizations
* **[Checkout Sequence Diagram](checkout_sequence.html)**: An interactive, ZenUML-style sequence diagram detailing the complex order checkout saga.

## 🛠 Technology Stack

### Backend
* **Java 21 / Spring Boot 3.2**
* **Spring Cloud Gateway** (API Gateway)
* **PostgreSQL 15** (Relational Data)
* **Redis 7** (Caching, Rate Limiting, Session Cart)
* **Amazon MSK / Kafka** (Event-driven asynchronous communication)
* **Elasticsearch 8** (Product Search)

### Frontend
* **Next.js 14** (App Router, SSG, ISR, CSR)
* **TypeScript**
* **Tailwind CSS + ShadCN UI**
* **React Query + Zustand**

### Infrastructure & Operations
* **AWS** (ECS Fargate, RDS, ElastiCache, App Mesh, S3, CloudFront)
* **GitHub Actions** (CI/CD)
* **Docker**
* **Terraform / CDK**
* **Resilience4j** (Circuit breakers, retries, bulkheads)
* **ShedLock** (Distributed lock for scheduled tasks)

## 🏗 Key Architectural Patterns

1. **Transactional Outbox**: Ensuring exactly-once delivery of domain events to Kafka without distributed transactions.
2. **Event-Driven Saga**: Orchestrating complex distributed workflows (like the checkout process) via Kafka.
3. **Optimistic Locking**: Handling high-concurrency inventory reservations safely.
4. **Asymmetric JWT (RS256) & JWKS**: Secure, decentralized token validation.
5. **mTLS (Mutual TLS)**: Secure service-to-service communication within the VPC boundary using AWS App Mesh (Envoy sidecars).
