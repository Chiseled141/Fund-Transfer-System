# Fund-Transfer-System — Project Plan (v1)

## 1. What we are building

A REST API that lets clients move money between internal accounts safely.

"Safe" means three things, and they are the whole point of the project:

1. Money is never lost or created — every movement is recorded twice (double-entry ledger).
2. A client can retry a request without moving money twice (idempotency).
3. Two concurrent requests cannot spend the same balance twice (database locking + transactions).

Stack: Java 21, Spring Boot 3.x, PostgreSQL 16, Flyway (SQL migrations), Docker Compose for local DB.

## 2. Plain-language glossary (since we're learning)

| Term | Meaning here |
| --- | --- |
| API | The set of HTTP endpoints clients call, e.g. `POST /api/v1/transfers`. |
| Auth (authentication) | How the caller proves who they are. v1: a static API key header. |
| Ledger entry | One line in the accounting book: "+100 on account A" or "-100 on account A". Never edited or deleted. |
| Double-entry | Every transfer creates at least two ledger entries whose sum is zero. Total money in the system never changes. |
| Balance | Not stored in a column. It is computed as the sum of an account's ledger entries. |
| Hold (reservation) | Money set aside on an account so it cannot be spent twice while a transfer is pending. |
| Idempotency key | A unique string the client sends with a request. Retrying with the same key returns the original result instead of executing again. |
| Invariant | A rule that must always be true, e.g. "no account's available balance goes negative". |

## 3. Scope

### In scope for v1

- Accounts: create, fetch, fetch balance (posted balance and available balance).
- Funding an account from a system "cash" account (keeps double-entry valid).
- Immediate transfers between accounts.
- Holds (reservations): create, capture (turn into a transfer), release.
- Idempotent transfer and hold creation via `Idempotency-Key` header.
- Simple API key authentication.
- Consistent JSON error responses.
- Tests covering the invariants and concurrency.

### Out of scope for v1 (v2+)

- Maker-checker approval workflow (PENDING -> APPROVED/REJECTED -> SETTLED).
- Automatic expiry of old holds (scheduled job).
- Multiple currencies and FX.
- User accounts, JWT login, roles (maker / checker / admin).
- External bank rails, webhooks, notifications, UI.
- Kafka / event streaming.

## 4. Domain model (database tables)

All amounts are stored as `BIGINT` minor units (cents) — never floating point.

```
accounts
  id            UUID primary key
  name          TEXT not null
  currency      CHAR(3) not null        -- 'USD' for v1
  type          TEXT not null           -- 'CUSTOMER' | 'SYSTEM_CASH'
  created_at    TIMESTAMPTZ not null

ledger_entries                        -- append-only; no UPDATE/DELETE allowed
  id            BIGSERIAL primary key
  transfer_id   UUID not null           -- groups entries of one movement
  account_id    UUID not null references accounts(id)
  amount        BIGINT not null         -- signed: +credit, -debit
  created_at    TIMESTAMPTZ not null

transfers
  id              UUID primary key
  from_account_id UUID not null
  to_account_id   UUID not null
  amount          BIGINT not null check (amount > 0)
  currency        CHAR(3) not null
  status          TEXT not null         -- 'SETTLED' | 'FAILED'
  created_at      TIMESTAMPTZ not null

holds
  id              UUID primary key
  account_id      UUID not null
  amount          BIGINT not null check (amount > 0)
  status          TEXT not null         -- 'ACTIVE' | 'CAPTURED' | 'RELEASED'
  created_at      TIMESTAMPTZ not null
  updated_at      TIMESTAMPTZ not null

idempotency_keys
  key             TEXT primary key      -- scoped per operation: e.g. 'transfer:<key>'
  request_hash    TEXT not null         -- detects same key with different body
  status_code     INT not null
  response_body   JSONB not null
  created_at      TIMESTAMPTZ not null
```

Derived values (always computed from the tables, never stored):

- posted balance = `SUM(ledger_entries.amount)` for the account
- held amount = `SUM(holds.amount)` where `status = 'ACTIVE'`
- available balance = posted balance - held amount

## 5. Core flows

### 5.1 Immediate transfer

1. Client sends `POST /api/v1/transfers` with `Idempotency-Key`.
2. Validate body and that both accounts exist and share currency.
3. Open one database transaction:
   - If the key already exists: return the stored response (or `409` if the request body differs).
   - Lock both accounts in a fixed order (by id) to prevent deadlocks.
   - Compute available balance of `from`. If `< amount`, fail with `422 insufficient_funds`.
   - Insert ledger entries: `-amount` on `from`, `+amount` on `to`.
   - Insert transfer row (`SETTLED`).
   - Store the idempotency record.
