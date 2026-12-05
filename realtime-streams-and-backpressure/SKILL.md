---
name: realtime-streams-and-backpressure
description: "Real-time transport, streaming resilience, and backpressure engineering system for Server-Sent Events (SSE), WebSockets, WebTransport, and live UI feeds across Next.js, Node/Express, FastAPI, Spring Boot, and React/TypeScript apps. Eliminates dropped events on mobile reconnects, reverse-proxy stream buffering, Cross-Site WebSocket Hijacking (CSWSH), leaked JWTs in query strings, zombie sockets, thundering-herd reconnect storms, and main-thread UI freezes under high-frequency bursts. Use whenever designing, building, auditing, or debugging SSE endpoints, WebSocket servers, AI token streams, live dashboards, collaborative cursors, or telemetry feeds—even if the user does not name the skill."
---

# Realtime Streams & Backpressure (Foolproof Streaming System)

This skill eliminates silent event loss, proxy buffering stalls, connection leaks, and client UI freezes in real-time applications by enforcing **protocol-fit transport selection**, **monotonic event replay buffers**, **zero-leak socket authentication**, and **bounded backpressure pipelines**.

- **Zero wrapper bloat:** Implement patterns directly using native browser primitives (`EventSource`, `fetch` streams, `WebSocket`, `ReadableStream`, `requestAnimationFrame`) and lightweight server runtimes (`ws`, `uWebSockets`, FastAPI `StreamingResponse`, Next.js Route Handlers) without heavy proprietary abstraction layers.
- **Complete streaming spec:** Exact transport selection rules, replay buffer mechanics, WebSocket security controls, and backpressure strategies live in [Operations Reference](#operations-reference) and [Realtime Transport & Backpressure Matrix](#realtime-transport--backpressure-matrix).

## Workflow

1. **Select the minimum viable transport protocol first.**
   - Default to **Server-Sent Events (`SSE`)** over HTTP/2 for one-way server-to-client delivery (AI token streaming, live dashboards, notifications, order trackers).
   - Upgrade to **WebSockets (`RFC 6455`)** only when bidirectional client-to-server chatter (`> 1 msg/sec`), binary payloads, or sub-100ms presence/collaboration is required; pair **WebTransport** with a WebSocket fallback when unreliable UDP datagrams or multi-stream isolation without TCP head-of-line blocking is needed.
2. **Eliminate proxy buffering and enforce heartbeat liveness.**
   - Configure `Content-Type: text/event-stream; charset=utf-8`, `Cache-Control: no-cache, no-transform`, `Connection: keep-alive`, and `X-Accel-Buffering: no` on SSE responses so Nginx, Cloudflare, and API gateways flush chunks immediately.
   - Attach periodic heartbeat pings (`15–25s` intervals) and server-side `AbortController` / `close` cleanup so dead sockets never leak memory or upstream LLM/DB streams.
3. **Wire monotonic event IDs and resumable replay buffers.**
   - Tag every outbound event with a monotonically increasing sequence `id` backed by a bounded Redis Stream or in-memory ring buffer (`TTL 2–5 min`), replaying missed frames whenever a reconnecting client presents `Last-Event-ID` or a resume cursor.
4. **Enforce socket security, jittered reconnects, and client backpressure.**
   - Authenticate WebSockets via strict `Origin` checks plus single-use short-lived tickets or first-message auth frames—never long-lived JWTs in URL query strings.
   - Protect clients against reconnect storms with capped exponential backoff + full jitter, and throttle high-frequency bursts (`> 60Hz`) via `requestAnimationFrame` coalescing or sliding-window drops before verifying [Delivery Gate Checklist](#delivery-gate-checklist-run-before-reporting).

## Mandatory Guardrails

- **Never put long-lived tokens or secrets in WebSocket URLs:** Query strings (`wss://.../ws?token=...`) leak into reverse-proxy access logs, browser history, and `Referer` headers; use same-origin `HttpOnly` cookies with strict `Origin` validation or a single-use short-lived (`<= 30s`) exchange ticket.
- **Never trust unvalidated `Origin` headers on cookie-authenticated WebSockets:** Browsers attach cookies automatically on cross-origin WebSocket handshakes; reject disallowed `Origin` headers with `403 Forbidden` to prevent Cross-Site WebSocket Hijacking (`CSWSH`).
- **Always abort upstream producers on client disconnect:** Bind `request.signal` (`AbortController`) to upstream LLM SDK streams, database cursors, and pub/sub subscriptions so abandoned tabs immediately stop compute and token burn.
- **Never trigger React/DOM state updates per incoming stream frame:** Coalesce rapid token chunks or telemetry ticks inside a mutable buffer flushed at `<= 60fps` (`requestAnimationFrame` or `16–50ms` batch window) so burst traffic never locks the main thread.

---

## Operations Reference

### A. Transport Selection & Proxy-Safe Framing

1. **Protocol Decision Matrix:**
   - **SSE (`text/event-stream`):** Use for LLM token streams, job progress, notifications, and live metrics; runs over standard HTTPS, multiplexes cleanly over HTTP/2 (avoiding HTTP/1.1's 6-connection browser cap), and natively supports `Last-Event-ID` reconnection. Use `fetch` + `ReadableStream` (instead of native `EventSource`) whenever `POST` bodies or custom `Authorization` headers are required.
   - **WebSockets (`wss://`):** Use for chat, multiplayer state, collaborative cursors, and voice interruption; enforce explicit JSON/binary frame schemas, max payload size caps (`<= 64 KB`), and per-connection rate limits (`e.g., 100 msgs/min`).
2. **Anti-Buffering & Incremental Chunk Parsing:**
   - Emit `X-Accel-Buffering: no` and `Cache-Control: no-cache, no-transform` at the route handler and edge proxy, and flush an initial comment frame (`: stream-open\n\n`) immediately upon connection.
   - On the client, accumulate incoming `Uint8Array` chunks with `TextDecoder({ stream: true })` and split strictly on `\n\n` event boundaries—never assume one HTTP `read()` chunk equals one complete SSE event.

### B. Resumable Delivery & Gap Recovery (`Last-Event-ID`)

3. **Bounded Ring Buffer & Replay Protocol:**
   - Maintain a per-channel ring buffer (Redis `XADD` with `MAXLEN ~ 1000` or bounded circular buffer) storing `(event_id, event_type, payload, timestamp)` for `2–5 minutes`.
   - On reconnect, inspect `Last-Event-ID` (SSE header) or `last_seq` (WebSocket resume handshake):
     - If `last_seq` exists inside the retention window, replay events `(last_seq + 1) ... latest` in exact order before switching to live pub/sub delivery.
     - If `last_seq` has expired from the retention window (`gap_detected`), emit a dedicated `reset` / `resync_required` control event instructing the client to fetch a fresh full snapshot over REST before resuming incremental patches.
4. **Client-Side Deduplication:**
   - Track `highestProcessedSeq` on the client and discard any replayed or out-of-order frame where `event.seq <= highestProcessedSeq` so duplicate deliveries remain strictly idempotent.

### C. WebSocket Authentication, Heartbeats & Lifecycle

5. **Zero-Leak Handshake & Revocation:**
   - **Same-Origin Web Apps:** Authenticate via `HttpOnly`, `Secure`, `SameSite=Lax` session cookies and validate the `Origin` header against an explicit allowlist during the HTTP `Upgrade` handshake.
   - **Cross-Origin / Mobile / Microservice Clients:** Issue a single-use, `30-second` TTL opaque ticket via an authenticated `POST /v1/ws-tickets` endpoint (stored in Redis `GETDEL`), or enforce **First-Message Auth** where unauthenticated sockets have `3 seconds` to send an `{ type: "auth", token }` frame before receiving any data.
   - Subscribe sockets to a `session:{sessionId}` revocation channel so user logout, password change, or permission downgrade immediately closes active sockets with RFC 6455 code `1008` (Policy Violation).
6. **Bidirectional Liveness & Clean Close Codes:**
   - Send protocol-level WebSocket `ping` frames (or SSE `: heartbeat\n\n` comments) every `20 seconds`; terminate connections missing a `pong` after `10 seconds` to purge half-open mobile NAT connections.
   - Emit semantic close codes: `1000` (Normal Closure), `1008` (Policy/Auth Violation), `1009` (Message Too Big), `1011` (Server Error), and `1013` (Try Again Later / Overload Shedding).

### D. Backpressure, Thundering Herd & UI Frame Coalescing

7. **Server-Side Slow-Consumer Protection:**
   - Monitor outbound socket buffer depth (`ws.bufferedAmount` / stream `desiredSize`); if a slow consumer exceeds a hard water mark (e.g., `256 KB` queued), apply per-topic coalescing (keep only latest state snapshot for gauges/cursors) or disconnect with `1008`/`1013` so one stalled client never causes server OOM.
8. **Jittered Reconnect & Visibility-Aware Throttling:**
   - Reconnect dropped streams using capped exponential backoff with full jitter: `delay = random(0, min(30_000, 500 * 2^attempt))`, resetting `attempt = 0` only after a connection stays healthy for `>= 5 seconds`.
   - Pause non-critical visual animations (`document.hidden === true`) while continuing lightweight state accumulation so returning to a background tab renders the latest state immediately without replaying thousands of stale frames.
9. **60fps Client Frame Coalescing:**
   - Buffer incoming high-frequency deltas (LLM token chunks, stock ticks, robotics telemetry) in a mutable ref/queue and flush to UI state once per `requestAnimationFrame` (`~16ms`) or `33ms` ticker, keeping React reconciliation cost constant regardless of server burst rate.

---

## Realtime Transport & Backpressure Matrix

| # | Streaming Failure Mode | Root Cause | Mandatory Engineering Control |
| :--- | :--- | :--- | :--- |
| **1** | Events Arrive All at Once at End | Nginx/Cloudflare buffering HTTP response | `X-Accel-Buffering: no`, `no-transform`, immediate `: open\n\n` flush |
| **2** | Dropped Messages on 4G/Wi-Fi Switch | Stateless reconnect without replay cursor | Monotonic `id` + bounded Redis/ring buffer + `Last-Event-ID` replay |
| **3** | Silent Stale Data After Long Offline | Replay window expired without client notice | Emit `resync_required` event when `last_seq < buffer.oldest_seq` |
| **4** | Cross-Site WebSocket Hijacking | Cookie-authed handshake ignoring `Origin` | Strict `Origin` allowlist check (`403` reject) on HTTP Upgrade |
| **5** | Leaked Auth Tokens in Server Logs | Passing JWT in `wss://.../ws?token=...` | Single-use `30s` Redis ticket or `3s`-timeout first-message auth |
| **6** | Zombie Sockets & Wasted LLM Tokens | Missing heartbeats or ignored `AbortSignal` | `20s` ping/pong timeout + `req.signal` abort wired to upstream producer |
| **7** | Server OOM from Slow Consumer | Unbounded write queue on stalled TCP socket | Check `bufferedAmount` / `desiredSize`; coalesce state or close (`1013`) |
| **8** | Reconnect Storm After Deploy | All clients reconnect at exact fixed intervals | Capped exponential backoff with full jitter + `Retry-After` jitter |
| **9** | Main-Thread Freeze on Burst Stream | `setState` called on every chunk/tick (`> 60Hz`) | Mutable ring/chunk buffer flushed on `requestAnimationFrame` (`<= 60fps`) |
| **10** | Corrupted Multi-Byte / Split JSON | Assuming 1 `read()` chunk = 1 SSE message | `TextDecoder({ stream: true })` + `\n\n` frame delimiter parser |

---

## Delivery Gate Checklist (run before reporting)

- [ ] **Transport & Proxy Hygiene:** One-way streams use SSE (`X-Accel-Buffering: no`, `Cache-Control: no-cache, no-transform`) with incremental `\n\n` framing; WebSockets are used only where duplex/binary throughput is required
- [ ] **Resumable Delivery:** Every event carries a monotonic `id` backed by a bounded replay buffer (`Last-Event-ID` / `last_seq`), with explicit `resync_required` fallback on buffer eviction and client-side sequence deduplication
- [ ] **Socket Security & Lifecycle:** WebSockets enforce strict `Origin` checks, never pass long-lived tokens in URL query strings, close immediately on session revocation (`1008`), run `20s` heartbeat pings, and abort upstream producers on disconnect
- [ ] **Server & Client Backpressure:** Server enforces max payload size (`<= 64 KB`), per-connection message rate limits, and outbound `bufferedAmount` bounds; client coalesces burst updates via `requestAnimationFrame` (`<= 60fps`)
- [ ] **Reconnect Resilience:** Client reconnects via capped exponential backoff with full jitter and gracefully handles `document.hidden` background tab transitions