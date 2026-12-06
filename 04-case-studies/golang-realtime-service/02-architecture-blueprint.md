# Case Study: PulseHub — Architecture Blueprint

A production-ready backend architecture for **PulseHub** (High-Concurrency Real-Time Room & Event Engine) built with **Go 1.27+**, **Gin v1.12+**, `coder/websocket`, **MySQL 8**, and **Redis**.

---

## 1. WebSocket Hub & Redis Fan-Out Architecture

To sustain 10,000+ concurrent connections with sub-50ms P99 broadcast latency and zero head-of-line blocking, each room runs an isolated registry backed by bounded per-client channels and a Redis Pub/Sub bridge for horizontal scaling.

### Connection & Backpressure Flow
1. **Upgrade (`Gin` + `coder/websocket`):** A Gin handler authenticates the JWT/session, upgrades the connection via `websocket.Accept(c.Writer, c.Request, opts)`, and registers the client into a sharded `Hub` keyed by `room_id`.
2. **Non-Blocking Fan-Out (Backpressure):** Every `Client` owns a bounded send channel (`send chan []byte`, e.g., capacity `64`). When broadcasting a pre-marshaled JSON payload to a room, the hub uses a non-blocking `select`:
   * If `client.send` has space, enqueue immediately.
   * If `client.send` is full (slow or stalled client), evict and close that client cleanly instead of blocking the room loop for healthy clients.
3. **Write Pump & Heartbeat:** Each client runs a single dedicated write goroutine (preventing concurrent writes to the socket) that drains `client.send` with a write deadline (e.g., 5s) and sends periodic `conn.Ping(ctx)` heartbeats (every 25s) to detect dead mobile/NAT connections.
4. **Horizontal Scaling via Redis Pub/Sub:**
   * **Single VPS:** Broadcasts publish directly to the local `Hub`.
   * **Multi-Instance:** When a room state mutates, the service publishes the event to Redis channel `room:<room_id>:events`. Every Go instance subscribes only to channels for rooms that currently have local clients, then fans out locally.
5. **Leak Detection & Graceful Shutdown:** Mount `net/http/pprof` on an internal admin port to monitor `/debug/pprof/goroutineleak` (GA in Go 1.27), and wire `signal.NotifyContext` so `SIGTERM` drains active HTTP requests and sends `websocket.StatusGoingAway` close frames cleanly.

---

## 2. Atomic State Mutation & Idempotency Flow

Under burst write traffic (hundreds of concurrent bids/orders/entries per second), protecting balances and room state requires **idempotency keys**, **pessimistic row locking**, and **post-commit broadcasting**.

### Step-by-Step Mutation Lifecycle
1. **Rate Limit & Deduplicate (Redis):**
   * Client sends `Idempotency-Key` (UUIDv7) in the request header.
   * Check Redis `SET idemp:<user_id>:<key> "processing" NX EX 60`. If already present, return the cached result or `409 Conflict` immediately before touching MySQL.
2. **Atomic MySQL Transaction:**
   * `BEGIN` transaction with `context.Context` timeout (e.g., 3s).
   * Lock the user's wallet row: `SELECT balance FROM wallets WHERE user_id = ? FOR UPDATE`.
   * Verify `balance >= amount` (all amounts stored as `int64` minor units).
   * Deduct balance, insert immutable row into `ledger_entries`, and insert the room action into `room_events` (with a `UNIQUE(idempotency_key)` DB constraint as the final safety net).
   * `COMMIT`.
3. **Post-Commit Broadcast (Never Inside the Transaction):**
   * Only **after** `tx.Commit()` succeeds, serialize the event once using `encoding/json/v2` and publish it to Redis Pub/Sub (and local `Hub`).
   * Publishing inside the DB transaction risks broadcasting phantom events if the commit rolls back or holding DB locks while waiting on Redis I/O.

---

## 3. Core MySQL Schema & Indexing Strategy

All monetary/point fields use `BIGINT` (`int64` minor units—never `FLOAT`/`DOUBLE`). Primary keys use `BIGINT UNSIGNED AUTO_INCREMENT` for compact clustered B-Tree indexes and fast `ORDER BY id DESC` pagination, paired with standard library Go 1.27 `uuid.NewV7()` (`BINARY(16)` or `CHAR(36)`) for external time-sortable identifiers.

