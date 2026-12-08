---
name: oauth-passkeys-and-session
description: "Modern authentication, OAuth 2.1/OIDC, WebAuthn/Passkeys, and session lifecycle engineering system across Next.js, Node/Express, FastAPI, Django, and Spring Boot applications. Eliminates OAuth CSRF and open-redirect hijacking, unverified-email account takeover, JWT algorithm confusion and localStorage XSS theft, refresh-token replay without family revocation, WebAuthn challenge replay and sign-count cloning, session fixation, and missing step-up re-authentication. Use whenever designing, implementing, auditing, or refactoring login flows, social OAuth/OIDC integrations, passkeys/MFA, JWT/cookie sessions, or account recovery—even if the user does not name the skill."
---

# OAuth, Passkeys & Session Craft (Foolproof Identity System)

This skill eliminates authentication bypasses, token replay, and account-takeover vulnerabilities by enforcing **OAuth 2.1 + PKCE**, **origin-bound WebAuthn passkeys**, **server-revocable sessions with refresh-token family rotation**, and **step-up re-authentication**.

- **Zero wrapper bloat:** Implement patterns directly using the project's native web framework, standard cryptographic primitives (`Web Crypto`, Node `crypto`, Python `secrets`/`hmac`), and proven protocol libraries (`arctic`, `oslo`, `@simplewebauthn/server`, `authlib`, `py_webauthn`) without opaque black-box magic.
- **Complete identity spec:** Exact OAuth/OIDC verification steps, WebAuthn ceremony rules, cookie/JWT token lifecycles, and failure-mode controls live in [Operations Reference](#operations-reference) and [Identity & Session Security Matrix](#identity--session-security-matrix).

## Workflow

1. **Select the session architecture matching the client boundary first.**
   - Default to **server-backed opaque session IDs** delivered via `__Host-` prefixed `HttpOnly`, `Secure`, `SameSite=Lax` cookies for browser web applications so logout, password changes, and compromise containment take effect immediately.
   - Use **short-lived access tokens (`5–15 min`) + rotating refresh tokens** only when cross-domain APIs, native mobile apps, or third-party clients require bearer tokens.
2. **Harden OAuth 2.1 / OIDC and account-linking boundaries.**
   - Enforce `PKCE` (`S256`), cryptographic `state` and `nonce` bound to short-lived `HttpOnly` cookies, exact `redirect_uri` allowlisting, and `email_verified === true` checks before linking third-party identities to existing accounts.
3. **Implement origin-bound WebAuthn / Passkeys and MFA recovery.**
   - Generate single-use CSPRNG challenges (`>= 32 bytes`, `60–120s` TTL), verify `rpID`, `origin`, `userVerification`, and `signCount` monotonic progression, and provision single-use hashed backup recovery codes.
4. **Enforce session rotation, refresh-family revocation, and step-up checks.**
   - Rotate session identifiers immediately upon privilege elevation or login, revoke entire refresh-token families on reuse detection, require fresh authentication (`< 5 min`) for sensitive account mutations, and verify every item in [Delivery Gate Checklist](#delivery-gate-checklist-run-before-reporting) before reporting.

## Mandatory Guardrails

- **Never store session tokens or refresh tokens in `localStorage` or `sessionStorage`:** Any XSS payload or compromised third-party script can exfiltrate Web Storage; keep browser credentials exclusively in `HttpOnly`, `Secure`, `SameSite=Lax` cookies.
- **Never auto-link OAuth accounts on unverified email addresses:** If an OAuth/OIDC provider does not explicitly assert `email_verified: true`, linking by email allows an attacker to pre-register or claim a victim's email at a lax provider and take over their account.
- **Never accept unpinned JWT `alg` headers or symmetric/asymmetric key confusion:** Explicitly restrict allowed signing algorithms (`EdDSA` or `ES256` / `RS256`) at the verifier and reject `alg: "none"` or unexpected key types.
- **Never allow reused WebAuthn challenges or unrotated post-login session IDs:** Delete WebAuthn challenges atomically upon first verification (`GETDEL`), and regenerate the session ID after every authentication or privilege change to prevent session fixation.

---

## Operations Reference

### A. OAuth 2.1 & OpenID Connect (OIDC) Hardening

1. **Mandatory PKCE, `state`, and `nonce` Binding:**
   - Generate a high-entropy `code_verifier` (`43–128` URL-safe characters) and send `code_challenge = BASE64URL(SHA256(code_verifier))` with `code_challenge_method=S256` on every authorization request—even for confidential server-side clients.
   - Generate separate `256-bit` CSPRNG `state` (CSRF protection) and `nonce` (ID token replay protection) values, store them in a short-lived (`10 min`) `HttpOnly`, `Secure`, `SameSite=Lax` cookie, and verify exact constant-time equality in the callback before exchanging the authorization code.
2. **Exact Redirect URI & Post-Login Redirect Validation:**
   - Register exact, static callback URLs (`https://app.example.com/auth/callback/google`) with the identity provider—never wildcard domains or query-parameterized redirect URIs.
   - Validate any post-login `returnTo` / `next` parameter against a strict relative-path allowlist (`startsWith('/') && !startsWith('//') && !startsWith('/\\')`) to eliminate open-redirect phishing.
3. **ID Token Validation & Safe Identity Linking:**
   - Verify OIDC `id_token` cryptographic signatures against the provider's cached JWKS endpoint, asserting exact `iss` (issuer), `aud` (your `client_id`), `exp` (not expired), and `nonce` match.
   - Store identities keyed by immutable `(provider, provider_subject_id)` (`sub` claim)—never by mutable email address. Require explicit step-up verification or `email_verified === true` before linking a new OAuth provider to an existing local account.

### B. WebAuthn / Passkeys & Multi-Factor Authentication

4. **Registration & Authentication Ceremony Rules:**
   - **Challenge Hygiene:** Generate a `>= 32-byte` CSPRNG challenge, bind it to the active user/ceremony ID with a `90-second` TTL, and atomically consume/delete it (`GETDEL`) upon first verification attempt so challenges cannot be replayed.
   - **Relying Party & Origin Lock:** Verify that `rpIdHash` matches `SHA256(expected_rp_id)` and `clientDataJSON.origin` matches the exact HTTPS origin (`https://app.example.com`) with `clientDataJSON.type` equal to `webauthn.create` or `webauthn.get`.
   - **User Verification & Credential Storage:** Require `userVerification: "required"` for passwordless passkey login and step-up flows; persist `credential_id`, `public_key` (COSE format), `sign_count`, `transports`, and `backed_up` flags.
5. **Cloned Authenticator (`signCount`) Detection:**
   - On every assertion where either stored `sign_count > 0` or authenticator `sign_count > 0`, verify `new_sign_count > stored_sign_count`. If `new_sign_count <= stored_sign_count`, flag potential authenticator cloning, block login, and alert the user.
6. **MFA Recovery Codes:**
   - Generate `8–10` single-use high-entropy recovery codes upon MFA/passkey enrollment, store only their cryptographic hashes (`Argon2id` or `HMAC-SHA256`), and mark each code consumed atomically on use.

### C. Session & Token Lifecycle Architecture

7. **Browser Cookie Session Discipline:**
   - Name session cookies with the `__Host-` prefix (`__Host-session`) paired with `HttpOnly; Secure; SameSite=Lax; Path=/` (and no `Domain` attribute) to lock the cookie to the exact HTTPS host and prevent subdomain cookie injection.
   - Store only the `SHA-256` hash of the `>= 128-bit` CSPRNG session token in PostgreSQL/Redis so a read-only database dump cannot be used to hijack active sessions.
   - Enforce dual expiration windows: an **idle timeout** (e.g., `7 days` sliding) and a hard **absolute lifetime** (e.g., `30 days` max from creation).
8. **Refresh Token Rotation & Family Reuse Detection (API / Mobile Clients):**
   - Issue `5–15 minute` asymmetric JWT access tokens (`EdDSA` / `ES256`) containing minimal claims (`sub`, `sid`, `org_id`, `iat`, `exp`) alongside `256-bit` opaque refresh tokens grouped under a `family_id`.
   - Every `/auth/refresh` call atomically marks the presented refresh token as `used` and issues a successor in the same `family_id`. If an already-used refresh token is presented again, immediately revoke the entire `family_id` and terminate the associated session.
9. **Session Fixation & Global Revocation:**
   - Always generate a brand-new session ID and destroy the pre-login anonymous session immediately after successful authentication or role change.
   - Revoke all active sessions and refresh-token families (optionally preserving the current initiating session) upon password reset, passkey removal, or account compromise.

### D. Password Hygiene, Account Recovery & Step-Up Auth

10. **Credential Storage & Constant-Time Verification:**
    - Hash passwords exclusively with `Argon2id` (minimum `19 MiB` memory, `2` iterations, `1` parallelism) or `bcrypt` (`cost >= 12`), normalizing Unicode (`NFKC`) and enforcing minimum `10–12` character length without arbitrary maximum truncation bugs.
    - Return uniform, non-enumerating responses (`"If an account exists, a reset link has been sent"`) on signup, login, and password-reset endpoints with matched response timing.
11. **Step-Up Re-Authentication Gate:**
    - Record `last_authenticated_at` (`auth_time`) on the server session and require fresh credential/passkey verification (`age <= 5 minutes`) before permitting email changes, password updates, MFA/passkey enrollment or deletion, API key creation, or payout/billing changes.

---

## Identity & Session Security Matrix

| # | Auth / Session Vulnerability | Root Cause | Mandatory Engineering Control |
| :--- | :--- | :--- | :--- |
| **1** | OAuth Login CSRF / Code Injection | Missing or unverified `state` / `PKCE` | `S256` PKCE + `256-bit` CSPRNG `state` & `nonce` in `HttpOnly` cookie |
| **2** | OAuth Account Takeover via Email | Auto-linking unverified OAuth `email` claim | Key by `(provider, sub)` + require `email_verified === true` before linking |
| **3** | Open Redirect Token/Phishing Leak | Unvalidated `returnTo` query parameter | Strict relative-path allowlist (`startsWith('/') && !startsWith('//')`) |
| **4** | XSS Token Theft | Storing JWTs/refresh tokens in `localStorage` | Store opaque session tokens in `__Host-` `HttpOnly; Secure; SameSite=Lax` cookies |
| **5** | Refresh Token Replay / Theft | Long-lived non-rotating refresh tokens | Single-use refresh rotation + `family_id` full revocation on reuse |
| **6** | WebAuthn Replay or Cloned Key | Reused challenges or ignored `signCount` | Atomic `GETDEL` challenge (`90s` TTL) + `rpID`/`origin` + `signCount` check |
| **7** | Session Fixation | Reusing pre-login session ID after auth | Regenerate new CSPRNG session ID and invalidate old ID upon login |
| **8** | DB Breach Session Hijacking | Storing plaintext session/reset tokens in DB | Store `SHA-256` hashes of session, refresh, reset, and recovery tokens |
| **9** | Stolen Cookie Account Takeover | Allowing password/MFA edits on stale session | Step-up re-authentication (`last_authenticated_at <= 5 min`) on sensitive actions |
| **10** | Subdomain Cookie Injection | Setting `Domain=.example.com` on auth cookies | Omit `Domain` attribute and enforce `__Host-` cookie prefix |

---

## Delivery Gate Checklist (run before reporting)

- [ ] **OAuth 2.1 & OIDC Safety:** All OAuth flows enforce `S256` PKCE, `HttpOnly`-bound `state` and `nonce`, exact static `redirect_uri`s, safe relative `returnTo` validation, JWKS `id_token` verification, and `email_verified === true` checks before account linking
- [ ] **WebAuthn / Passkeys & MFA:** Challenges use `>= 32-byte` CSPRNG with `<= 120s` TTL and atomic single-use consumption (`GETDEL`), verify exact `rpID` and `origin`, enforce `userVerification`, check `signCount` progression, and hash recovery codes
- [ ] **Cookie & Token Lifecycle:** Browser sessions use `__Host-` `HttpOnly; Secure; SameSite=Lax` cookies storing only hashed `>= 128-bit` IDs with idle + absolute expirations; bearer flows use `<= 15m` pinned-algorithm JWTs with rotating refresh-token families
- [ ] **Session Fixation & Revocation:** Session IDs rotate on every login or privilege change, and password resets or MFA removals immediately invalidate all other active sessions and refresh families
- [ ] **Password & Step-Up Hygiene:** Passwords hash with `Argon2id`, login/reset endpoints prevent user enumeration, and high-risk account mutations enforce step-up re-authentication (`<= 5 min`)