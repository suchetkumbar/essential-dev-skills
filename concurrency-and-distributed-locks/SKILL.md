---
name: concurrency-and-distributed-locks
description: "Concurrency safety, race-condition prevention, and distributed locking engineering system for Node/TypeScript, Python, Go, Rust, Java, and PostgreSQL/Redis backends. Eliminates read-modify-write lost updates, inventory overselling, double-booking, overlapping cron executions, database deadlocks, split-brain lock overwrites, and unbounded Promise.all/goroutine resource exhaustion. Use whenever building counters, wallet/inventory mutations, booking systems, background workers, scheduled jobs, parallel batch processors, or distributed coordination logic—even if the user does not name the skill."
---

# Concurrency & Distributed Locks (Race-Condition-Proof System)

This skill eliminates non-deterministic bugs in concurrent and horizontally scaled applications by enforcing **atomic compare-and-swap mutations**, **fencing-token distributed leases**, **deadlock-free lock ordering**, and **bounded parallelism**.

- **Zero wrapper bloat:** Implement controls directly using native database primitives (`PostgreSQL`, `MySQL`), Redis (`SET NX PX` + Lua), and runtime concurrency limiters (`p-limit`, semaphores, `asyncio.Semaphore`, Go `errgroup`) without heavy external consensus clusters unless strictly required.
- **Complete concurrency spec:** Exact locking selection rules, fencing-token mechanics, deadlock prevention invariants, and bounded fan-out patterns live in [Operations Reference](#operations-reference) and [Concurrency & Locking Controls Matrix](#concurrency--locking-controls-matrix).

## Workflow

1. **Identify shared mutable state and contention hotspots first.**
   - Audit every endpoint, worker, and cron job for `read-modify-write` sequences (fetch row -> compute in app memory -> write back), multi-row balance/inventory transfers, and singleton tasks running across multiple replicas.
   - Classify contention level: **low contention** (user profile edits), **high single-row contention** (flash-sale stock, ticket seats, credits), or **cross-process coordination** (cron jobs, leader tasks, external API syncs).
2. **Replace app-memory math with atomic DB or CAS operations.**
   - Move increments, decrements, and conditional state transitions directly into SQL (`UPDATE ... SET stock = stock - $1 WHERE id = $2 AND stock >= $1`) or optimistic `version` compare-and-swap checks—never compute authoritative state in JavaScript/Python memory outside a lock.
3. **Select the right lock strategy and enforce deadlock-free ordering.**
   - Use **Optimistic Concurrency Control (`version` column)** for read-heavy entities, **Pessimistic Row Locks (`SELECT ... FOR UPDATE`)** strictly inside short transactions with deterministic sorted ID lock ordering, and **`SKIP LOCKED`** for competing worker queues.
   - Use **TTL-bounded distributed leases with monotonic fencing tokens** for cross-service coordination.
4. **Bound all parallel fan-out and verify under simulated contention.**
   - Replace unbounded `Promise.all(items.map(...))` or uncapped task spawns with fixed-concurrency worker pools, and verify every item in [Delivery Gate Checklist](#delivery-gate-checklist-run-before-reporting) before reporting.

## Mandatory Guardrails

- **Never perform `read-modify-write` outside a transaction or atomic predicate:** Fetching `balance` into app memory, subtracting in code, and running a plain `UPDATE` guarantees lost updates under concurrent requests.
- **Never hold database locks across network or LLM I/O:** Calling Stripe, sending emails, or awaiting an external HTTP API while holding `SELECT ... FOR UPDATE` exhausts the connection pool and cascades into timeouts.
- **Never use non-atomic lock release or missing TTLs:** Acquiring a Redis lock without an expiry causes permanent deadlocks on worker crashes; releasing with a plain `DEL key` deletes another worker's lock if your lease expired—always verify ownership token via Lua script.
- **Never run unbounded parallel loops over dynamic arrays:** Passing `1,000+` rows into `Promise.all` or spawning uncapped threads/tasks crashes DB connection pools and triggers upstream `429` storms.

---

## Operations Reference

### A. Atomic SQL & Optimistic Concurrency Control (OCC)

1. **Conditional Atomic Updates (Preferred for Counters & Inventory):**
   - Execute validation and mutation in one atomic round-trip:
     ```sql
     UPDATE inventory
     SET available = available - $1, updated_at = NOW()
     WHERE product_id = $2 AND available >= $1
     RETURNING available;
     ```
   - If `0` rows are returned, fail deterministically with `409 Conflict` (`insufficient_stock`)—zero row-lock waiting or retry loops required.
2. **Optimistic Locking via Monotonic `version` Column:**
   - Add `version INT NOT NULL DEFAULT 1` to mutable domain entities (documents, tickets, settings).
   - Include `WHERE id = $1 AND version = $2` and increment `SET version = version + 1` on every update. On `0` affected rows, return `409 Conflict` so the caller reloads and merges cleanly instead of silently clobbering concurrent edits.

### B. Pessimistic Locking, Worker Queues & Deadlock Prevention

3. **Deterministic Lock Ordering (Zero Deadlocks):**
   - Whenever a transaction must lock multiple rows (e.g., transferring funds between `account_a` and `account_b`), always sort resource IDs lexicographically/numerically ascending before executing `SELECT ... FROM accounts WHERE id IN ($1, $2) ORDER BY id ASC FOR UPDATE`.
   - Enforcing a global lock acquisition order eliminates cyclic wait graphs (`A -> B` and `B -> A`) that cause database deadlocks.
4. **Lock-Free Competing Workers (`SKIP LOCKED`):**
   - Build PostgreSQL-backed job/task queues using `SELECT id FROM jobs WHERE status = 'queued' ORDER BY run_at ASC LIMIT $1 FOR UPDATE SKIP LOCKED`.
   - Multiple worker replicas pull strictly disjoint batches with zero blocking contention or duplicate claims.
5. **Short Transaction Discipline & Lock Timeouts:**
   - Set explicit `SET LOCAL lock_timeout = '3s'` and `SET LOCAL statement_timeout = '10s'` on contended transactions so stalled locks fail fast instead of piling up blocked connections.

### C. Distributed Leases & Fencing Tokens

6. **Safe Redis Lease Acquisition & Release:**
   - Acquire with a unique per-worker random token and mandatory expiry: `SET lock:{resource} {owner_token} NX PX {ttl_ms}`.
   - Release exclusively via an atomic Lua script that compares `redis.call("GET", KEYS[1]) == ARGV[1]` before calling `DEL`, preventing a slow worker from accidentally unlocking a successor's lease.
7. **Fencing Tokens for Split-Brain Protection:**
   - TTL-based locks alone cannot prevent a GC-paused or stalled worker from resuming after its lease expires and overwriting newer writes.
   - Attach a monotonically increasing `fencing_token` (from Postgres sequence or Redis `INCR`) to every lease acquisition and have the downstream database reject any write where `incoming_token <= last_applied_token`.
8. **Lease Renewal (Watchdog):**
   - For legitimate long-running tasks (exports, migrations), run a background lease-extension heartbeat at `ttl / 3` intervals and immediately abort local work if renewal fails (signaling lost leadership).

### D. Bounded Parallelism & Singleflight Coalescing

9. **Fixed-Concurrency Pools:**
   - Wrap dynamic fan-out work in an explicit concurrency cap (`p-limit(5)` in Node, `asyncio.Semaphore(10)` in Python, `errgroup.SetLimit(8)` in Go) sized strictly below the downstream DB pool limit and upstream API rate quota.
10. **Singleflight / Request Coalescing (Thundering Herd Defense):**
    - Deduplicate concurrent identical reads on cache misses (hot keys, JWKS fetches, config reloads) using an in-flight promise/map keyed by resource ID so `500` simultaneous requests trigger exactly `1` upstream query instead of `500`.

---

## Concurrency & Locking Controls Matrix

| # | Concurrency Failure Mode | Root Cause | Mandatory Engineering Control |
| :--- | :--- | :--- | :--- |
| **1** | Lost Update / Oversold Stock | App-memory `read-modify-write` race | Atomic SQL `WHERE available >= $1` or `version` CAS |
| **2** | Silent Overwrite on Edit | Blind `UPDATE` without version check | Optimistic `version = version + 1` returning `409 Conflict` |
| **3** | Database Deadlock (`40P01`) | Locking rows `(A, B)` and `(B, A)` across transactions | Sort lock target IDs ascending (`ORDER BY id ASC FOR UPDATE`) |
| **4** | Connection Pool Exhaustion | Holding DB locks during external HTTP/LLM calls | Complete external I/O outside transaction; set `lock_timeout = '3s'` |
| **5** | Duplicate Job Claiming | Workers running plain `SELECT` then `UPDATE` | `SELECT ... FOR UPDATE SKIP LOCKED` atomic claim |
| **6** | Permanent Lock Hang | Redis lock set without TTL; worker crashed | Mandatory `PX` TTL + owner-verified Lua script release |
| **7** | Split-Brain Stale Overwrite | Paused worker wakes after lock TTL expires | Monotonic `fencing_token` validated at destination DB |
| **8** | Unbounded Fan-Out Crash | `Promise.all(1000_items.map(...))` spike | Fixed semaphore / `p-limit` pool below DB & API limits |
| **9** | Cache Stampede on Hot Key | 500 concurrent misses hit DB simultaneously | Singleflight in-flight promise coalescing per key |
| **10** | Overlapping Cron Runs | Multiple container replicas fire same schedule | Postgres advisory lock (`pg_try_advisory_lock`) or Redis lease |

---

## Delivery Gate Checklist (run before reporting)

- [ ] **Atomic State Mutations:** Zero `read-modify-write` patterns exist outside atomic SQL predicates (`WHERE col >= $x`) or optimistic `version` compare-and-swap checks
- [ ] **Deadlock & Pool Safety:** Multi-row locks acquire targets in deterministic sorted order, transactions execute zero external network/LLM calls, and explicit `lock_timeout` bounds are configured
- [ ] **Distributed Lock Correctness:** Cross-process leases set explicit TTLs, release via owner-token verification (Lua/CAS), and enforce monotonic `fencing_token` checks on protected writes
- [ ] **Queue & Cron Exclusivity:** Competing workers use `SKIP LOCKED` atomic claims, and scheduled jobs guard against overlapping multi-replica execution
- [ ] **Bounded Concurrency & Coalescing:** Dynamic parallel loops use explicit concurrency caps, and hot-key cache misses coalesce via singleflight deduplication