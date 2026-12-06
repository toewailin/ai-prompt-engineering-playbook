# Golang + Gin — Antigravity Workspace Rules

## 1. Mandatory Plan-First Workflow (STRICT)
1. **Plan Before Code:** Never create, modify, or delete any files without first presenting a clear, step-by-step **Implementation Plan** (listing affected packages/files, interfaces, DB migrations, concurrency flow, and API contracts).
2. **Wait for Confirmation:** Always pause and wait for explicit user approval (e.g., "Confirm", "Proceed") before editing files or running terminal commands.
3. **Atomic Execution:** Implement approved plans in small, logical batches (e.g., `model` + `repository` first, then `service`, then `handler` + `middleware`). Do not touch unrelated files outside the agreed scope.
4. **Diagnose Before Fixing:** When debugging panics, deadlocks, or race conditions, identify and explain the root cause first before proposing or applying a fix.
5. **Verify After Coding:** After implementation, run mandatory verification commands (`go vet ./...`, `go test -race ./...`, and `golangci-lint run` if configured) to confirm zero regressions and zero data races.

---

## 2. Core Tech Stack & Tooling
- **Language:** Go 1.27+ (idiomatic Go, standard library first).
- **Web Framework:** Gin (`github.com/gin-gonic/gin` v1.12+). Prefer Gin over Fiber for `net/http` compatibility and long-term ecosystem stability.
- **Database & Cache:** MySQL (connection pooling, prepared statements, composite indexes), Redis (caching, Pub/Sub, distributed locks, rate limiting).
- **Real-Time:** WebSockets (Hub/Client pattern with bounded send channels and ping/pong heartbeats).
- **Logging & Diagnostics:** `log/slog` (structured JSON logging), `net/http/pprof`, `go test -race`, `go fix`.
- **Zero-Bloat Policy:** Do NOT add third-party Go modules when the standard library (`net/http`, `context`, `sync`, `crypto/*`, `encoding/json`, `log/slog`) solves the requirement cleanly. Ask before adding any new dependency to `go.mod`.

---

## 3. Project Layout & Architecture Standards
Follow standard Go package boundaries and keep dependencies pointing inward:
```text
cmd/server/           # Entrypoint, config loading, DI wiring, graceful shutdown
internal/
├── config/           # Environment & typed config structs
├── handler/          # Thin Gin HTTP/WS handlers (bind, validate, call service, map error)
├── middleware/       # Auth, RBAC, rate limiting, request ID, recovery, CORS
├── service/          # Core business logic, transactions, concurrency orchestration
├── repository/       # MySQL & Redis data access (interfaces defined by consumers)
├── model/            # Domain structs, DTOs, request/response envelopes
└── pkg/              # Shared internal utilities (pagination, crypto, errors)
```
- **Thin Handlers:** Never place SQL queries or business rules inside Gin handlers.
- **Dependency Injection:** Inject dependencies explicitly via constructors (`NewOrderService(repo, cache, logger)`). Avoid global mutable state.

---

## 4. Concurrency, Performance & Database Rules
- **Context Propagation:** Pass `ctx context.Context` as the first parameter to every service, repository, DB, and Redis call. Derive request contexts from `c.Request.Context()`.
- **Goroutine Safety:** Never spawn fire-and-forget goroutines without lifecycle ownership, cancellation (`ctx.Done()`), or `sync.WaitGroup` tracking. Enforce graceful shutdown via `signal.NotifyContext`.
- **WebSocket Backpressure:** Never block the central broadcast loop on a slow client. Use buffered per-client send channels and drop/disconnect stalled clients cleanly.
- **Millions-of-Rows Scalability:**
  - Always select explicit columns (`SELECT id, ...`); forbid `SELECT *`.
  - Design composite MySQL indexes using the Leftmost Prefix Rule.
  - Wrap financial or multi-table state changes in explicit DB transactions with `SELECT ... FOR UPDATE` row locking where concurrency conflicts can occur.
  - Configure `sql.DB` pool limits (`SetMaxOpenConns`, `SetMaxIdleConns`, `SetConnMaxLifetime`) explicitly.
  - Use integer minor units (`int64`) or fixed-precision decimal types for currency—never `float64`.

---

## 5. Standardized Pagination & Error Handling
- **Reusable Pagination:** All list endpoints MUST use a shared pagination helper supporting `[10, 15, 30, 50, 100]` rows per page (default `15`), defaulting to primary-key descending order (`ORDER BY id DESC`) or cursor pagination for high-offset tables.
- **Explicit Error Handling:** Never ignore errors (`_ = ...`) or `panic()` in request paths. Wrap errors with context (`fmt.Errorf("orderRepo.FindByID: %w", err)`), define sentinel errors in `internal/service`, and map them consistently to HTTP status codes in handlers.

---

## 6. Communication & Code Style
- **Language:** Write all code, comments, SQL migrations, and commit messages in **English**. Provide plans and explanations in concise English (or Burmese when prompted in Burmese).
- **Direct Output:** Skip beginner Go tutorials. Provide complete, compilable files with exact package names and imports—no `// ... rest of code` placeholders.
- **No Guessing:** If concurrency guarantees, transaction isolation levels, or API contracts are ambiguous, ask 2–3 concise clarifying questions before planning.