4. Commit and return `201`.

### 5.2 Hold

- `POST /api/v1/holds` reserves money: available drops, posted balance unchanged.
- `POST /api/v1/holds/{id}/capture` with a destination account converts it into a settled transfer.
- `POST /api/v1/holds/{id}/release` frees the reserved money.
- Capture and release lock the hold row and only work from `ACTIVE` (otherwise `409`).

### 5.3 Funding an account

- `POST /api/v1/accounts/{id}/deposits` posts a ledger pair against the system cash account.
- This keeps "sum of all ledger entries = 0" true and gives tests a way to create money.

## 6. API surface (v1)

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

Auth: header `X-API-Key: <key>` on every `/api/**` request, compared against a value from configuration.

Errors: RFC 7807 Problem Details (`type`, `title`, `status`, `detail`) with codes such as `insufficient_funds`, `validation_error`, `idempotency_conflict`, `invalid_hold_state`.

## 7. Architecture

A modular monolith — one Spring Boot app, one PostgreSQL database. No microservices, no message broker.

```
HTTP request
    |
    v
Controller (web layer)        -- routing, request validation, API key filter
    |
    v
Service (domain layer)        -- business rules, @Transactional boundaries
    |
    v
Repository (persistence)      -- Spring JDBC (JdbcClient) with explicit SQL
    |
    v
PostgreSQL                    -- the source of truth; invariants enforced here too
```

Package layout:

```
com.example.fundtransfer
  account/      AccountController, AccountService, AccountRepository
  ledger/       LedgerRepository (the double-entry writes)
  transfer/     TransferController, TransferService, TransferRepository
  hold/         HoldController, HoldService, HoldRepository
  idempotency/  IdempotencyService + repository (key lock + stored response)
  common/       ApiExceptionHandler, error types, money handling
  config/       ApiKeyFilter, security config, Jackson config
```

Key design choices, and why:

- **Spring JDBC (`JdbcClient`), not JPA.** Ledger writes are a few precise SQL statements. Writing the SQL yourself is the lesson; JPA hides locking and makes accidental updates easier.
- **Schema via Flyway.** `V1__init.sql` is reviewed SQL you can read; no Hibernate auto-DDL surprises.
- **Transactions at the service layer.** Each public service method that moves money is one transaction.
- **`SELECT ... FOR UPDATE` on accounts in id,asc order.** Serializes concurrent spends on the same account and avoids deadlocks between opposite-direction transfers.
- **UNIQUE constraint on idempotency key.** Even if two identical requests race, the database accepts exactly one.
- **Database constraints as a second safety net.** `amount > 0`, foreign keys, and a check/trigger forbidding `UPDATE`/`DELETE` on `ledger_entries`.
- **Errors are part of the API.** One `@RestControllerAdvice` maps exceptions to Problem Details.

## 8. Invariants (must always hold)

1. Every settled transfer has ledger entries summing to zero.
2. The sum of all ledger entries in the whole database is zero.
3. An account's available balance never goes below zero.
4. Ledger entries are append-only.
5. One idempotency key produces exactly one side effect, no matter how many retries.
6. A hold can go from `ACTIVE` to `CAPTURED` or `RELEASED` exactly once.

Each of these gets at least one test.

## 9. Milestones

| # | Deliverable | Done when |
| --- | --- | --- |
| 0 | Project skeleton: Gradle/Maven, Spring Boot, Docker Compose Postgres, Flyway, `/actuator/health` | `docker compose up -d` then app starts and reports healthy |
| 1 | Accounts + funding: schema, create account, deposit from system cash, balance endpoint | A deposit shows up as +balance, system cash goes -balance |
| 2 | Transfers: immediate transfer with idempotency, locking, error handling | Concurrent-spend test and retry test pass |
| 3 | Holds: create, capture, release, state rules | Hold lifecycle tests pass; available vs posted correct |
| 4 | Hardening & docs: API key filter, edge-case tests, README run instructions, AGENTS.md | Full test suite green; fresh clone runs with documented commands |

## 10. Testing strategy

- Unit tests: balance math, validation, state transitions (no Spring context needed).
- Integration tests: real PostgreSQL via Testcontainers; one test per invariant, plus two concurrency tests (parallel transfers from one account; duplicate idempotency key race).
- API tests: `MockMvc` / `TestRestTemplate` for status codes and Problem Details shape.

## 11. Open questions / possible v2 direction

- Approval workflow: who approves, what states, can an approver be the maker?
- Hold expiry: TTL per hold or global; what happens to expired holds (auto-release).
- Multi-currency: account-level currency only, FX not planned yet.
- Real auth: replace API key with JWT + roles (maker/checker/admin).
