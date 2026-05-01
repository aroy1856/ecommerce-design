# Auth Service — Service Architecture

## Overview

Handles user registration, login, JWT issuance and refresh, logout, and Google OAuth2. The only service that knows the JWT signing secret. Issues access + refresh token pairs; all other services receive identity via gateway-injected headers.

- **Port**: 8081
- **Module**: `auth-service`
- **Database**: `auth_db` (PostgreSQL)
- **Main class**: `com.ecommerce.auth.AuthServiceApplication`

---

## Responsibilities

| Concern | Detail |
|---------|--------|
| Registration | Hash password with BCrypt (cost 12), persist user, return token pair |
| Login | Verify credentials, issue JWT access token + refresh token |
| Token refresh | Validate refresh token hash, rotate pair (invalidate old refresh token) |
| Logout | Revoke refresh token in DB |
| Google OAuth2 | Spring Security OAuth2 Client; create/update user on first social login |
| "Who am I" | Return current user profile from `X-User-Id` header |

---

## Module Structure

```
auth-service/src/main/java/com/ecommerce/auth/
├── AuthServiceApplication.java
├── config/
│   ├── SecurityConfig.java              # Permit all — auth routes public; no JWT re-validation
│   ├── OAuth2Config.java                # OAuth2ClientRegistrationRepository (Google)
│   └── OpenAPIConfig.java
├── controller/
│   ├── AuthController.java              # /api/v1/auth/*
│   └── UserController.java             # /api/v1/users/me
├── service/
│   └── impl/
│       ├── AuthServiceImpl.java
│       ├── UserServiceImpl.java
│       └── TokenServiceImpl.java        # JWT issue / validate / refresh
├── repository/
│   ├── UserRepository.java
│   └── RefreshTokenRepository.java
├── domain/
│   ├── User.java                        # @Entity
│   └── RefreshToken.java               # @Entity
├── dto/
│   ├── request/
│   │   ├── RegisterRequest.java
│   │   ├── LoginRequest.java
│   │   └── RefreshRequest.java          # (optional — refresh token in cookie, no body needed)
│   └── response/
│       ├── AuthResponse.java            # { accessToken, user }
│       └── UserResponse.java
├── mapper/
│   └── UserMapper.java                  # MapStruct
├── exception/
│   ├── GlobalExceptionHandler.java      # @RestControllerAdvice
│   ├── InvalidCredentialsException.java
│   ├── TokenExpiredException.java
│   └── UserAlreadyExistsException.java
└── security/
    ├── JwtClaimsExtractor.java          # Reads X-User-Id / X-User-Roles (for /users/me)
    └── OAuth2SuccessHandler.java        # Handles OAuth2 callback — issues JWT
```

---

## API Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/v1/auth/register` | Public | Create account, return token pair |
| POST | `/api/v1/auth/login` | Public | Verify credentials, return token pair |
| POST | `/api/v1/auth/refresh` | Refresh cookie | Rotate token pair |
| POST | `/api/v1/auth/logout` | Refresh cookie | Revoke refresh token |
| GET | `/api/v1/auth/oauth2/google` | Public | Redirect to Google consent screen |
| GET | `/api/v1/auth/oauth2/callback/google` | Public | OAuth2 callback — issue JWT |
| GET | `/api/v1/users/me` | CUSTOMER / ADMIN | Return own profile |
| PUT | `/api/v1/users/me` | CUSTOMER / ADMIN | Update name / password |
| GET | `/.well-known/jwks.json` | Public | RSA public key(s) for JWT verification (JWKS) |

---

## Domain Model

### `users`

```sql
CREATE TABLE users (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email            VARCHAR(255) UNIQUE NOT NULL,
    password_hash    VARCHAR(72),         -- NULL for OAuth2-only accounts
    role             VARCHAR(20) NOT NULL DEFAULT 'ROLE_CUSTOMER',
    oauth2_provider  VARCHAR(20),         -- 'google' | NULL
    oauth2_id        VARCHAR(255),        -- provider subject ID
    first_name       VARCHAR(100),
    last_name        VARCHAR(100),
    created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_oauth2 ON users(oauth2_provider, oauth2_id);
```

### `refresh_tokens`

```sql
CREATE TABLE refresh_tokens (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id      UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash   VARCHAR(72) NOT NULL,   -- BCrypt hash of raw refresh token
    expires_at   TIMESTAMPTZ NOT NULL,
    revoked      BOOLEAN NOT NULL DEFAULT FALSE,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_refresh_tokens_user ON refresh_tokens(user_id);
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

## JWT Design

### Libraries

```xml
<dependency>
  <groupId>io.jsonwebtoken</groupId>
  <artifactId>jjwt-api</artifactId>
</dependency>
<dependency>
  <groupId>io.jsonwebtoken</groupId>
  <artifactId>jjwt-impl</artifactId>
  <scope>runtime</scope>
