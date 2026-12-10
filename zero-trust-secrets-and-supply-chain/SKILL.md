---
name: privacy-by-design
description: "Data privacy, PII vault isolation, cryptographic erasure, and log/AI-pipeline redaction engineering system for full-stack web apps, databases, analytics pipelines, and LLM integrations under GDPR, India DPDP Act, CCPA, and HIPAA standards. Eliminates scattered raw PII across application tables, leaked emails/tokens/government IDs in structured logs and crash reporters, broken Right-to-Erasure workflows across immutable backups, unconsented telemetry collection, and unintended PII ingestion into third-party LLM APIs. Use whenever designing database schemas storing user data, building onboarding/consent flows, implementing user deletion/export endpoints, configuring logging/observability, or piping user records into analytics or AI models—even if the user does not name the skill."
---

# Privacy by Design (PII Vault, Redaction & Cryptographic Erasure System)

This skill embeds privacy directly into data models, application boundaries, and observability pipelines by enforcing **data minimization at collection**, **isolated PII vaulting with per-subject encryption keys**, **automated log/LLM scrubbing**, and **verifiable cryptographic erasure**.

- **Zero enterprise bloat:** Implement patterns directly using the project's native database (`PostgreSQL`, `MySQL`, `Neon`), envelope encryption (`Web Crypto`, Node `crypto`, Python `cryptography`, AWS KMS / Vault), and logging middleware without requiring heavy third-party SaaS platforms.
- **Complete privacy engineering spec:** Exact PII vault isolation rules, cryptographic erasure mechanics, redaction filters, and consent/retention controls live in [Operations Reference](#operations-reference) and [Privacy by Design Controls Matrix](#privacy-by-design-controls-matrix).

## Workflow

1. **Classify data fields and enforce collection minimization first.**
   - Audit every form, API payload, and database table before writing schemas; classify fields into **Direct Identifiers** (name, email, phone, government ID, exact address), **Indirect / Behavioral Identifiers** (IP address, device fingerprint, precise GPS, session ID), and **Non-PII Domain Data** (orders, metrics, timestamps, pseudonymous `subject_id`).
   - Drop any field that lacks an explicit, documented operational purpose—never collect birthdates, phone numbers, or addresses "just in case."
2. **Isolate Direct PII into a vaulted schema with per-subject keys.**
   - Store core business, financial, and analytics records keyed exclusively by an opaque `subject_id` (UUIDv4/ULID) with zero raw PII columns in domain tables.
   - Store encrypted PII attributes inside a dedicated `pii_vault` table (or separate database) encrypted with a per-user **Data Encryption Key (`DEK`)**, wrapped by a master **Key Encryption Key (`KEK`)**.
3. **Scrub PII at log, telemetry, analytics, and LLM boundaries.**
   - Install deterministic redaction middleware on all structured loggers, error trackers (`Sentry`), analytics events, and outbound LLM prompts so raw emails, phone numbers, tokens, and IDs never leave the trusted boundary.
4. **Automate TTL retention, DSAR export, and cryptographic erasure.**
   - Enforce automated TTL purges on temporary data, provide structured JSON/CSV data portability exports, and execute Right-to-Erasure requests by destroying the user's `DEK` plus purging active vault rows—verifying every item in [Delivery Gate Checklist](#delivery-gate-checklist-run-before-reporting) before reporting.

## Mandatory Guardrails

- **Never scatter raw PII across domain, event, or analytics tables:** Emails, names, phone numbers, and government IDs belong exclusively in the isolated `pii_vault` linked by a pseudonymous `subject_id` so analytical queries and backups stay clean.
- **Never log raw request bodies, auth headers, or unredacted user objects:** Always pass logs and crash payloads through an allowlist serializer or redaction filter before writing to stdout or external APM sinks.
- **Never rely on soft-delete (`deleted_at`) alone for Right-to-Erasure requests:** Marking a row `deleted_at = NOW()` leaves raw PII readable in database replicas, cold backups, and data lake snapshots; destroy the subject's `DEK` (crypto-shredding) and purge active PII rows.
- **Never send raw PII to external LLM APIs or third-party analytics by default:** Pseudonymize or redact direct identifiers (`[USER_1]`, `[EMAIL_REDACTED]`) before transmitting prompts or clickstream events outside your boundary.

---

## Operations Reference

### A. Data Minimization & Privacy-by-Default Settings

1. **Purpose-Bound Schema Discipline:**
   - Require every column containing personal data to map to an active product feature and an explicit retention TTL (`retention_days`).
   - Truncate or hash noisy network metadata at ingestion: store `/24` IPv4 prefixes (or daily-salted HMAC hashes for rate-limiting/abuse detection) instead of raw client IP addresses, and round timestamps/coordinates to the coarsest precision required by the feature.
2. **Granular, Non-Coercive Consent & Defaults:**
   - Default all optional data sharing, marketing communications, behavioral tracking, and AI-training opt-ins to `false` (off by default—never pre-ticked boxes or bundled dark patterns).
   - Record immutable consent receipts in a `consent_ledger` table storing `(subject_id, purpose_code, granted, policy_version, recorded_at)` so users can inspect and revoke individual purposes with a single click.

### B. Tokenized PII Vault & Cryptographic Erasure

3. **Two-Tier Envelope Encryption (`KEK` + Per-Subject `DEK`):**
   - Generate a unique `256-bit` AES-GCM **Data Encryption Key (`DEK`)** for each user upon registration.
   - Encrypt the user's PII fields (`full_name`, `email`, `phone`, `address`) using their `DEK` with fresh `96-bit` random nonces (`IV`), and store the wrapped `DEK` (encrypted by an external KMS or environment master `KEK`) in `subject_keys`.
   - Maintain a deterministic blind index (`HMAC-SHA256(pepper, normalized_email)`) in a separate lookup column when exact-match login or deduplication is required without decrypting the vault.
4. **Instant Cryptographic Erasure (Crypto-Shredding):**
   - When a user triggers account deletion / Right-to-Erasure (GDPR Art. 17 / India DPDP Sec. 12):
     1. Atomically delete the user's `DEK` row from `subject_keys` and overwrite/delete their `pii_vault` record.
     2. Revoke all active sessions, OAuth grants, and API keys (`revoke_all_sessions`).
     3. Emit an asynchronous `subject.erased` event to purge downstream caches, search indexes, and third-party processors within statutory SLAs, recording a tamper-evident deletion receipt (`erasure_audit_log` storing only `subject_id`, `requested_at`, `completed_at`, and `stores_purged`—zero PII).
   - Because the `DEK` is permanently destroyed, any ciphertext remaining in immutable WAL archives, snapshots, or cold backups becomes mathematically unrecoverable while aggregate revenue and cohort counts keyed by `subject_id` remain intact.

### C. Observability, Analytics & AI Pipeline Redaction

5. **Allowlist Logging & Redaction Middleware:**
   - Configure structured loggers (`pino`, `winston`, `structlog`) with explicit `redact` paths (`password`, `token`, `authorization`, `cookie`, `email`, `phone`, `ssn`, `aadhaar`, `pan`, `credit_card`, `ip`) plus a regex fallback scanner that replaces accidental PII patterns with `[REDACTED_<TYPE>]`.
   - Strip query parameters containing tokens or emails (`?email=...`, `?token=...`) before writing HTTP access logs or browser URL history.
6. **LLM & Third-Party Boundary Scrubbing:**
   - Before sending user-generated text or support tickets to external LLM providers or analytics tools, run a deterministic placeholder substitution pass (`user@domain.com` -> `{{EMAIL_1}}`, `+91-98...` -> `{{PHONE_1}}`), re-hydrating placeholders locally in memory only if required for the final user-facing response.
   - Disable provider prompt/completion data retention via explicit API headers/flags (`zero_data_retention` / opt-out) on all third-party AI integrations.

### D. Retention Lifecycles, DSAR Portability & Non-Prod Hygiene

7. **Automated TTL Purges & Data Portability:**
   - Run scheduled retention sweeps (`DELETE FROM ... WHERE expires_at < NOW()`) for expired OTPs, unverified signups (`> 7 days`), raw webhook payloads (`> 30 days`), and old audit logs.
   - Expose a self-service DSAR export endpoint (`GET /v1/me/export`) that decrypts the user's active `pii_vault` record and bundles their domain activity into a clean, machine-readable `JSON` or `CSV` archive.
8. **Zero Production PII in Dev/Staging Environments:**
   - Never restore raw production database dumps into local developer machines or staging clusters; generate deterministic synthetic fixtures (`Faker` seeded by `subject_id`) or run an automated anonymization pipeline before non-prod seeding.

---

## Privacy by Design Controls Matrix

| # | Privacy Risk / Failure Mode | Root Cause | Mandatory Engineering Control |
| :--- | :--- | :--- | :--- |
| **1** | Scattered PII Across 20+ Tables | Storing `email`/`name` in orders, logs, and analytics | Isolate PII in `pii_vault` keyed by pseudonymous `subject_id` |
| **2** | Deleted User Data Persists in Backups | Soft-delete flags (`is_deleted = true`) on plaintext rows | Per-subject `DEK` envelope encryption + `DEK` destruction (crypto-shredding) |
| **3** | PII Leaked in Logs & Crash Reports | Logging `req.body`, full user objects, or query strings | Allowlist structured logging + regex/field redaction middleware |
| **4** | Unintended PII Sent to External LLMs | Passing raw user records/tickets into AI prompts | Local placeholder tokenization (`{{EMAIL_1}}`) + zero-retention API flags |
| **5** | Over-Collection & Infinite Retention | Collecting unused fields with no deletion schedule | Purpose-bound schema review + automated TTL purge jobs |
| **6** | Dark-Pattern or Unaudited Consent | Pre-checked opt-ins and missing consent history | Default-off granular toggles + append-only `consent_ledger` |
| **7** | Exact-Match Lookup Without Plaintext | Indexing plaintext emails across multiple tables | `HMAC-SHA256(pepper, normalized_email)` blind index in vault |
| **8** | Prod PII Leaked via Staging / Local DB | Copying raw production SQL dumps to dev laptops | Synthetic seeded fixtures or automated PII-stripped staging snapshots |
| **9** | Inability to Fulfill Data Export DSAR | Fragmented user records without unified subject key | Self-service `GET /v1/me/export` assembling vault + `subject_id` records |
| **10** | High-Precision IP / Location Tracking | Storing raw IPs and exact GPS coordinates indefinitely | Truncate IPv4 `/24` (or daily-salted HMAC) and coarsen precision |

---

## Delivery Gate Checklist (run before reporting)

- [ ] **Minimization & Consent Defaults:** Every personal data field maps to an active feature and retention TTL, optional tracking/AI/marketing toggles default to `false`, and consent changes write immutable receipts to `consent_ledger`
- [ ] **PII Vault & Blind Index Isolation:** Domain, order, and analytics tables reference users exclusively via pseudonymous `subject_id`, while direct identifiers live encrypted in `pii_vault` with per-subject `DEK`s and salted HMAC blind indexes for lookups
- [ ] **Cryptographic Erasure & DSAR Export:** Account deletion destroys the user's `DEK`, purges active vault rows, revokes active sessions, propagates downstream erasure events, and records a PII-free audit receipt; users can export their data in `JSON`/`CSV`
- [ ] **Log, Telemetry & LLM Scrubbing:** Structured loggers, crash reporters, HTTP access logs, and outbound LLM prompts strip or tokenize direct identifiers and credentials before leaving the trusted boundary
- [ ] **Retention & Non-Prod Hygiene:** Automated TTL jobs purge expired transient data, and staging/local environments use synthetic or anonymized datasets with zero raw production PII