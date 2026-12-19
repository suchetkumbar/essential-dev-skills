---
name: zero-eval-dsl-forge
description: "Safe domain-specific language (DSL), expression parser, and sandboxed rule-engine engineering system for TypeScript/JavaScript, Python, Go, Rust, and Java applications. Eliminates arbitrary code execution (eval / new Function / exec), catastrophic regex backtracking (ReDoS), infinite-loop DoS in user-authored formulas, floating-point precision surprises in pricing rules, and cryptic parser crashes. Use whenever building custom query/filter bars, dynamic pricing or discount formulas, feature-flag targeting rules, spreadsheet-like expressions, validation DSLs, or workflow condition evaluators—even if the user does not name the skill."
---

# Zero-Eval DSL Forge (Safe Parser & Sandboxed Rule Engine)

This skill replaces unsafe `eval()` hacks and fragile regex chains with **deterministic Pratt/recursive-descent parsers**, **typed immutable ASTs**, **fuel-bounded sandboxed evaluators**, and **source-mapped caret diagnostics**.

- **Zero dependency bloat:** Implement parsers and interpreters directly in the project's native language (~150–300 lines for most rule languages) without pulling in heavy compiler toolchains or exposing dynamic host runtimes.
- **Complete DSL & sandbox spec:** Exact lexing/parsing rules, fuel-bounded execution guarantees, static validation passes, and human-friendly error formatting live in [Operations Reference](#operations-reference) and [DSL & Sandbox Safety Matrix](#dsl--sandbox-safety-matrix).

## Workflow

1. **Define the minimal typed grammar and pure-function allowlist first.**
   - Enumerate the exact literals (`string`, `number`/`decimal`, `boolean`, `null`, `list`), operators (`+`, `-`, `*`, `/`, `==`, `!=`, `<`, `<=`, `>`, `>=`, `&&`, `||`, `!`, `in`, `contains`), and **allowlisted pure functions** (`min`, `max`, `round`, `lower`, `len`, `coalesce`) required by the feature.
   - Explicitly forbid host-object traversal, prototype access (`__proto__`, `constructor`, `prototype`), assignments, loops, and network/filesystem/clock side effects unless injected explicitly via read-only context.
2. **Build a zero-regex-backtracking lexer and Pratt parser.**
   - Tokenize source strings in a single linear `O(n)` pass tracking exact byte/character offsets, `line`, and `column` spans on every token.
   - Parse tokens into a discriminated-union AST using **Pratt parsing (top-down operator precedence)** so precedence, associativity, unary negation, and parentheses stay crystal clear and immune to left-recursion bugs.
3. **Run static type-checking and complexity checks before execution.**
   - Walk the AST once at **compile/save time** (before storing a rule in the database) to reject unknown field identifiers, invalid arity/types, excessive nesting depth (`<= 16`), oversized AST node counts (`<= 256`), and unsafe regex patterns.
4. **Execute inside a fuel-bounded, side-effect-free evaluator.**
   - Evaluate compiled ASTs against an immutable `Object.create(null)` / read-only dict context with a hard **instruction fuel counter** (`max_steps <= 1,000`), safe division/overflow guards, and clear caret-formatted error messages—verifying every item in [Delivery Gate Checklist](#delivery-gate-checklist-run-before-reporting) before reporting.

## Mandatory Guardrails

- **Never evaluate user or database strings with `eval()`, `new Function()`, `vm.runInNewContext()`, or Python `eval()`/`exec()`:** Even "sandboxed" JS `vm` modules and Python restricted globals are routinely bypassed to achieve full Remote Code Execution (`RCE`).
- **Never traverse host object prototypes or dynamic bracket paths blindly:** Always use own-property checks (`Object.hasOwn(obj, key)` / `dict.get(key)`) and explicitly block `__proto__`, `constructor`, `prototype`, and dunder (`__*__`) identifiers.
- **Never compile unbounded user regexes on backtracking engines:** If a DSL supports pattern matching, prefer literal `contains`/`startsWith`/`endsWith`, or route regexes strictly through linear-time NFA engines (`RE2`, Rust `regex`) with strict pattern-length caps (`<= 128` chars).
- **Never execute an AST without hard depth, node, and step limits:** A short nested expression can cause exponential CPU/memory blowup ("Billion Laughs" or deep recursion) unless bounded statically and at runtime.

---

## Operations Reference

### A. Linear Lexing & Pratt Parsing

1. **Single-Pass Lexer with Source Spans:**
   - Scan input characters with an index cursor emitting `{ kind, value, start, end, line, col }` tokens in `O(n)` time.
   - Enforce a hard maximum source length (`max_input_chars <= 4,096`) before lexing begins to prevent memory exhaustion.
   - Handle string escapes (`\"`, `\\`, `\n`) explicitly and fail fast on unterminated strings or unknown characters with exact span coordinates.
2. **Pratt (Precedence-Climbing) Parser:**
   - Define an explicit binding-power table (lowest to highest):
     - `10`: Logical OR (`||`, `or`)
     - `20`: Logical AND (`&&`, `and`)
     - `30`: Equality (`==`, `!=`)
     - `40`: Comparison / Membership (`<`, `<=`, `>`, `>=`, `in`, `contains`)
     - `50`: Additive (`+`, `-`)
     - `60`: Multiplicative (`*`, `/`, `%`)
     - `70`: Unary (`!`, `-`)
     - `80`: Field Access / Function Call (`.`, `()`)
   - Increment and check `depth` on every recursive call (`max_depth = 16`) so deeply nested `((((...))))` payloads return a clean syntax error instead of a `RangeError: Maximum call stack size exceeded`.

### B. Compile-Time Static Verification

3. **Schema-Aware Field & Type Validation:**
   - Validate every field reference (`order.total_cents`, `user.tier`) against an explicit schema manifest passed at rule-save time, rejecting typos and disallowed internal fields immediately before the rule enters production.
   - Verify function names and exact argument counts/types (`min(a, b)` requires comparable numeric arguments; `contains(haystack, needle)` requires strings or lists).
4. **AST Size & Determinism Checks:**
   - Reject ASTs exceeding `max_nodes = 256` or containing non-deterministic operations.
   - Compile validated ASTs once and cache them in memory (keyed by rule version/hash) so high-throughput requests skip lexing and parsing overhead completely.

### C. Fuel-Bounded Sandboxed Evaluation

5. **Execution Fuel & Resource Limits:**
   - Decrement a per-evaluation `fuel` integer (default `1,000`) on every AST node visit, list membership scan, and function call; abort immediately with a deterministic `EXECUTION_BUDGET_EXCEEDED` error when `fuel <= 0`.
   - Cap output string/list sizes (e.g., string concatenation `<= 4,096` chars) so chained `a + a + a...` expressions cannot trigger exponential memory spikes.
6. **Exact Arithmetic & Null/Division Safety:**
   - Never silently produce `NaN` or `Infinity` inside pricing, scoring, or billing rules: check `denominator === 0` before division/modulo and return a structured `DIVISION_BY_ZERO` error (or explicit rule-defined fallback).
   - For monetary/currency DSLs, operate exclusively on integer minor units (cents/paise) or fixed-precision decimal objects—never raw IEEE-754 floats.
7. **Strict Context Isolation:**
   - Materialize rule evaluation contexts as flat or frozen own-property maps (`Object.freeze` / read-only mappings).
   - Disallow dynamic property lookup using untrusted runtime strings unless gated by `Object.hasOwn(ctx, key)` and a blocklist excluding `__proto__`, `prototype`, `constructor`, and `__class__`.

### D. Human-Friendly Diagnostics & Safe Migrations

8. **Caret-Pointer Error Messages:**
   - Every lexer, parser, type-check, and runtime error must carry `{ code, message, line, col, start, end }` and render a clean source snippet pointing directly to the offending token:
     ```text
     SyntaxError (UNEXPECTED_TOKEN): Expected ')' to close function call at line 1, col 24
       order.total > min(100, discount
                              ^
     ```
9. **Grammar Versioning & Golden Corpus Tests:**
   - Store a `dsl_version` column alongside every persisted rule expression in the database.
   - Maintain a deterministic test corpus covering operator precedence (`1 + 2 * 3 == 7`), short-circuiting (`false && (1 / 0 == 1)`), prototype-escape attempts, stack-overflow nesting, and division-by-zero cases.

---

## DSL & Sandbox Safety Matrix

| # | Threat / Failure Mode | Root Cause | Mandatory Engineering Control |
| :--- | :--- | :--- | :--- |
| **1** | Remote Code Execution (`RCE`) | Using `eval()`, `new Function()`, or `vm` on user rules | Dedicated Pratt parser + pure AST tree-walk evaluator |
| **2** | Prototype Pollution / Sandbox Escape | Accessing `user.__proto__.constructor` or dunders | `Object.hasOwn()` check + explicit prototype/dunder blocklist |
| **3** | Stack Overflow via Deep Nesting | Unbounded recursive descent on `((((...))))` | Hard `max_depth = 16` + `max_nodes = 256` during parse |
| **4** | Exponential CPU / Memory DoS | Chained string doubling or huge list scans | Per-eval `fuel <= 1,000` counter + max output string/list cap |
| **5** | Catastrophic Regex Backtracking | User-supplied regex on backtracking engine | Prefer `contains`/`startsWith`; use `RE2`/linear NFA if regex required |
| **6** | Silent `NaN` / `Infinity` Corruption | Unchecked division by zero or float overflow | Explicit `denom === 0` guard + integer minor-unit math for money |
| **7** | Broken Precedence / Associativity | Ad-hoc string splitting or regex replacements | Explicit Pratt binding-power table + golden precedence test suite |
| **8** | Runtime Failure from Bad Field Name | Only parsing rules when an order/user hits them | Compile-time AST schema validation before saving rule to DB |
| **9** | Un-Debuggable User Errors | Returning generic `"Invalid expression"` string | Token source spans (`line:col`) + caret pointer error formatting |
| **10** | Re-Parsing Bottleneck at Scale | Lexing/parsing identical rule strings per request | Versioned AST cache keyed by `(rule_id, dsl_version, hash)` |

---

## Delivery Gate Checklist (run before reporting)

- [ ] **Zero Host Eval:** Zero calls to `eval()`, `new Function()`, `vm`, `exec()`, or unsafe dynamic code generators exist anywhere in the rule/expression path
- [ ] **Bounded Lexer & Parser:** Input length (`<= 4,096` chars), nesting depth (`<= 16`), and AST node count (`<= 256`) are enforced in a linear `O(n)` lexer + Pratt parser with explicit precedence tests
- [ ] **Compile-Time Validation & Versioning:** Rules are schema-validated (field names, function allowlist, argument types/arity) before persistence and tagged with a `dsl_version`
- [ ] **Fuel-Bounded Safe Evaluation:** Evaluator tracks a hard step-budget `fuel`, enforces `Object.hasOwn()` with prototype/dunder blocking, guards against `NaN`/`Infinity`/division-by-zero, and uses exact/minor-unit math for currency
- [ ] **Actionable Diagnostics:** All syntax, type, and runtime errors emit structured `{ code, message, line, col, start, end }` payloads with clear caret-pointer formatting