</dependency>
<dependency>
  <groupId>io.jsonwebtoken</groupId>
  <artifactId>jjwt-jackson</artifactId>
  <scope>runtime</scope>
</dependency>
```

### Token Structure

```json
{
  "sub": "550e8400-e29b-41d4-a716-446655440000",
  "email": "user@example.com",
  "roles": ["ROLE_CUSTOMER"],
  "iss": "ecommerce-service",
  "iat": 1700000000,
  "exp": 1700000900
}
```

- **Access token**: 15-minute TTL, signed with RS256 (RSA-SHA256). Auth-service holds the RSA private key (loaded from Secrets Manager). Every token includes a `kid` header identifying the signing key.
- **Refresh token**: 30-day TTL, opaque random UUID, BCrypt-hashed in DB, sent as `HttpOnly; Secure; SameSite=Strict` cookie

**JWKS endpoint:** `GET /.well-known/jwks.json` returns the current (and optionally previous) RSA public key in JWK format. The API Gateway fetches this to validate tokens. Key rotation: deploy new keypair → old key remains in JWKS for 24 h → remove old key. No downtime required.

### Refresh Rotation

```
POST /auth/refresh
  ├─ Read refresh token from HttpOnly cookie
  ├─ Query DB: find non-revoked token matching hash, not expired
  ├─ Mark old token revoked = TRUE
  ├─ Generate new access token + new refresh token
  ├─ Persist new refresh token hash
  └─ Return new access token; set new cookie
```

---

## Google OAuth2 Flow

```
1. Client → GET /auth/oauth2/google  (Spring Security redirects to Google)
2. Google → GET /auth/oauth2/callback/google?code=...
3. Spring Security exchanges code for Google profile
4. OAuth2SuccessHandler:
     ├─ Find user by (oauth2_provider='google', oauth2_id=googleSub)
     ├─ If not found: create user (no password_hash)
     └─ Issue JWT access + refresh token pair
5. Redirect to frontend with accessToken in query param (one-time)
   Frontend stores in NextAuth session; URL param immediately discarded
```

---

## Security Configuration

`SecurityConfig` extends `SecurityFilterChain` (WebMvc, not WebFlux). Key rules:
- Permit all on `/api/v1/auth/**` and `/actuator/**`
- No JWT validation here — that is gateway's job
- CSRF disabled (stateless REST + JWT)
- Session: `STATELESS`
- Reads `X-User-Id` / `X-User-Roles` headers for `@PreAuthorize` on `/users/me`

---

## Flyway Migrations

```
V1__baseline.sql          -- empty baseline
V2__users_auth.sql        -- users, refresh_tokens, outbox_events tables
```

---

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | `jdbc:postgresql://localhost:5432/auth_db` |
| `DATABASE_USERNAME` | DB user |
| `DATABASE_PASSWORD` | DB password |
| `JWT_RSA_PRIVATE_KEY` | PEM-encoded RSA private key (from Secrets Manager) |
| `JWT_RSA_KEY_ID` | Current key ID (`kid`) for JWT header |
| `JWT_EXPIRATION_MS` | Access token TTL (default 900000 = 15 min) |
| `REFRESH_TOKEN_EXPIRY_DAYS` | Default 30 |
| `GOOGLE_CLIENT_ID` | OAuth2 app client ID |
| `GOOGLE_CLIENT_SECRET` | OAuth2 app client secret |

---

## Kafka

Auth-service does **not** publish to Kafka in the current scope. The `outbox_events` table is present for future use (e.g. `user.registered` analytics event) but no `OutboxPoller` is wired in Phase 1.

---

## Inter-Service Calls

Auth-service makes **no outbound REST calls** to other services. It is a leaf node in the call graph.

---

## Key Design Constraints

- The RSA private key (`JWT_RSA_PRIVATE_KEY`) must only be in Secrets Manager accessible to `auth-service`. The API Gateway and all other services use the public key via the JWKS endpoint — they never need the private key.
- `password_hash` column is nullable to support OAuth2-only accounts.
- Only one active (non-revoked, non-expired) refresh token per user is enforced by application logic at refresh time (not a DB constraint), allowing multi-device sessions.
- BCrypt cost 12 means ~250 ms hash time on a 1-vCPU container — acceptable for login; use a dedicated ECS task with at least 0.5 vCPU.

---

## Health & Observability

- `GET /actuator/health/readiness` — checks PostgreSQL connectivity (HikariCP pool)
- `GET /actuator/health/liveness` — process health
- Metrics: login success/failure rate, token issue rate, OAuth2 callback success rate
- Sensitive fields (`password_hash`, `token_hash`) must never appear in logs — enforced via `@JsonIgnore` and log masking in `GlobalExceptionHandler`
