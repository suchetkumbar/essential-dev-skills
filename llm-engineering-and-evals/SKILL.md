---
name: llm-engineering-and-evals
description: "Production LLM, RAG, and AI agent engineering system governing model routing, deterministic structured outputs, hybrid retrieval pipelines, context-window hygiene, latency/cost budgets, and automated evaluation gates. Prevents hallucinated facts, broken JSON parsers, cross-tenant RAG leakage, runaway token bills, infinite agent tool loops, and unverified prompt regressions. Use whenever building, reviewing, optimizing, or evaluating LLM endpoints, RAG pipelines, AI agents, or prompt templates—even if the user does not name the skill."
---

# LLM Engineering & Evals (Production AI System)

This skill enforces deterministic engineering discipline over probabilistic language models by replacing prompt guesswork with **typed contracts**, **grounded hybrid retrieval**, **bounded agent execution**, and **automated CI eval gates**.

- **Zero framework bloat:** Implement patterns directly using the project's native SDK (`OpenAI`, `Anthropic`, `Google GenAI`, `Vercel AI SDK`, `LiteLLM`, or `Instructor`) and database (`pgvector`, `Qdrant`, `Neon`) without injecting heavy wrapper abstractions.
- **Complete production spec:** Exact architectural rules, RAG standards, and evaluation thresholds live in [Operations Reference](#operations-reference) and [Production AI Controls Matrix](#production-ai-controls-matrix).

## Workflow

1. **Define the contract, latency, and cost budget first.**
   - Classify the task (`extraction`, `classification`, `grounded QA`, `synthesis`, or `multi-step agent`) and assign a target model tier, max input/output token ceiling, and Time-To-First-Token (`TTFT`) budget before writing prompts.
   - Define a strict output schema (`Zod` or `Pydantic`) for every non-streaming machine-consumed response.
2. **Isolate instructions, context, and tenant boundaries.**
   - Separate immutable system instructions from untrusted user input and retrieved RAG chunks using distinct message roles or explicit XML boundary tags (`<context>`, `<user_query>`).
   - Enforce metadata pre-filtering (`tenant_id` / `user_id`) inside the vector/database query *before* similarity scoring—never post-filter after retrieval.
3. **Build deterministic retrieval and bounded tool loops.**
   - Combine dense vector similarity with lexical keyword search (`BM25` / `tsvector`) fused via Reciprocal Rank Fusion (`RRF`), followed by a cross-encoder reranker when precision is critical.
   - Cap agent tool-calling loops with hard step limits (`max_steps <= 5`), per-tool timeouts, and idempotent write confirmations.
4. **Gate every prompt and model change with automated evals.**
   - Run the golden dataset (`>= 30` representative and adversarial cases) against deterministic assertions and LLM-as-a-Judge rubrics before shipping, then verify every item in [Delivery Gate Checklist](#delivery-gate-checklist-run-before-reporting).

## Mandatory Guardrails

- **Never parse raw LLM text with regex:** Use native Structured Outputs (`json_schema` / `response_format`) backed by runtime `Zod`/`Pydantic` validation and bounded retries (`max_retries: 2`).
- **Never post-filter multi-tenant RAG:** Always apply `WHERE tenant_id = $1` (or RLS) at the index/database query layer so unauthorized documents never enter the candidate pool or context window.
- **Zero unbounded agent loops:** Every autonomous tool-use loop must enforce a hard iteration ceiling, token budget cap, and cycle detection to prevent infinite retries and runaway API spend.
- **Explicit abstention over hallucination:** Instruct grounded RAG endpoints to return a structured `insufficient_evidence` state whenever retrieved context lacks verifiable support for the query.

---

## Operations Reference

### A. Prompt Architecture & Model Routing

1. **Task-Tiered Model Routing:**
   - Route high-volume classification, entity extraction, and routing checks to fast, low-cost frontier-mini models (`< 300ms` latency); reserve frontier reasoning models for multi-hop synthesis, code generation, or ambiguous planning.
2. **Structured System Prompt Anatomy:**
   - Organize prompts into deterministic sections: **Role & Objective**, **Hard Constraints & Abstention Rules**, **Output Schema Rules**, **Few-Shot Edge Examples (2–3 max)**, and **Delimited Runtime Context**.
   - Place static instructions and few-shot examples at the very top of the prompt prefix to maximize provider **Prompt Caching** (`50–90%` input token cost and TTFT reduction).
3. **Typed Structured Outputs:**
   - Enforce strict JSON Schema decoding (`strict: true`) with explicit `enum` fields for categories, nullable fields instead of omitted keys, and a brief `reasoning` field ordered *before* the final classification/decision field to improve accuracy.

### B. Retrieval-Augmented Generation (RAG) Pipeline

4. **Structure-Aware Chunking:**
   - Split documents along semantic boundaries (Markdown headings, HTML sections, function/class blocks, or paragraph boundaries) at `300–600 tokens` with `10–15%` overlap rather than naive fixed-character slicing.
   - Prepend parent document title and section breadcrumb metadata to every chunk before embedding so isolated chunks retain global context.
5. **Hybrid Retrieval & Reranking:**
   - Execute parallel dense embedding search and sparse lexical search (`BM25` / Postgres `tsvector`), merge top-`20` candidates via **Reciprocal Rank Fusion (RRF)**, and optionally rerank down to the top `3–5` chunks (`<= 2,500` context tokens total) to avoid "Lost in the Middle" degradation.
6. **Verifiable Citations & Grounding:**
   - Assign each retrieved chunk a short stable ID (`[doc_1]`, `[doc_2]`) in the prompt and require the model to emit inline chunk IDs alongside factual claims; strip or flag claims lacking valid source IDs.

### C. Agentic Tool Execution & Context Hygiene

7. **Minimal, Orthogonal Tool Definitions:**
   - Keep active toolsets under `8–12` tools per agent turn with crisp descriptions, strict parameter schemas, and concrete examples; merge overlapping read tools to prevent tool-selection confusion.
8. **Context Compaction & Tool Output Truncation:**
   - Cap raw tool return payloads (`<= 2,000 tokens` per tool call) by summarizing large logs/rows before appending to conversation history, and summarize older conversation turns once history exceeds `60%` of the target context budget.
9. **Human-in-the-Loop & Idempotency for Side Effects:**
   - Require explicit confirmation gates or dry-run previews for mutating tools (sending emails, modifying database records, triggering payments), and attach idempotency keys to prevent duplicate execution on retries.

### D. Latency, Cost & Resilience Engineering

10. **Streaming & Perceived Speed (Doherty Threshold):**
    - Stream user-facing text responses via SSE/WebSockets so **Time-To-First-Token (`TTFT`) stays under `500ms`**, and emit progress status events (`"Searching docs..."`, `"Verifying sources..."`) during multi-step tool calls.
11. **Semantic & Exact-Match Caching:**
    - Cache deterministic extraction/classification calls by SHA-256 hash of `(model, prompt_version, input_payload)` and use high-threshold (`cosine >= 0.96`) semantic caching for repeated FAQ/RAG queries.
12. **Fallback Chains & Circuit Breakers:**
    - Configure per-call timeouts (`10–25s`), exponential backoff with jitter on `429`/`503` errors, and automatic fallback to a secondary model/provider when primary error rates exceed threshold.

### E. Automated Evaluation & Observability (Evals)

13. **Three-Tier Evaluation Suite:**
    - **Tier 1 — Deterministic Code Assertions:** Verify JSON schema validity, enum membership, citation ID existence, latency ceiling, token count, and regex/keyword invariants on `100%` of runs.
    - **Tier 2 — Reference-Based Metrics:** Measure `Recall@K` and `MRR` on retrieval datasets independently from generation quality.
    - **Tier 3 — Calibrated LLM-as-a-Judge:** Score **Faithfulness** (grounded strictly in retrieved context), **Answer Relevance**, and **Tone/Policy Compliance** using binary (`PASS`/`FAIL`) or `1–3` rubrics with required chain-of-thought justification.
14. **Golden Dataset & Failure-to-Test Loop:**
    - Maintain a version-controlled golden dataset covering happy paths (`50%`), edge cases/missing context (`30%`), and adversarial prompt injections (`20%`). Promote every production user failure or hallucination into a permanent regression test case.
15. **End-to-End Trace Telemetry:**
    - Log `trace_id`, `prompt_version`, `model_id`, `retrieved_chunk_ids`, `input_tokens`, `output_tokens`, `cached_tokens`, `ttft_ms`, `total_latency_ms`, and `estimated_cost_usd` for every LLM call (with PII redacted).

---

## Production AI Controls Matrix

| # | Failure Mode | Root Cause | Mandatory Engineering Control |
| :--- | :--- | :--- | :--- |
| **1** | Broken JSON / Parser Crash | Unconstrained text generation | Native `json_schema` (`strict: true`) + `Zod`/`Pydantic` validation |
| **2** | Hallucinated Facts | Missing context or weak prompt | Grounded chunk IDs + explicit `insufficient_evidence` abstention |
| **3** | Cross-Tenant Data Leak | Post-filtering RAG results | Mandatory pre-filter (`WHERE tenant_id = ?`) inside vector/SQL query |
| **4** | Poor Keyword/ID Recall | Dense vector-only search | Hybrid Dense + BM25 search fused via RRF + semantic chunking |
| **5** | Context Rot & High Cost | Dumping raw logs/history | Truncate tool outputs (`<= 2k` tokens), compact history, prefix cache |
| **6** | Runaway Agent Spend | Unbounded tool retry loops | Hard `max_steps <= 5`, token cap, and duplicate-call cycle guard |
| **7** | Sluggish UX (`> 2s` wait) | Blocking non-streamed calls | SSE token streaming (`TTFT < 500ms`) + fast-tier model routing |
| **8** | Silent Prompt Regression | "Vibe-checking" prompt edits | CI eval gate against golden dataset (`Faithfulness >= 95%`, `Schema = 100%`) |
| **9** | Provider Outage / `429` | Single-model hard dependency | Timeouts + jittered exponential backoff + fallback model routing |
| **10** | Blind Production Debugging | Unlogged prompts/chunks | Structured trace logs with `prompt_version`, chunk IDs, latency & cost |

---

## Delivery Gate Checklist (run before reporting)

- [ ] **Schema & Parsing:** `100%` of machine-consumed LLM responses enforce strict JSON Schema decoding and runtime `Zod`/`Pydantic` validation
- [ ] **RAG Isolation & Grounding:** Multi-tenant queries pre-filter by `tenant_id`/`user_id` at the database layer, use hybrid retrieval + structure-aware chunking, and enforce verifiable chunk citations or abstention
- [ ] **Agent Safety Bounds:** All tool-calling loops enforce `max_steps <= 5`, per-tool payload truncation (`<= 2,000` tokens), and confirmation gates on mutating actions
- [ ] **Latency & Cost Hygiene:** Static system prefixes are ordered for prompt caching, user-facing endpoints stream tokens (`TTFT < 500ms`), and timeouts/fallbacks are configured
- [ ] **CI Eval Gate & Telemetry:** Golden dataset evals (deterministic assertions + LLM-as-a-Judge faithfulness checks) pass without regression, and structured trace telemetry (`prompt_version`, tokens, latency, cost) is wired