| Table | Key Columns | Critical Composite Indexes | Purpose & Performance Note |
| :--- | :--- | :--- | :--- |
| `rooms` | `id`, `public_id` (UUIDv7), `status`, `round_no`, `updated_at` | `(status, id)`, `UNIQUE(public_id)` | Active room registry and current round state. |
| `wallets` | `user_id` (PK), `balance` (`BIGINT`), `version`, `updated_at` | `PRIMARY(user_id)` | Single-row lock target (`FOR UPDATE`) during mutations. |
| `ledger_entries` | `id`, `user_id`, `room_id`, `idempotency_key`, `delta` (`BIGINT`), `balance_after` (`BIGINT`), `created_at` | `(user_id, id)`, `UNIQUE(idempotency_key)` | Append-only financial audit log; never `UPDATE` or `DELETE`. |
| `room_events` | `id`, `room_id`, `round_no`, `user_id`, `action_type`, `amount` (`BIGINT`), `created_at` | `(room_id, round_no, id)`, `(user_id, id)` | High-write event log; indexed for fast room replay and user history. |
| `room_snapshots` | `id`, `room_id`, `round_no`, `total_volume` (`BIGINT`), `event_count`, `settled_at` | `UNIQUE(room_id, round_no)` | Pre-aggregated round summaries so dashboards never `SUM()` millions of `room_events` rows. |

---

## 4. Reusable Pagination Helper & Phased Build Roadmap

### A. Reusable Go + Gin Pagination Helper (`internal/pkg/pagination/pagination.go`)
Enforces the global `[10, 15, 30, 50, 100]` row-size contract (default `15`) across all REST endpoints.

```go
package pagination

import (
	"slices"
	"strconv"

	"[github.com/gin-gonic/gin](https://github.com/gin-gonic/gin)"
)

const (
	DefaultPage    = 1
	DefaultPerPage = 15
)

var AllowedPerPage = []int{10, 15, 30, 50, 100}

type Params struct {
	Page    int
	PerPage int
	Offset  int
}

type Meta struct {
	CurrentPage int   `json:"current_page"`
	PerPage     int   `json:"per_page"`
	Total       int64 `json:"total"`
	LastPage    int   `json:"last_page"`
}

type Response[T any] struct {
	Data []T  `json:"data"`
	Meta Meta `json:"meta"`
}

// Parse extracts and validates page & per_page query parameters from a Gin context.
func Parse(c *gin.Context) Params {
	page, err := strconv.Atoi(c.DefaultQuery("page", "1"))
	if err != nil || page < 1 {
		page = DefaultPage
	}

	perPage, err := strconv.Atoi(c.DefaultQuery("per_page", "15"))
	if err != nil || !slices.Contains(AllowedPerPage, perPage) {
		perPage = DefaultPerPage
	}

	return Params{
		Page:    page,
		PerPage: perPage,
		Offset:  (page - 1) * perPage,
	}
}

// NewResponse builds a standardized paginated JSON envelope.
func NewResponse[T any](items []T, total int64, p Params) Response[T] {
	if items == nil {
		items = []T{} // Ensure JSON encodes [] rather than null
	}

	lastPage := int((total + int64(p.PerPage) - 1) / int64(p.PerPage))
	if lastPage < 1 {
		lastPage = 1
	}

	return Response[T]{
		Data: items,
		Meta: Meta{
			CurrentPage: p.Page,
			PerPage:     p.PerPage,
			Total:       total,
			LastPage:    lastPage,
		},
	}
}
```

### B. Phased Development Roadmap
1. **Phase 1: Core Skeleton & Observability (Week 1)**
   * Standard project layout (`cmd/server`, `internal/*`), typed config, `log/slog`, MySQL/Redis connection pools, and graceful shutdown (`signal.NotifyContext`).
   * Gin v1.12 router with recovery, request ID, auth middleware, `pagination` package, and internal `pprof` (`/debug/pprof/goroutineleak`).
2. **Phase 2: WebSocket Hub & Room Broadcasts (Week 2)**
   * `coder/websocket` upgrade handler, sharded `Hub`, bounded client send channels, ping/pong heartbeats, and slow-client eviction.
   * Load test with 10,000 simulated clients and run `go test -race ./...`.
3. **Phase 3: Atomic Ledger & Idempotent Mutations (Week 3)**
   * Wallet locking (`SELECT ... FOR UPDATE`), `ledger_entries` append-only writes, Redis + DB `idempotency_key` enforcement, and post-commit event publishing.
4. **Phase 4: Horizontal Scaling & Settlement (Week 4)**
   * Redis Pub/Sub cross-instance room fan-out, `room_snapshots` round aggregation worker, and zero-downtime deployment script.

---

[← Previous: PulseHub Master Prompt](./01-master-prompt.md) | [Back to README →](../../README.md)