---
title: "ADR-0022: Mechanical Anti-Slop Enforcement Over Prose"
adr_id: ADR-0022
source_decision: "Owner Directive (2026-01-01 · Lauren Tan O_zcc6Xl12g)"
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.0"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
related_adrs:
  - ADR-0005
  - ADR-0020
  - ADR-0021
---

# ADR-0022: Mechanical Anti-Slop Enforcement Over Prose

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

When autonomous coding agents ship changes at volume, natural-language warnings in `AGENTS.md` or `CLAUDE.md` suffer from two structural failures:
1. **"Config slop" decay:** As markdown instruction files grow with accumulated band-aid rules, agents ignore lower-priority prose clauses as context fills up.
2. **Codebase mimicry:** AI-generated "slop" mirrors the codebase it reads. Dead code, legacy shortcuts, and anti-patterns already sitting in a repository become the agent's implicit style guide.

## 2. Decision

Adopt Lauren Tan's **Inverse Pyramid of Corrections** and **weed-the-garden** codebase hygiene across `~/repos/agent-configs`, `~/repos/software-factory`, and all onboarded repositories:

1. **Keep `AGENTS.md` capped at ≤ 10 invariants:** Never solve a recurring agent mistake by appending another prose warning to `AGENTS.md`.
2. **Promote every repeated mistake into a mechanical check:** When an agent repeatedly violates a pattern (e.g., banned imports, unsafe APIs, missing validation, `app → experiments` leakage, noisy comments), convert that correction into:
   - a **custom lint rule** (Semgrep CE, Ruff, ESLint, Clippy),
   - a **strict type / schema constraint**, or
   - an **automated CI test** inside read-only `home-ci`.
   *"An agent can ignore `AGENTS.md`, but it cannot ignore a failing lint or CI gate."*
3. **Weed the garden continuously:** When touching legacy modules (such as `pilot-app-backend` and `pilot-app-frontend`), remove dead code, stale comments (`ADR-0021`), and anti-patterns deliberately so future agents do not imitate them.
4. **Tight inner/outer verification loops:** Fast deterministic checks run locally inside the `cage` VM (`ADR-0020` Tier 0) before the authoritative `runner` VM (`home-ci`) gates MR merge.

## 3. Alternatives Considered

### Growing `AGENTS.md` / `CLAUDE.md` With Every New Edge Case
- **Rejected:** Causes prompt bloat, degrades instruction adherence, and wastes tokens on every turn.

## 4. Consequences & Trade-offs

- **Positive:**
  - Enforces architectural and style discipline deterministically across both local host GPU models and cloud models (`ADR-0020`).
  - Keeps human MR review under the ≤ 15 min/MR PoC target (`ADR-0005`).
- **Negative / Costs:**
  - Requires investing a few minutes to write a Semgrep rule or linter check instead of a quick markdown bullet when patterns recur.

## 5. Verification / Enforcement

- Phase 0.2 & Phase 1.6: Maintain `AGENTS.md` ≤ 10 invariants and place mechanical rules in `home-ci` (Semgrep CE, language linters, import-linter, license checker, protected-paths guard).
