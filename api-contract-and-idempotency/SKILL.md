---
name: api-contract-and-idempotency
description: "Distributed backend API contract, idempotency, webhook verification, and resilient error-handling engineering system for Node/Express, Next.js, FastAPI, Django, and Spring Boot services. Eliminates duplicate charges and double-writes under network retries, unverified or replayed webhook deliveries, inconsistent error payloads, unbounded offset pagination, breaking schema changes, and retry storms. Use whenever designing, building, auditing, or refactoring REST/HTTP APIs, payment or order endpoints, webhook consumers, background job triggers, or third-party API integrations—even if the user does not name the skill."
---

# API Contract & Idempotency (Foolproof Backend Engineering System)

This skill eliminates distributed failure modes in HTTP APIs and asynchronous integrations by enforcing **atomic idempotency state machines**, **cryptographically verified webhook ingestion**, **RFC 9457 problem contracts**, and **bounded pagination and retry discipline**.

- **Zero framework bloat:** Implement patterns directly using the project's native web framework (`Express`, `Next.js Route Handlers`, `FastAPI`, `Django`, `Spring Boot`), schema validator (`Zod`, `Pydantic`), and database/cache (`PostgreSQL`, `Redis`) without introducing heavy enterprise wrappers.
- **Complete production spec:** Exact state-machine transitions, webhook verification rules, error envelopes, and failure-mode controls live in [Operations Reference](#operations-reference) and [API Resilience & Idempotency Matrix](#api-resilience--idempotency-matrix).

## Workflow

1. **Classify endpoints by side-effect risk and contract boundary first.**
   - Audit every route in the service and separate **safe/idempotent reads** (`GET`, `HEAD`), **naturally idempotent replacements** (`PUT`, `DELETE`), **non-idempotent state mutations** (`POST`, `PATCH` for payments, orders, credits, bookings, emails, or job dispatches), and **external webhook receivers**.
2. **Enforce atomic Idempotency-Key locks on all critical mutations.**
   - Require an `Idempotency-Key` header (UUIDv4/ULID, `16–128` chars) on every non-idempotent write endpoint.
   - Insert an atomic `IN_PROGRESS` lock row into PostgreSQL/Redis with a SHA-256 fingerprint of the canonical request payload *before* executing side effects, returning cached responses on exact replays and `422 Unprocessable Entity` on payload mismatches.
3. **Harden webhook receivers and outbound third-party calls.**
   - Verify raw-body HMAC signatures using constant-time comparison, reject stale timestamps (`> 300s`), deduplicate by provider `event_id` in a unique database table, and acknowledge (`200`/`202`) fast while processing heavy work asynchronously with a Dead-Letter Queue (`DLQ`).
4. **Standardize error envelopes, pagination, timeouts, and versioning.**
   - Return RFC 9457 `application/problem+json` errors with correlation `trace_id`s, enforce cursor-based pagination with hard `limit <= 100` caps, and verify every item in [Delivery Gate Checklist](#delivery-gate-checklist-run-before-reporting) before reporting.

## Mandatory Guardrails

- **Never execute side effects before acquiring the idempotency lock:** Checking `SELECT` first and `INSERT` later creates a race window; always use an atomic `INSERT ... ON CONFLICT DO NOTHING` (or Redis `SET NX PX`) state record.
- **Never hash parsed JSON objects directly:** Hash the canonicalized payload (sorted keys or raw request bytes) so semantically identical retries with reordered JSON keys do not trigger false `422` payload-mismatch errors.
- **Never verify webhook HMAC against re-serialized JSON:** Always compute the signature over the exact raw request byte buffer (`req.rawBody` / `await request.text()`), as whitespace or key-order changes invalidate cryptographic digests.
- **Never return raw stack traces, SQL errors, or unbounded lists:** Every error response must conform to RFC 9457 Problem Details, and every collection endpoint must enforce a strict `limit` ceiling (`default: 20`, `max: 100`).

---

## Operations Reference

### A. Atomic Idempotency State Machine (`POST` / `PATCH` Mutations)

1. **Idempotency Record Schema & Lifecycle:**
   - Maintain an `idempotency_keys` table scoped by `(tenant_id, idempotency_key)` with columns: `request_hash` (SHA-256), `status` (`IN_PROGRESS`, `COMPLETED`, `FAILED`), `response_status`, `response_headers`, `response_body`, `locked_until`, and `expires_at` (`24h–72h` TTL).
   - **Step 1 — Atomic Claim:** Execute `INSERT INTO idempotency_keys (tenant_id, idempotency_key, request_hash, status, locked_until, expires_at) VALUES (...) ON CONFLICT DO NOTHING`.
   - **Step 2 — Collision Handling:** If `0` rows were inserted, fetch the existing record:
     - If `existing.request_hash !== current_hash`: return `422 Unprocessable Entity` (`idempotency_key_reused_with_different_payload`).
     - If `existing.status === 'COMPLETED'`: immediately replay the stored `response_status`, `response_headers`, and `response_body` with header `Idempotent-Replayed: true`.
     - If `existing.status === 'IN_PROGRESS'` and `existing.locked_until > NOW()`: return `409 Conflict` with `Retry-After: 2` so concurrent in-flight retries wait instead of double-executing.
     - If `existing.status === 'FAILED'` (transient 5xx) or `locked_until <= NOW()` (crashed worker lease expired): atomically reclaim via `UPDATE ... WHERE status = $old_status AND locked_until = $old_lock` and re-execute.
   - **Step 3 — Atomic Commit:** Persist the final response (`COMPLETED` for `2xx`/`4xx` deterministic outcomes; `FAILED` for retryable `5xx` errors) in the same database transaction as the business mutation whenever possible.
2. **Natural Idempotency for `PUT` and `DELETE`:**
   - Design `PUT /resources/{id}` as a full state replacement (or `INSERT ... ON CONFLICT (id) DO UPDATE`) rather than an incremental counter (`balance = balance + 10`), and make `DELETE /resources/{id}` return `204 No Content` (or idempotent `200`) even if the resource was already deleted by an earlier retry.

### B. Webhook Ingestion & Outbound Delivery Resilience

3. **Five-Step Inbound Webhook Pipeline:**
   - **Read Raw Bytes:** Capture the exact unparsed byte stream before any JSON middleware runs.
   - **Verify Timestamp Tolerance:** Extract the provider timestamp header (`t=...` or `X-Webhook-Timestamp`) and reject payloads older than `300 seconds` (`401 Unauthorized`) to block replay attacks.
   - **Constant-Time HMAC Check:** Compute `HMAC-SHA256(webhook_secret, `${timestamp}.${rawBody}`)` and compare using `crypto.timingSafeEqual` (Python `hmac.compare_digest`).
   - **Event Deduplication:** Insert `provider_event_id` into a `processed_webhook_events` table with a `UNIQUE` constraint; if conflict occurs, return `200 OK` immediately without reprocessing.
   - **Fast Ack + Async Queue:** Enqueue heavy downstream work onto a durable job queue and return `200`/`202` within `< 2 seconds` so the webhook provider does not time out and trigger retry storms.
4. **Outbound Webhook & Third-Party Call Hygiene:**
   - Sign outbound webhooks with `X-Webhook-Id`, `X-Webhook-Timestamp`, and `X-Webhook-Signature` (`v1=<hex>`), propagate `Idempotency-Key` headers to upstream APIs (Stripe, Razorpay, banking/cloud providers), and enforce explicit connect/read timeouts (`3s` connect, `10s` read).
   - Retry outbound failures exclusively on network errors, `408`, `429` (honoring `Retry-After`), and `502`/`503`/`504` using capped exponential backoff with full jitter (`min(max_delay, base * 2^attempt) * random(0, 1)`), routing exhausted jobs to a **Dead-Letter Queue (`DLQ`)**.

### C. Strict API Contracts, Versioning & Pagination

5. **RFC 9457 Problem Details Error Envelope:**
   - Return `Content-Type: application/problem+json` for every `4xx` and `5xx` response with consistent fields:
     ```json
     {
       "type": "[https://api.example.com/errors/insufficient-balance](https://api.example.com/errors/insufficient-balance)",
       "title": "Insufficient Wallet Balance",
       "status": 422,
       "detail": "Available balance (450.00 INR) is less than required charge (500.00 INR).",
       "instance": "/v1/transfers/trf_98a7b6",
       "code": "INSUFFICIENT_BALANCE",
       "trace_id": "req_01JEB8X4K9M2N7P5Q3R1",
       "errors": [{ "field": "amount", "reason": "exceeds_available_balance" }]
     }
     ```
   - Never expose internal exception messages, stack traces, SQL table names, or framework defaults in production error payloads.
6. **Cursor-Based Pagination & Query Bounds:**
   - Use opaque Base64URL-encoded keyset cursors (`created_at, id`) with deterministic `ORDER BY created_at DESC, id DESC` instead of `OFFSET` pagination, preventing duplicate/skipped rows during live inserts and `O(N)` table scans.
   - Enforce strict query validation: `limit` clamped to `1..100` (default `20`), allowlisted `sort` fields, and `400 Bad Request` on unknown filter parameters when strict mode is enabled.
7. **Additive-Only API Evolution & Versioning:**
   - Version public APIs explicitly at the path or header boundary (`/v1/...`). Within a major version, allow only additive changes (new optional request fields, new response properties, new enum values with documented client fallback); ship breaking changes exclusively under `/v2/` with `Sunset` and `Deprecation` headers on `/v1/`.
8. **Rate Limiting & Overload Shedding Headers:**
   - Enforce token-bucket or sliding-window rate limits per API key / tenant / IP and emit standard `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`, and `Retry-After` headers on `429 Too Many Requests` responses.

---

## API Resilience & Idempotency Matrix

| # | Distributed Failure Mode | Root Cause | Mandatory Engineering Control |
| :--- | :--- | :--- | :--- |
| **1** | Double Charge / Duplicate Order | Client retries `POST` after network timeout | Atomic `Idempotency-Key` DB insert + cached response replay |
| **2** | Concurrent Retry Race | Two identical `POST` requests arrive `2ms` apart | `INSERT ... ON CONFLICT DO NOTHING` + `409 Conflict` (`Retry-After`) while `IN_PROGRESS` |
| **3** | Key Reuse with Altered Body | Client reuses UUID with different amount/item | SHA-256 canonical payload hash check -> `422 Unprocessable Entity` |
| **4** | Crashed Worker Deadlock | Process dies mid-flight leaving `IN_PROGRESS` stuck | Lease expiry column (`locked_until`) allowing safe atomic reclaim |
| **5** | Spoofed or Replayed Webhook | Unverified JSON body or replayed old capture | Raw-byte `timingSafeEqual` HMAC + `<= 300s` timestamp window + `event_id` unique table |
| **6** | Webhook Provider Retry Storm | Slow synchronous DB/email work causes `5s` timeout | Fast `< 2s` `202 Accepted` ack + durable queue + DLQ |
| **7** | Outbound Retry Thundering Herd | Synchronized fixed-interval retries slam upstream | Exponential backoff with full jitter + `Retry-After` + circuit breaker |
| **8** | Drifting / Slow `OFFSET` Pages | Live inserts shift offsets; `OFFSET 50000` scans rows | Keyset cursor pagination (`created_at, id`) + hard `limit <= 100` |
| **9** | Inconsistent Client Error Parsing | Ad-hoc `{ error: "..." }` vs `{ message: "..." }` shapes | Unified RFC 9457 `application/problem+json` envelope with `trace_id` |
| **10** | Breaking Client Integration | Renaming/removing response fields in place | Additive-only changes within `/v1/`; breaking changes isolated to `/v2/` |

---

## Delivery Gate Checklist (run before reporting)

- [ ] **Atomic Idempotency:** Every state-mutating `POST`/`PATCH` endpoint requires `Idempotency-Key`, claims an atomic DB/Redis lock before side effects, verifies canonical request SHA-256 hashes (`422` on mismatch), handles in-flight collisions (`409` + `Retry-After`), and replays completed responses
- [ ] **Webhook Verification & Deduplication:** All inbound webhooks verify raw-body HMAC signatures in constant time, enforce `<= 300s` timestamp freshness, deduplicate by unique `event_id`, and acknowledge within `< 2s`
- [ ] **RFC 9457 Problem Contracts:** All `4xx`/`5xx` responses emit `application/problem+json` with stable machine `code`, `status`, `detail`, and `trace_id`, with zero leaked stack traces or raw DB errors
- [ ] **Cursor Pagination & Input Bounds:** Collection endpoints use deterministic keyset cursors (`created_at, id`) with `limit` bounded to `1..100`, and all inputs pass strict `Zod`/`Pydantic` validation
- [ ] **Outbound Resilience:** External HTTP/API calls enforce explicit connect/read timeouts, propagate idempotency keys, retry transient failures with jittered backoff, and route exhausted jobs to a DLQ