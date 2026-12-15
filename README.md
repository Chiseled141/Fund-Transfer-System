# Fund-Transfer-System

A REST API that lets clients move money between internal accounts safely.

Safety is the whole point of this project:

1. **Double-entry ledger** — every movement is recorded twice, so money is never lost or created.
2. **Idempotency** — clients can retry a request without moving money twice.
3. **Concurrency safety** — two concurrent requests cannot spend the same balance twice (database locking + transactions).

## Stack

- Java 21
- Spring Boot 3.x
- Maven
- PostgreSQL 16
- Flyway (SQL migrations)
- Docker Compose (local database)

## Status

Early development. See [docs/PROJECT_PLAN.md](docs/PROJECT_PLAN.md) for scope, domain model, API surface, and milestones.

## Planned usage

Once Milestone 0 (project skeleton) is in place:

```bash
docker compose up -d      # start local PostgreSQL
./mvnw spring-boot:run    # run the API
./mvnw test               # run tests
./mvnw package            # build target/fund-transfer-system-*.jar
```

API health check: `GET http://localhost:8080/actuator/health`

## API overview (v1)

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/v1/accounts` | Create customer account |
| GET | `/api/v1/accounts/{id}` | Account details |
| GET | `/api/v1/accounts/{id}/balance` | Posted and available balance |
| POST | `/api/v1/accounts/{id}/deposits` | Fund from system cash |
| POST | `/api/v1/transfers` | Immediate transfer (idempotent) |
| GET | `/api/v1/transfers/{id}` | Transfer status |
| POST | `/api/v1/holds` | Create hold (idempotent) |
| POST | `/api/v1/holds/{id}/capture` | Capture hold into transfer |
| POST | `/api/v1/holds/{id}/release` | Release hold |

All `/api/**` requests require an `X-API-Key` header.
