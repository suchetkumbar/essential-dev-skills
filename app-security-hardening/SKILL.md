---
name: app-security-hardening
description: "Confidentiality and application security engineering system for auditing and hardening full-stack and AI-assisted ('vibe-coded') web apps against common exploits and business-logic loopholes. Prevents XSS in user profiles, IDOR URL tampering, unauthorized /admin access, exposed browser API keys, AI prompt injection, signup privilege escalation, client price tampering, fake payment callbacks, coupon/credit race conditions, negative order quantities, login code brute-forcing, SQL/NoSQL injection and missing RLS, .env Git leaks, and malicious file uploads. Use whenever building, reviewing, or securing authentication, payments, APIs, databases, AI endpoints, or file uploads—even if the user does not name the skill."
---

# App Security & Confidentiality Hardening

This skill eliminates common security loopholes in full-stack and AI-generated applications by enforcing **zero-trust server validation**, **atomic database state**, and **strict secret isolation**.

- **Zero code bloat:** Implement concise, idiomatic server-side checks tailored to the project's framework (`Next.js`, `Node/Express`, `FastAPI`, `Supabase/Firebase`) without bloating agent context.
- **Complete threat coverage:** Exact attack vectors and mandatory defenses for all 14 vulnerability classes live in [Vulnerability & Loophole Reference](#vulnerability--loophole-reference) and [Security Controls Matrix](#security-controls-matrix).

## Workflow

1. **Audit attack surface and secrets first.**
   - Inspect `.gitignore`, environment files, client-side environment prefixes (`NEXT_PUBLIC_`, `VITE_`), and API routes to identify exposed keys or unauthenticated endpoints before writing features.
   - Verify database Row-Level Security (RLS) policies and ORM query patterns across all user-owned tables.
2. **Enforce server-side authentication and authorization.**
   - Gate every protected route, server action, and API handler behind server-verified session middleware using `HttpOnly` cookies.
   - Scope every record lookup and mutation by the authenticated user's session ID and verified role.
3. **Harden inputs, business logic, and financial flows.**
   - Attach strict schema validation (such as `Zod` or `Pydantic`) to all incoming request bodies, query parameters, and file uploads.
   - Recalculate all pricing, discounts, and entitlements on the server and fulfill payments exclusively via signed provider webhooks.
4. **Run the self-check checklist before reporting.**
   - Verify every item in [Checklist](#checklist-run-before-reporting) passes, patch any remaining loopholes, and summarize what was secured.

## Mandatory Guardrails

- **Never trust client state:** Treat all URL parameters, request bodies, headers, cookies, and frontend role flags as attacker-controlled until validated on the server.
- **Fail closed by default:** Deny access (`401`/`403`) whenever a session, role check, webhook signature, or database policy is missing or ambiguous.
- **Atomic state mutations:** Wrap multi-step financial, inventory, and redemption operations in database transactions with row-level locks or conditional atomic updates.
- **Defense-in-depth headers:** Configure strict `Content-Security-Policy` (CSP), `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, and `Strict-Transport-Security` headers at the edge or server root.

## Vulnerability & Loophole Reference

### 1. Script in Username (Stored & Reflected XSS)
- **Attack Vector:** Injecting `<script>`, event handlers (`onerror=`), or `javascript:` URIs into `username`, bio, or comment fields to hijack visitor sessions.
- **Mandatory Defense:** Enforce strict character allowlists on usernames, HTML-encode all dynamic output, sanitize rich text with an allowlist sanitizer, and store session tokens exclusively in `HttpOnly`, `Secure`, `SameSite=Lax` cookies rather than `localStorage`.

### 2. Changing ID in URL (IDOR / BOLA)
- **Attack Vector:** Modifying numeric or predictable IDs in routes or API endpoints (`/api/orders/1042` to `/api/orders/1043`) to read or modify another user's records.
- **Mandatory Defense:** Always filter database queries by both the requested resource ID and the authenticated session's `userId` (or tenant ID), and use non-sequential UUIDv4/ULID identifiers.

### 3. Typing `/admin` (Broken Function-Level Access Control)
- **Attack Vector:** Navigating directly to `/admin` or calling admin API endpoints when authorization is only enforced by hiding UI links in the frontend.
- **Mandatory Defense:** Verify admin roles inside server-side middleware, server actions, and API route handlers on every request, returning `403 Forbidden` before executing any query or rendering privileged data.

### 4. API Key in Browser (Client-Side Secret Exposure)
- **Attack Vector:** Bundling private AI, payment, or database service-role keys into frontend JavaScript via `NEXT_PUBLIC_` or `VITE_` variables where anyone can inspect them in DevTools.
- **Mandatory Defense:** Keep all secret keys strictly in server-only environment variables behind backend proxy routes, restrict public client keys (such as Maps) by HTTP referrer/domain, and rotate any leaked key immediately.

### 5. Prompt Injecting the AI (LLM Jailbreak & Tool Abuse)
- **Attack Vector:** Crafting user inputs or poisoned external documents that override system instructions, leak hidden prompts, or trick an AI agent into calling unauthorized tools.
- **Mandatory Defense:** Separate system instructions from untrusted user/RAG data using structured message roles, enforce least-privilege read/scoped permissions on AI tools, and validate all model outputs with strict schemas before executing actions.

### 6. Admin at Signup (Mass Assignment / Privilege Escalation)
- **Attack Vector:** Adding extra JSON fields like `"role": "admin"` or `"isAdmin": true` to the signup or profile-update request payload.
- **Mandatory Defense:** Explicitly destructure and allowlist accepted fields (`email`, `password`, `name`) on the server before database insertion, and assign default user roles strictly on the backend.

### 7. Editing the Price (Client-Side Price Tampering)
- **Attack Vector:** Intercepting the checkout request and modifying `price`, `total`, or `discount` fields sent from the browser cart.
- **Mandatory Defense:** Accept only product IDs and validated quantities from the client, then fetch authoritative unit prices, taxes, and active discounts directly from the server database when creating the payment session.

### 8. Faking a Payment (Unverified Checkout State)
- **Attack Vector:** Navigating directly to `/checkout/success?paid=true` or spoofing a frontend payment confirmation call to unlock paid features without paying.
- **Mandatory Defense:** Fulfill orders and grant entitlements exclusively inside a server-side webhook endpoint after verifying the payment provider's cryptographic HMAC signature, matching the paid amount/currency, and recording processed event IDs for idempotency.

### 9. Redeeming 100 Times (TOCTOU Race Conditions)
- **Attack Vector:** Sending dozens of parallel requests within milliseconds to redeem a single-use coupon, gift card, or wallet balance before the database marks it used.
- **Mandatory Defense:** Execute redemption checks and balance deductions inside an atomic database transaction using row-level locking (`SELECT ... FOR UPDATE`) or conditional atomic updates (`WHERE uses_remaining > 0`), backed by unique database constraints.

### 10. Ordering -1 Items (Negative Quantity & Boundary Abuse)
- **Attack Vector:** Submitting negative quantities (`-1`), zero, floats, or `NaN` in cart or transfer payloads to generate negative totals or credit user balances.
- **Mandatory Defense:** Validate all numeric inputs at the API boundary with strict integer bounds (`min(1)`, `max(100)`) and reject non-finite or out-of-range values before running calculations.

### 11. Guessing the Login Code (OTP & Auth Brute Force)
- **Attack Vector:** Automated scripts guessing 4-to-6-digit OTPs, magic links, or password reset codes when unlimited attempts are permitted.
- **Mandatory Defense:** Generate CSPRNG codes (minimum 6–8 digits) expiring within `5–10 minutes`, enforce sliding-window rate limits per IP and account, invalidate the code after `3–5` failed attempts, and use constant-time comparison.

### 12. Querying the Database (SQL/NoSQL Injection & Missing RLS)
- **Attack Vector:** Injecting raw SQL fragments or NoSQL operator objects (`$ne`, `$gt`) into search/login inputs, or querying exposed Supabase/Firebase tables lacking access policies.
- **Mandatory Defense:** Use parameterized queries exclusively, validate input types to block object injection, enable Row-Level Security (RLS) on every BaaS table by default, and keep service-role keys strictly on the server.

### 13. `.env` in Git (Repository Secret Leakage)
- **Attack Vector:** Committing `.env`, API credentials, or private keys to public or shared Git repositories where automated scrapers harvest them within seconds.
- **Mandatory Defense:** Add `.env*`, keypairs, and credential files to `.gitignore` before initial commit, commit only placeholder `.env.example` templates, enable pre-commit secret scanning (`gitleaks`), and rotate any committed secret immediately.

### 14. Uploading a Non-Photo (Unrestricted File Upload)
- **Attack Vector:** Renaming a malicious HTML, SVG, or executable script to `.jpg` or spoofing the `Content-Type` header to execute stored XSS or server exploits.
- **Mandatory Defense:** Verify binary file signatures (magic bytes) on the server, restrict uploads to safe raster formats (`JPEG`, `PNG`, `WebP`), block or sanitize active SVGs, re-encode images to strip embedded payloads, and serve files from isolated object storage with randomized names.

## Security Controls Matrix

| # | Loophole / Attack | Vulnerability Class | Mandatory Server-Side Control |
| :--- | :--- | :--- | :--- |
| **1** | Script in username | Stored/Reflected XSS | Input allowlist + output encoding + strict CSP + `HttpOnly` cookies |
| **2** | Changing ID in URL | IDOR / BOLA | Session-scoped queries (`WHERE id = ? AND user_id = ?`) + UUIDs |
| **3** | Type `/admin` | Missing Function AuthZ | Server middleware & API RBAC verification (`403` fail-closed) |
| **4** | API key in browser | Secret Exposure | Server-only env vars + backend proxy routes + domain restrictions |
| **5** | Prompt injecting AI | Prompt Injection | Role separation + least-privilege tool scopes + output schema check |
| **6** | Admin at signup | Mass Assignment | Server-side field allowlisting; ignore client `role`/`isAdmin` fields |
| **7** | Edit the price | Price Tampering | Server database lookup for all prices, taxes, and discounts |
| **8** | Fake a payment | Unverified Fulfillment | Signed payment provider webhooks + amount check + idempotency |
| **9** | Redeem 100 times | TOCTOU Race Condition | Atomic DB transactions (`FOR UPDATE`) + unique DB constraints |
| **10** | Order -1 items | Improper Input Bounds | Strict server schema validation (`int().min(1).max(100)`) |
| **11** | Guess login code | Auth Brute Force | CSPRNG OTP + `5–10m` TTL + rate limiting + `3–5` attempt lockout |
| **12** | Query the database | SQLi / NoSQLi / RLS | Parameterized queries + primitive type validation + mandatory RLS |
| **13** | `.env` in git | Credential Leak | `.gitignore` rules + `.env.example` + pre-commit secret scanning |
| **14** | Upload a non-photo | Malicious File Upload | Server magic-byte check + image re-encoding + isolated storage |

## Checklist (run before reporting)

- [ ] Every protected route, server action, and API endpoint enforces server-side authentication and RBAC authorization
- [ ] All database queries filter by the authenticated session's `userId` or tenant ID, and RLS is enabled on all BaaS tables
- [ ] Zero private API keys, webhook secrets, or service-role tokens exist in client bundles or Git history
- [ ] All prices, quantities (`>= 1`), and promo redemptions are validated and executed atomically on the server
- [ ] Order fulfillment occurs exclusively inside cryptographically verified payment webhooks
- [ ] OTP/verification flows enforce expiration, rate limiting, and attempt lockouts
- [ ] File uploads verify binary magic bytes, enforce size limits, strip metadata, and block unverified SVG/script execution