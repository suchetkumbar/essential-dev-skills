---
name: legacy-codebase-archaeologist
description: "Codebase forensics, behavior-preserving refactoring, and incremental modernization system for legacy, undocumented, or tightly coupled repositories across TypeScript/JavaScript, Python, Java, Go, Rust, and C++ systems. Prevents big-bang rewrite regressions, broken undocumented edge cases, premature deletion of dynamically invoked code, entangled structural/behavioral diffs, and circular dependency deadlocks. Use whenever auditing unfamiliar codebases, refactoring god modules, extracting services, upgrading frameworks, pruning dead code, or modernizing legacy logic—even if the user does not name the skill."
---

# Legacy Codebase Archaeologist (Behavior-Preserving Modernization System)

This skill eliminates silent regressions when modifying unfamiliar, undocumented, or tightly coupled codebases by enforcing **blast-radius forensics**, **characterization test pinning**, **Strangler Fig incremental cutovers**, and **strict separation of structural vs. behavioral diffs**.

- **Zero rewrite recklessness:** Modernize legacy modules in place using existing language primitives, dependency injection seams, and lightweight feature flags without introducing speculative frameworks or big-bang rewrites.
- **Complete modernization spec:** Exact forensics protocols, characterization testing rules, Strangler Fig cutover steps, and dead-code safety checks live in [Operations Reference](#operations-reference) and [Legacy Archaeology & Refactoring Matrix](#legacy-archaeology--refactoring-matrix).

## Workflow

1. **Map blast radius, hidden entrypoints, and implicit contracts first.**
   - Trace all inbound callers, dynamic imports, reflection/decorator registrations, CLI flags, cron triggers, webhook handlers, and shared database/file mutations before editing a single line of code.
   - Document implicit invariants (null coercions, side-effect ordering, timezone assumptions, floating-point rounding, error swallow behavior) that downstream callers secretly depend on.
2. **Pin existing behavior with characterization tests before refactoring.**
   - Write characterization tests that record what the legacy code *actually outputs and mutates today* across normal inputs, boundary values, and weird edge cases—treating current behavior as the specification until explicitly told to change it.
   - Introduce minimal dependency-breaking seams (interface extraction, parameter injection, clock/IO wrappers) so untestable god functions can run deterministically in isolation.
3. **Execute incremental Strangler Fig or Branch-by-Abstraction migrations.**
   - Never rip out and rewrite a production module in one pass. Route callers through a stable abstraction seam, run the new implementation in dark-launch shadow mode to log parity diffs against the legacy path, and shift traffic behind a reversible feature flag.
4. **Prune verified dead code and run the Delivery Gate Checklist.**
   - Separate pure structural refactors (renames, file moves, function extractions) from behavioral bug fixes into distinct commits, prune dead code only after multi-signal verification, and verify every item in [Delivery Gate Checklist](#delivery-gate-checklist-run-before-reporting) before reporting.

## Mandatory Guardrails

- **Never rewrite working legacy modules from scratch:** Big-bang rewrites discard years of undocumented edge-case fixes; refactor incrementally behind characterization tests and abstraction seams.
- **Never trust static symbol search alone:** Dynamic `require()`/`import()`, decorator routes, ORM hooks, string-based event emitters, reflection, and external cron/webhook callers will not appear in naive IDE reference lookups.
- **Never mix structural refactors with behavior changes:** Keep pure structural reorganizations (`0` behavior change) strictly separate from bug fixes or feature additions so regressions can be bisected immediately.
- **Never delete code based solely on zero static callers:** Verify git history, dynamic registries, runtime metrics/logs, and public package exports before removing seemingly unused files, columns, or endpoints.

---

## Operations Reference

### A. Codebase Forensics & Blast-Radius Mapping

1. **Full-Boundary Entrypoint Discovery:**
   - Before touching a module, inventory all four boundary surfaces:
     - **Inbound:** HTTP/gRPC routes, CLI subcommands, queue consumers, cron schedules, UI event handlers, and public library exports.
     - **Outbound:** Database writes, cache invalidations, file-system mutations, third-party HTTP calls, and emitted domain events.
     - **Dynamic Dispatch:** String-keyed handler maps (`handlers[event.type]`), decorator/annotation scans, dependency-injection containers, and `eval`/reflection lookups.
     - **Shared Mutable State:** Module-level singletons, global caches, environment variable mutations, and shared database tables written by multiple services.
2. **Implicit Contract & Chesterton's Fence Audit:**
   - Inspect `git log -S` / `git blame` on cryptic conditionals, magic constants, or defensive `try/catch` blocks before removing them—understand *why* the workaround was added (upstream API quirk, race condition, legacy client compatibility) before altering it.
   - Catalog subtle data quirks: empty-string vs. `null` vs. `undefined` handling, implicit type coercion, array sort stability, and swallowed exceptions returning fallback defaults.
3. **Seam Identification:**
   - Locate natural **Object**, **Link**, or **Preprocessing Seams** where external dependencies (system clock, database client, filesystem, HTTP fetchers, random generators) can be swapped during tests without changing core business logic.

### B. Characterization Testing & Golden-Master Pinning

4. **Characterization Tests (Pin Reality First):**
   - Write tests asserting the *actual current behavior* of the legacy unit (including quirks) rather than what the docs claim it *should* do.
   - Cover happy paths, null/empty inputs, extreme numbers, malformed payloads, and error-throwing paths until branch coverage on the target function exceeds `85%`.
5. **Golden-Master / Approval Testing for High-Complexity Functions:**
   - For sprawling legacy functions (`> 200` lines, deeply nested `if/else` trees, report generators, pricing engines), feed a deterministic matrix of `50–500` representative inputs through the untouched code, capture serialized outputs + side-effect call logs as a **Golden Master snapshot**, and assert `100%` byte-for-byte parity after every micro-refactor step.
6. **Minimal Dependency-Breaking Techniques:**
   - Apply safe, mechanical transformations to unlock testability without altering logic:
     - **Extract & Override Call:** Wrap direct static/global calls (`Date.now()`, `fs.readFileSync`, `db.query`) into a tiny overridable method or default parameter (`clock = Date.now`).
     - **Parameterize Constructor / Function:** Pass pre-fetched data structures into pure calculation helpers instead of querying the database inside loops.

### C. Incremental Migration & Strangler Fig Patterns

7. **Branch by Abstraction (In-Process Replacement):**
   - **Step 1:** Extract a clean interface/type contract representing the target capability.
   - **Step 2:** Wrap the legacy implementation behind that interface and migrate all callers to depend exclusively on the interface.
   - **Step 3:** Build the modernized implementation against the same interface and validate it with the existing characterization test suite.
   - **Step 4:** Switch the dependency binding behind a feature flag and delete the legacy adapter once stable.
8. **Strangler Fig & Dark-Launch Shadow Parity:**
   - When replacing high-risk services, SQL queries, or pricing/auth engines, intercept traffic at the routing seam and run the new implementation asynchronously (or read-only in parallel) alongside the legacy path.
   - Log structured parity diffs (`legacy_result` vs. `candidate_result` + latency delta) without affecting user responses; promote the new path to primary only after `0` unexpected diffs across representative traffic.
9. **Reversible Cutovers:**
   - Gate every legacy cutover behind a runtime config flag with an instant rollback switch—never make a schema drop or data format overwrite irreversible in the same release as the code cutover.

### D. Safe Dead-Code Surgery & Dependency Untangling

10. **Four-Signal Dead-Code Verification:**
    - Classify code as safe to delete only after confirming all four signals:
      1. Zero static imports/references across the workspace (`tsc`, `ruff`, `deadcode`, `cargo check`).
      2. Zero dynamic string/reflection/route/cron/CI script references (`rg` across config files, Dockerfiles, SQL migrations, and templates).
      3. Zero recent production execution telemetry (log events, route metrics, or database table reads over the past `30–90` days).
      4. Clean `git log` check confirming it is not an inactive seasonal/year-end job or disaster-recovery script.
11. **God-Module & Circular-Dependency Untangling:**
    - Break import cycles (`A -> B -> A`) by extracting shared domain types/constants into a leaf module (`types.ts` / `domain.py`) with zero internal dependencies, or inverting control via callbacks/events.
    - Decompose god files (`> 500` lines) strictly by **cohesive domain responsibility** (parsing, validation, domain rules, persistence) rather than arbitrary line-count slicing.

---

## Legacy Archaeology & Refactoring Matrix

| # | Legacy Refactoring Trap | Root Cause | Mandatory Engineering Control |
| :--- | :--- | :--- | :--- |
| **1** | Big-Bang Rewrite Regression | Rewriting complex module without capturing edge cases | Pin current behavior with characterization tests + Golden Master first |
| **2** | Breaking Hidden Dynamic Callers | Deleting/renaming handler invoked via string map or reflection | Audit dynamic registries, routes, crons, and configs before mutation |
| **3** | Removing Load-Bearing "Weird" Code | Deleting cryptic `if` check without checking `git blame` history | Inspect `git log -S` ("Chesterton's Fence") to preserve upstream workarounds |
| **4** | Entangled Un-Bisectable Diffs | Mixing file moves/renames with logic changes in one commit | Strictly separate structural commits from behavioral commits |
| **5** | Untestable God Function | Hardcoded DB, clock, and HTTP calls inside business logic | Introduce minimal parameter/interface seams without changing logic |
| **6** | Irreversible Cutover Failure | Dropping old code/columns immediately upon deploying new path | Use Strangler Fig + shadow parity logging + reversible feature flag |
| **7** | Premature Dead-Code Deletion | Relying solely on IDE unused-symbol warnings | Verify static refs, dynamic configs, runtime logs, and seasonal jobs |
| **8** | Circular Import Runtime Crash | Extracting helpers back into files imported by parent module | Extract shared types/contracts into dependency-free leaf modules |
| **9** | Subtle Null / Coercion Drift | Modernizing loose JS/Python checks (`==` -> `===`) blindly | Assert `null`, `undefined`, `""`, and `0` edge cases in characterization tests |
| **10** | Shared Table / Singleton Side Effects | Refactoring module that mutates global state read elsewhere | Map all outbound writes and shared state mutations in blast-radius audit |

---

## Delivery Gate Checklist (run before reporting)

- [ ] **Blast-Radius & Forensics Audit:** Inbound callers, dynamic dispatch/reflection/cron entrypoints, outbound side effects, and `git blame` history on non-obvious conditionals were mapped before editing
- [ ] **Characterization & Golden-Master Coverage:** Existing behavior (including boundary and null/empty edge cases) is pinned by deterministic characterization tests or Golden-Master snapshots passing before and after refactoring
- [ ] **Incremental Seam & Cutover Safety:** Changes use minimal abstraction seams or Strangler Fig routing with a reversible flag/rollback path—zero unverified big-bang rewrites
- [ ] **Structural vs. Behavioral Separation:** Pure structural refactorings (moves, renames, extractions) are cleanly isolated from any intentional behavior or bug-fix changes
- [ ] **Dead-Code & Dependency Hygiene:** Any removed code passed four-signal verification (static, dynamic/config, runtime usage, seasonal git history) and introduced zero circular dependencies