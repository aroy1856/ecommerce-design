# Product Service — Service Architecture

## Overview

Manages the product catalog: categories, products, variants, images, wishlists, and coupon definitions. Also owns the Elasticsearch index and S3 product images. Writes to ES via the transactional outbox (not inline) for resilience. Consumes `review.created` events to keep `average_rating` and `review_count` accurate.

- **Port**: 8082
- **Module**: `product-service`
- **Databases**: `product_db` (PostgreSQL) + Elasticsearch 8 (secondary read store) + S3 (images)
- **Main class**: `com.ecommerce.product.ProductServiceApplication`

---

## Responsibilities

| Concern | Detail |
|---------|--------|
| Catalog CRUD | Create/read/update/delete products, variants, categories |
| Search | Elasticsearch full-text + filter search; synced via outbox |
| Images | S3 presigned upload URLs; store URL in `product_images` |
| Wishlist | Per-user saved products (stored in `product_db`) |
| Coupons | Coupon entity CRUD + validation REST endpoint (called by cart-service) |
| Rating rollup | Consume `review.created`, recalculate `average_rating` + `review_count` |

---

## Module Structure

```
product-service/src/main/java/com/ecommerce/product/
├── ProductServiceApplication.java
├── config/
│   ├── SecurityConfig.java
│   ├── KafkaConfig.java                  # Consumer + Producer factories
│   ├── ElasticsearchConfig.java          # ElasticsearchClient bean
│   ├── S3Config.java                     # S3Client bean (aws-sdk-java-v2)
│   └── OpenAPIConfig.java
├── controller/
│   ├── ProductController.java            # /api/v1/products/**
│   ├── CategoryController.java           # /api/v1/categories/**
│   ├── SearchController.java             # /api/v1/search/**
│   ├── ImageController.java              # /api/v1/products/{id}/images
│   ├── WishlistController.java           # /api/v1/wishlist/**
│   └── CouponController.java             # /api/v1/coupons/** (admin + validate)
├── service/impl/
│   ├── ProductServiceImpl.java
│   ├── CategoryServiceImpl.java
│   ├── SearchServiceImpl.java            # Delegates to ES client
│   ├── ImageServiceImpl.java             # Generates S3 presigned URLs
│   ├── WishlistServiceImpl.java
│   └── CouponServiceImpl.java
├── consumer/
│   └── ReviewCreatedConsumer.java        # Consumes review.created → update rating
├── search/
│   └── ProductSearchSyncConsumer.java    # Consumes product.indexed → index into ES
├── repository/
│   ├── ProductRepository.java
│   ├── CategoryRepository.java
│   ├── ProductVariantRepository.java
│   ├── ProductImageRepository.java
│   ├── WishlistRepository.java
│   ├── CouponRepository.java
│   └── OutboxEventRepository.java
├── domain/
│   ├── Product.java
│   ├── Category.java
│   ├── ProductVariant.java
│   ├── ProductImage.java
│   ├── Wishlist.java
│   ├── WishlistId.java                   # @Embeddable composite key
│   ├── Coupon.java
│   └── OutboxEvent.java
├── dto/
│   ├── request/
│   │   ├── CreateProductRequest.java
│   │   ├── UpdateProductRequest.java
│   │   ├── CreateVariantRequest.java
│   │   ├── CreateCategoryRequest.java
│   │   └── CouponValidateRequest.java
│   └── response/
│       ├── ProductResponse.java
│       ├── ProductSummaryResponse.java   # Listing — no variants
│       ├── CategoryResponse.java
│       ├── SearchResultResponse.java
│       ├── PresignedUrlResponse.java
│       └── CouponResponse.java
├── mapper/
│   ├── ProductMapper.java
│   └── CategoryMapper.java
├── exception/
│   ├── GlobalExceptionHandler.java
│   └── ProductNotFoundException.java
├── outbox/
│   └── OutboxPoller.java                 # @Scheduled — publishes pending outbox rows
└── security/
    └── JwtClaimsExtractor.java
```

---

## API Endpoints

### Products

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/v1/products` | Public | Paginated list (filter: category, status, price range) |
| GET | `/api/v1/products/{slug}` | Public | Product detail with variants |
| POST | `/api/v1/products` | ADMIN | Create product |
| PUT | `/api/v1/products/{id}` | ADMIN | Update product |
| DELETE | `/api/v1/products/{id}` | ADMIN | Soft-delete (set `status=ARCHIVED`) |
| GET | `/api/v1/products/{id}/variants` | Public | List variants |
| POST | `/api/v1/products/{id}/variants` | ADMIN | Add variant |
| PUT | `/api/v1/products/{id}/variants/{variantId}` | ADMIN | Update variant |
| DELETE | `/api/v1/products/{id}/variants/{variantId}` | ADMIN | Remove variant |

### Images

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/v1/products/{id}/images/presign` | ADMIN | Get S3 presigned upload URL |
| POST | `/api/v1/products/{id}/images` | ADMIN | Persist image URL after upload |
| DELETE | `/api/v1/products/{id}/images/{imageId}` | ADMIN | Remove image record + S3 object |

