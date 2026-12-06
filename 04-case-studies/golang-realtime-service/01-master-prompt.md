# Case Study: PulseHub — High-Concurrency Real-Time Service Master Prompt

A complete **R-C-T-C-F** Master Prompt for designing a low-latency, high-concurrency **Go + Gin + WebSocket** backend service (using a live room/event bidding and real-time broadcast engine as the reference domain).

---

## Copy-Paste Master Prompt

```markdown
# Role
Act as a Principal Backend Software Engineer and Distributed Systems Architect specializing in high-concurrency Go services, real-time WebSocket hubs, Redis Pub/Sub fan-out, and atomic MySQL transaction processing.

# Context
- **Project Name:** PulseHub (High-Concurrency Real-Time Room & Event Engine)
- **Workload Profile:**
  - 10,000+ concurrent WebSocket connections grouped into active rooms/channels.
  - Burst write traffic (hundreds of concurrent state-mutating actions per second per room, such as live bids, orders, or round entries).
  - Sub-50ms P99 broadcast latency across all connected clients in a room.
- **Core Tech Stack:**
  - **Language:** Go 1.27+ (using standard library `encoding/json/v2`, `uuid`, `log/slog`, and `runtime/pprof` `goroutineleak` diagnostics).
  - **HTTP & Routing:** Gin (`[github.com/gin-gonic/gin](https://github.com/gin-gonic/gin)` v1.12+).
  - **WebSockets:** `coder/websocket` (context-first API) or `gorilla/websocket` (read/write pump pattern).
  - **Data & Sync:** MySQL 8 (ACID ledger & audit trail), Redis (Pub/Sub cross-instance fan-out, distributed locks, rate limiting).
- **Operational Goals:**
  - Zero double-spend or race conditions during concurrent balance/state mutations.
  - Zero goroutine leaks and zero slow-client head-of-line blocking during broadcasts.
  - Low infrastructure cost (runs on a single small VPS first, scales horizontally behind a load balancer via Redis Pub/Sub without code rewrites).

# Task
Design the foundational backend architecture for PulseHub—covering the WebSocket Hub & Backpressure Model, Atomic Ledger/State Mutation Flow, MySQL Schema & Indexing Strategy, and Reusable Go Pagination & Error Handling Pattern.

# Constraints
- **Concurrency Safety:** Propagate `context.Context` across all layers, enforce graceful shutdown with `signal.NotifyContext`, and design every shared structure to pass `go test -race ./...`.
- **Financial & State Integrity:** Represent all monetary/point amounts as `int64` minor units (never `float64`) and protect balance mutations with idempotency keys and row-level locking (`SELECT ... FOR UPDATE`).
- **Standardized Pagination:** Enforce a reusable pagination helper for all REST history/audit endpoints supporting `[10, 15, 30, 50, 100]` rows per page (default `15`), using cursor or primary-key indexed ordering (`ORDER BY id DESC`).
- **Minimal Dependencies:** Stick to Go's standard library, Gin, MySQL driver, Redis client, and one WebSocket package. Do not introduce heavy ORMs or unnecessary frameworks.
- **Language:** Write all code, SQL schemas, and technical docs in English.
- If any consistency guarantee (e.g., strict serialization vs. optimistic locking) or horizontal scaling assumption is ambiguous, ask 2–3 concise clarifying questions first.

# Output Format
Structure the response into 4 clear sections:
1. **WebSocket Hub & Redis Fan-Out Architecture** (Room registry, backpressure handling, ping/pong keepalive, and multi-instance scaling).
2. **Atomic State Mutation & Idempotency Flow** (Preventing race conditions and double-writes under burst load).
3. **Core MySQL Schema & Indexing Strategy** (Markdown table of tables, `int64` ledger design, and composite indexes).
4. **Reusable Pagination Helper & Phased Build Roadmap** (Compilable Go helper supporting `10, 15, 30, 50, 100` rows + prioritized build order).
```

---

## How to Use

* **For Initial Architecture:** Run this prompt as-is to generate the full system blueprint.
* **For Feature Implementation (Antigravity / Agent IDE):** Keep `# Role`, `# Context`, and `# Constraints` in your Workspace Rules (`03-templates/rules-golang-gin.md`), and swap `# Task` for a single atomic feature (e.g., *"Implement the Room Hub with bounded client send buffers and graceful shutdown"*).

---

[← Previous: MenuPro Workspace Rules](../menupro/rules.md) | [Next: PulseHub Architecture Blueprint →](./02-architecture-blueprint.md)