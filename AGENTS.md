# AGENTS.md

Guidance for AI coding agents working in this repository.

## Read first

- `docs/PROJECT_PLAN.md` is the authoritative spec (scope, schema, flows, API, invariants, milestones). Read it before making changes.

## Project

- Java 21, Spring Boot 3.x, Maven, PostgreSQL 16, Flyway, Docker Compose. REST API in `com.example.fundtransfer`.
- Modular monolith: one Spring Boot app, one PostgreSQL database. No microservices, no message broker.

## Build tool

- Use Maven (`./mvnw`). Never introduce Gradle or mix build tools.

## Commands

```bash
docker compose up -d        # local PostgreSQL 16
./mvnw spring-boot:run      # run app
./mvnw test                 # tests (integration tests use Testcontainers PostgreSQL)
./mvnw package              # build jar
```

## Architecture

Layers: Controller (routing, validation, API key filter) → Service (`@Transactional` boundaries, business rules) → Repository (Spring JDBC `JdbcClient`, explicit SQL) → PostgreSQL.

Package layout under `src/main/java/com/example/fundtransfer`:

```
account/      AccountController, AccountService, AccountRepository
ledger/       LedgerRepository (double-entry writes)
transfer/     TransferController, TransferService, TransferRepository
hold/         HoldController, HoldService, HoldRepository
idempotency/  IdempotencyService + repository
common/       ApiExceptionHandler, error types, money handling
config/       ApiKeyFilter, security config, Jackson config
```

## Key rules (do not break)

- Use Spring JDBC (`JdbcClient`), not JPA. Schema changes only via Flyway migrations (`src/main/resources/db/migration/V<N>__*.sql`); no Hibernate auto-DDL.
- All amounts are `BIGINT` minor units (cents). Never floating point.
- Balances are derived, never stored: posted = `SUM(ledger_entries.amount)`; held = `SUM(holds.amount)` where `ACTIVE`; available = posted - held.
- Ledger entries are append-only. Never UPDATE or DELETE them.
- Every settled transfer creates at least two ledger entries summing to zero.
- Transactions live at the service layer; each money-moving service method is one transaction.
- Lock accounts with `SELECT ... FOR UPDATE` ordered by id ascending before spending; lock hold rows before capture/release.
- Idempotency keys are scoped per operation (`transfer:<key>`, `hold:<key>`) and stored with request hash + response for replay; same key + different body → `409`.
- Errors use RFC 7807 Problem Details (`type`, `title`, `status`, `detail`) with codes like `insufficient_funds`, `validation_error`, `idempotency_conflict`, `invalid_hold_state`. Map exceptions in one `@RestControllerAdvice`.
- All `/api/**` requests require `X-API-Key` compared against config value.
- Hold state transitions: `ACTIVE` → `CAPTURED` or `RELEASED`, exactly once.
- Database constraints are a safety net: `amount > 0`, foreign keys, uniqueness on idempotency key, append-only guard on ledger entries.

## Testing

- Unit tests for balance math, validation, state transitions (no Spring context).
- Integration tests against real PostgreSQL via Testcontainers.
- API tests via `MockMvc` / `TestRestTemplate` for status codes and Problem Details shape.
- Every invariant in `docs/PROJECT_PLAN.md` §8 gets at least one test; include concurrency tests (parallel spends from one account, duplicate idempotency key race).

## Scope discipline

- Follow the v1 scope in `docs/PROJECT_PLAN.md`; do not add v2 features (approval workflow, JWT/users, multi-currency, holds expiry, Kafka, UI) unless explicitly asked.