### Categories

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/v1/categories` | Public | Category tree |
| POST | `/api/v1/categories` | ADMIN | Create category |
| PUT | `/api/v1/categories/{id}` | ADMIN | Update category |
| DELETE | `/api/v1/categories/{id}` | ADMIN | Delete (only if no products) |

### Search

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/v1/search?q=&category=&minPrice=&maxPrice=&sort=` | Public | ES full-text search |

### Wishlist

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/v1/wishlist` | CUSTOMER | Get own wishlist |
| POST | `/api/v1/wishlist/{productId}` | CUSTOMER | Add to wishlist |
| DELETE | `/api/v1/wishlist/{productId}` | CUSTOMER | Remove from wishlist |

### Coupons

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/v1/coupons` | ADMIN | List coupons |
| POST | `/api/v1/coupons` | ADMIN | Create coupon |
| PUT | `/api/v1/coupons/{id}` | ADMIN | Update coupon |
| DELETE | `/api/v1/coupons/{id}` | ADMIN | Delete coupon |
| POST | `/api/v1/coupons/validate` | CUSTOMER | Validate code + return discount (called by cart-service internally and by frontend) |
| POST | `/api/v1/coupons/{code}/claim` | Internal (mTLS) | Atomically increment `current_uses`; returns 409 if exhausted (called by order-service) |

