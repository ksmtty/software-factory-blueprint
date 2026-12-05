---
title: "ADR-0020: Tiered Model & Effort Escalation Policy"
adr_id: ADR-0020
source_decision: "Owner Directive (2026-01-01)"
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.1"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
related_adrs:
  - ADR-0003
  - ADR-0004
  - ADR-0005
  - ADR-0013
---

# ADR-0020: Tiered Model & Effort Escalation Policy

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

Running high-reasoning frontier models (`Gemini 4 Neon` at `high`/`xhigh` or `Claude Opus`) on every factory task wastes Antigravity Ultra quota (`ADR-0004`) and can drive unnecessary server heat/CPU churn during long loops (`ADR-0013`). In particular, **Claude quota in Antigravity Ultra is significantly smaller than Gemini quota**, so spending Claude tokens on routine implementation would starve high-value adversarial reviews. Conversely, Antigravity's built-in Orchestrator mode only governs sessions inside `agy`—it does not span local Ollama harnesses (`local_only` repos) or factor in host thermal state (`/run/thermal-governor/HOLD`) and Ultra quota headroom.

Furthermore, naive cheap-first loops suffer from the "false economy" trap: a small or low-effort model stuck in a failing test loop burns multiple context windows before eventually failing anyway.

## 2. Decision

Implement a **launcher-owned, role-separated, cheap-first, deterministic escalation picker** across both `agy` CLI and local Ollama harnesses (without adding heavy router infrastructure such as LiteLLM or RouteLLM in v1 per `EC-032`):

1. **Routing tiers & strict model role separation:**
   - **Tier 0 (Zero tokens / zero LLM heat):** Deterministic scripts, formatters, linters, Renovate, Gitleaks, Semgrep, and Trivy. Never spend LLM tokens on mechanical checks.
   - **Tier 1 (Small-scope implementation — default start):**
     - For `local_only` repos (or heat-safe local tickets): the single G18A-benchmarked local model on `primary-host` host GPU.
     - For `cloud_ok` (or `cloud-approved`) repos: **Gemini 4 Hydrogen** (`--effort low|medium`) for small-scope implementations.
   - **Tier 2 / 3 (Larger planning, escalation, and reviews):**
     - **Gemini 4 Neon** (`medium`/`high`/`xhigh`) for larger/complex planning, hard escalations (after max 2 Tier 1 attempts), and complex reviews.
     - **Claude conservation rule (mandatory):** **Claude (Opus)** is reserved **strictly for adversarial reviews only**—never routine implementation—so scarce Claude quota is preserved for deep adversarial critique.
2. **Mandatory fresh-session cross-review:**
   - Every Gemini implementation session MUST be reviewed by a **separate, fresh Gemini session** (independent context window from the original implementer), with **Claude Opus** layered on for high-stakes or complex adversarial reviews.
3. **Launcher picker inputs (deterministic, ~50 lines, no ML router in v1):**
   - `data_class` (`local_only` forces local-only tiers; `ADR-0003`).
   - Role (`implement` vs. `plan` vs. `adversarial_review`) and optional ticket complexity label (`tier::1`, `tier::2`, `tier::3`—defaults to Tier 1).
   - Host thermal state (`/run/thermal-governor/HOLD`; `ADR-0013`).
   - Remaining Ultra quota per **provider (`Gemini` vs. `Claude`)** and **window (`5-hour` vs. `weekly`)** per `ADR-0004` v1.1 (allowing 5h exhaustion, enforcing `≤ 10%` weekly stop unless owner-overridden).
4. **Test-driven escalation with false-economy cap:**
   - Escalate from Tier 1 → Tier 2 (`Gemini 4 Neon`) **only on hard deterministic failure signals**: failing tests/typecheck after **max 2 attempts** at Tier 1, or repeated identical tool-call loop detection.
   - On escalation, pass the **failed diff + exact error traceback** to the higher tier so it does not restart blind.
5. **PoC measurement:** Record `(tier_started, tier_succeeded, escalations)` for every Phase 2 PoC ticket in `docs/history/sessions.md` (`ADR-0005`) so escalation rules are tuned from real data.

## 3. Alternatives Considered

### Always Run `Gemini 4 Neon (high/xhigh)` or Allow Claude for Routine Implementation
- **Rejected:** Exhausts scarce Claude quota and Gemini weekly budget prematurely (`ADR-0004`), ignores `local_only` Ollama workflows (`ADR-0003`), and ignores server thermal `HOLD` signals (`ADR-0013`).

### Self-Review Inside the Same Implementer Session
- **Rejected:** Shares the implementer's blind spots and confirmation bias; a fresh Gemini review session (plus Claude Opus adversarial review where warranted) catches assumptions the original session missed.

### Deploy LiteLLM / RouteLLM Learned Complexity Classifier in v1
- **Rejected (`EC-032`):** Premature infrastructure and maintenance overhead for a single-operator v1 factory.

## 4. Consequences & Trade-offs

- **Positive:**
  - Conserves scarce Claude quota exclusively for high-leverage adversarial reviews while keeping small-scope cloud implementation fast on Gemini 4 Hydrogen and complex planning/escalation on Gemini 4 Neon.
  - Enforces independent fresh-session cross-review across Gemini sessions without burning Claude quota on every routine MR.
  - Works uniformly across `agy` and local harnesses.
- **Negative / Costs:**
  - Exact `agy --model` slugs and `--effort` flags for Hydrogen/Neon/Opus must be verified in Phase 0.1 (`docs/research/agy-capabilities.md`).

## 5. Verification / Enforcement

- Phase 0.1: Capture `agy --help` model slugs and `--effort` CLI flags for Gemini 4 Hydrogen, Gemini 4 Neon, and Claude Opus in `docs/research/agy-capabilities.md`.
- Phase 1.8 / Phase 2: Implement deterministic role/tier picker + fresh-session cross-review + Claude-adversarial-review-only guard + max-2-attempt escalation cap in the factory launcher and track tier outcomes in `docs/history/sessions.md`.
