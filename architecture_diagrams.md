# E-Commerce Platform — AWS Architecture Diagrams

## How to use these in draw.io
1. Open [app.diagrams.net](https://app.diagrams.net)
2. Use these images as **reference** while building the editable version
3. Enable **AWS 19** shape library (left panel → `+`)
4. Start with the Full System diagram, then drill into each service

---

## 1. Full System Architecture

![Full system architecture with VPC, subnets, all 9 services, MSK Kafka, 3 Redis clusters, 7 RDS instances, and networking](/Users/abhishekroy/.gemini/antigravity/brain/3329fc60-4a0f-4b22-844a-65ec93954e26/full_system_architecture_1777633324772.png)

---

## 2. API Gateway — Spring Cloud Gateway :8080

![API Gateway showing JWT validation filter, rate limiter, JWKS flow, routing table, and fan-out to all 8 downstream services](/Users/abhishekroy/.gemini/antigravity/brain/3329fc60-4a0f-4b22-844a-65ec93954e26/api_gateway_architecture_1777633368318.png)

---

## 3. Auth Service — Spring Boot :8081

![Auth service showing BCrypt-12, RS256 JWT signing, JWKS endpoint, Google OAuth2, outbox poller, and auth_db schema](/Users/abhishekroy/.gemini/antigravity/brain/3329fc60-4a0f-4b22-844a-65ec93954e26/auth_service_architecture_1777633382677.png)

---

## 4. Product Service — Spring Boot :8082

![Product service showing catalog management, Elasticsearch sync via product.indexed topic, Redis cache, S3 image storage, and review.created consumption](/Users/abhishekroy/.gemini/antigravity/brain/3329fc60-4a0f-4b22-844a-65ec93954e26/product_service_architecture_1777633445057.png)

---

## 5. Inventory Service — Spring Boot :8083

![Inventory service showing JPA optimistic locking, reservation state machine, Redis cache, accounting logic, and Kafka topic consumption](/Users/abhishekroy/.gemini/antigravity/brain/3329fc60-4a0f-4b22-844a-65ec93954e26/inventory_service_architecture_1777633430266.png)

---

## 6. Cart Service — Spring Boot :8084

![Cart service showing Redis as sole data store (noeviction + AOF), guest cart merge, sync REST calls to product and inventory services](/Users/abhishekroy/.gemini/antigravity/brain/3329fc60-4a0f-4b22-844a-65ec93954e26/cart_service_architecture_1777633459896.png)

---

## 7. Order Service — Spring Boot :8085

![Order service showing state machine, abandoned order cleanup job, synchronous stock reservation, idempotency keys, and Kafka publish/consume](/Users/abhishekroy/.gemini/antigravity/brain/3329fc60-4a0f-4b22-844a-65ec93954e26/order_service_architecture_1777633396439.png)

---

## 8. Payment Service — Spring Boot :8086

![Payment service showing Stripe PaymentIntent flow, webhook with Stripe-Signature validation, outbox publishing payment.captured and payment.failed](/Users/abhishekroy/.gemini/antigravity/brain/3329fc60-4a0f-4b22-844a-65ec93954e26/payment_service_architecture_1777633415046.png)

---

## 9. Review Service — Spring Boot :8087

![Review service showing moderation state machine, verified purchase gate via sync call to order-service, and review.created Kafka publishing](/Users/abhishekroy/.gemini/antigravity/brain/3329fc60-4a0f-4b22-844a-65ec93954e26/review_service_architecture_1777633489475.png)

---

## 10. Notification Service — Spring Boot :8088

![Notification service showing pure Kafka consumer role, all 6 consumed topics, processed_events idempotency table, SendGrid and Firebase integrations](/Users/abhishekroy/.gemini/antigravity/brain/3329fc60-4a0f-4b22-844a-65ec93954e26/notification_service_architecture_1777633473651.png)

---

## Quick Reference: Service Roles

| Service | Publishes to Kafka | Consumes from Kafka | Sync REST calls TO | Has DB |
|---------|-------------------|--------------------|--------------------|--------|
| api-gateway | — | — | All services (routing) | — |
| auth-service | — | — | — | auth_db |
| product-service | product.indexed | review.created, product.indexed | — | product_db |
| inventory-service | inventory.low | payment.captured, payment.failed, order.cancelled | — | inv_db |
| cart-service | — | — | product, inventory | Redis only |
| order-service | order.created, order.status.updated, order.cancelled | payment.captured, payment.failed | cart, product, inventory | order_db |
| payment-service | payment.captured, payment.failed | — | order | payment_db |
| review-service | review.created | — | order | review_db |
| notification-service | — | order.created, order.status.updated, order.cancelled, payment.captured, payment.failed, inventory.low | — | notif_db |