### Batch (for cart-service performance)

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/v1/products/variants/batch` | Internal (mTLS) | Return details for multiple variant IDs in one call (used by cart-service GET /cart) |

---

## Domain Model

### `categories`

```sql
CREATE TABLE categories (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name          VARCHAR(100) NOT NULL,
    slug          VARCHAR(100) UNIQUE NOT NULL,
    parent_id     UUID REFERENCES categories(id),
    display_order INT NOT NULL DEFAULT 0
);
```

### `products`

```sql
CREATE TABLE products (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name           VARCHAR(255) NOT NULL,
    slug           VARCHAR(255) UNIQUE NOT NULL,
    description    TEXT,
    category_id    UUID NOT NULL REFERENCES categories(id),
    status         VARCHAR(20) NOT NULL DEFAULT 'DRAFT',  -- DRAFT | ACTIVE | ARCHIVED
    average_rating DECIMAL(3,2) NOT NULL DEFAULT 0.00,
    review_count   INT NOT NULL DEFAULT 0,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at     TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_products_slug         ON products(slug);
CREATE INDEX idx_products_cat_status   ON products(category_id, status);
```

### `product_variants`

```sql
CREATE TABLE product_variants (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    sku        VARCHAR(100) UNIQUE NOT NULL,
    price      DECIMAL(10,2) NOT NULL CHECK (price >= 0),
    attributes JSONB NOT NULL DEFAULT '{}'  -- e.g. {"color": "red", "size": "M"}
);

CREATE INDEX idx_variants_sku ON product_variants(sku);
```

### `product_images`

```sql
CREATE TABLE product_images (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id    UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    url           VARCHAR(2048) NOT NULL,
    display_order INT NOT NULL DEFAULT 0
);
```

### `wishlists`

```sql
CREATE TABLE wishlists (
    user_id    UUID NOT NULL,
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, product_id)
);
```

### `coupons`

```sql
CREATE TABLE coupons (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(50) UNIQUE NOT NULL,
    discount_type   VARCHAR(20) NOT NULL,  -- PERCENTAGE | FIXED_AMOUNT
    discount_value  DECIMAL(10,2) NOT NULL,
    min_order_value DECIMAL(10,2),
    max_uses        INT,
    current_uses    INT NOT NULL DEFAULT 0,
    expires_at      TIMESTAMPTZ,
    active          BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### `outbox_events`

```sql
CREATE TABLE outbox_events (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    topic        VARCHAR(100) NOT NULL,
    payload      JSONB NOT NULL,
    published_at TIMESTAMPTZ,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## Elasticsearch Index

Index name: `products`

```json
{
  "mappings": {
    "properties": {
      "id":          { "type": "keyword" },
      "name":        { "type": "text",    "analyzer": "standard" },
      "description": { "type": "text",    "analyzer": "standard" },
      "slug":        { "type": "keyword" },
      "categoryId":  { "type": "keyword" },
      "status":      { "type": "keyword" },
      "price_min":   { "type": "double"  },
      "price_max":   { "type": "double"  },
      "skus":        { "type": "keyword" }
    }
  }
}
```

`price_min` / `price_max` are computed from the variants array at indexing time.

---

## Elasticsearch Sync (Outbox-Based)

The write path never calls ES directly. This prevents slow ES latency from blocking product writes and adds retry resilience.

```
ProductServiceImpl.create/update()
  ├─ Save product to PostgreSQL
  ├─ Save OutboxEvent(topic='product.indexed', payload={productId})
  └─ @Transactional commit

OutboxPoller (every 2 s)
  ├─ SELECT unpublished outbox rows WHERE topic='product.indexed'
  ├─ For each row: produce to Kafka topic 'product.indexed'
  └─ Mark published_at = NOW()

ProductSearchSyncConsumer (Kafka consumer in same JVM)
  ├─ Receive product.indexed event
  ├─ Load product + variants from DB
  └─ Upsert into Elasticsearch index
```

`ProductSearchSyncConsumer` is a `@KafkaListener` inside product-service itself — not a separate service.

---

## Event Consumption

### `review.created`

Published by review-service when a new approved review is created.

```java
@KafkaListener(topics = "review.created", groupId = "product-review-rating")
@Transactional
public void onReviewCreated(ReviewCreatedEvent event) {
    // Incremental update — does NOT query review_db (which is a separate database)
    Product product = productRepository.findById(event.productId()).orElseThrow();
    int oldCount = product.getReviewCount();
    double oldAvg = product.getAverageRating();
    int newCount = oldCount + 1;
    double newAvg = ((oldAvg * oldCount) + event.rating()) / newCount;
    product.setReviewCount(newCount);
    product.setAverageRating(newAvg);
    productRepository.save(product);
    // Evict p:product:{id} cache
}
```

**Important:** This uses the `rating` field from the `review.created` event payload to compute the new average incrementally. It does NOT query the `reviews` table (which lives in `review_db`, a separate RDS instance). The `review.created` event payload must include `{ reviewId, productId, userId, rating, verifiedPurchase }`.

---

## Event Publishing

| Topic | Trigger | Payload |
|-------|---------|---------|
| `product.indexed` | Any product create/update/archive | `{ productId, action: "UPSERT" \| "DELETE" }` |

---

## Caching

| Cache | Key | TTL | Eviction |
|-------|-----|-----|---------|
| Product detail | `p:product:{id}` | 30 min | `@CacheEvict` on update/archive |
| Product list | `p:list:{params_hash}` | 10 min | Evict `p:list:*` namespace on any product change |
| Category tree | `p:category:tree` | 1 hour | `@CacheEvict` on category change |

Redis `@EnableCaching` with `CacheManager` backed by `RedisTemplate`.

---

## S3 Image Upload Flow

```
1. Admin client → POST /products/{id}/images/presign
2. ImageServiceImpl generates S3 presigned PUT URL (expires 5 min)
3. Response: { presignedUrl, objectKey }
4. Admin client → PUT <presignedUrl> (direct browser → S3, no proxy)
5. Admin client → POST /products/{id}/images { url: "https://cdn.../objectKey" }
6. ImageServiceImpl saves ProductImage record
```

---

## Flyway Migrations

```
V1__baseline.sql
V2__catalog.sql        -- categories, products, product_variants, product_images
V3__wishlist_coupons.sql -- wishlists, coupons
V4__outbox.sql         -- outbox_events
```

---

## Inter-Service Calls (Inbound Only)

Product-service is called by:
- **cart-service** — validate variant exists, get current price snapshot
- **order-service** — get product name + price snapshot at order creation
- **cart-service** — coupon validate endpoint (`POST /api/v1/coupons/validate`)

Product-service makes **no outbound** REST calls to other services.

---

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | `jdbc:postgresql://localhost:5432/product_db` |
| `DATABASE_USERNAME` / `DATABASE_PASSWORD` | DB credentials |
| `REDIS_URL` | Cache backend |
| `KAFKA_BROKERS` | Kafka bootstrap servers |
| `ELASTICSEARCH_URL` | ES cluster URL |
| `ELASTICSEARCH_USERNAME` / `ELASTICSEARCH_PASSWORD` | ES auth |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | S3 access |
| `S3_BUCKET` | Product images bucket name |
| `S3_REGION` | AWS region |
| `CDN_BASE_URL` | CloudFront base URL for image URLs |

---

## Health & Observability

- `GET /actuator/health/readiness` — checks PostgreSQL, Redis, Elasticsearch
- Metrics: search query latency, ES sync lag (outbox unpublished count), cache hit rate
- Slow queries: HikariCP connection pool metrics + JPA query stats via Micrometer
