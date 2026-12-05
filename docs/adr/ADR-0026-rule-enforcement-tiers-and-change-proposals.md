---
title: "ADR-0026: Rule Enforcement Tiers & Structured Change Proposals"
adr_id: ADR-0026
source_decision: "Owner Directive (2026-01-01)"
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.0"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
related_adrs:
  - ADR-0006
  - ADR-0022
  - ADR-0025
---

# ADR-0026: Rule Enforcement Tiers & Structured Change Proposals

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

Hard, unquestionable rules protect critical invariants, yet locking every architectural decision and agent rule as permanently unchallengeable prevents agents from surfacing genuinely better tools, patterns, or tradeoffs discovered during implementation. Conversely, allowing agents to silently ignore or bend rules leads to drift and unsafe shortcuts.

## 2. Decision

Classify every ADR, governance standard, and agent rule into one of two explicit enforcement tiers (`rule_tier`):

1. **`MANDATORY_CHALLENGEABLE` (Default at bootstrap for ALL rules & ADRs):**
   - **Strict compliance during execution:** Agents MUST obey the rule/ADR as written—never silently violate, bypass, or work around it.
   - **Proactive improvement proposals permitted:** Whenever an agent identifies a meaningfully better approach (including paid tools/services with significant upside per `ADR-0006` v1.1), it SHOULD bring a structured **Change Proposal** to the owner containing:
     1. **Current Rule/ADR vs. Proposed Change**
     2. **Tradeoffs Table** (`Dimension | Current | Proposed`, covering benefits, downsides/risks, maintenance/upkeep impact, and cost)
     3. **Exact Impact Description** detailing what files, workflows, and behaviors would change.
   - **Human gate:** No change takes effect unless and until explicitly approved by `repo-owner`.
2. **`IMMUTABLE_BOUNDARY` (Opt-in hard lock):**
   - The owner MAY explicitly promote any rule or ADR to `rule_tier: IMMUTABLE_BOUNDARY` when they want a hard "never question this" boundary.
   - Agents enforce `IMMUTABLE_BOUNDARY` rules strictly without proposing revisions.
   - At initial bootstrap, **zero** rules or ADRs start at `IMMUTABLE_BOUNDARY`; all start at `MANDATORY_CHALLENGEABLE`.

## 3. Alternatives Considered

### Treat All Rules & ADRs as Unquestionable Forever
- **Rejected:** Suppresses valuable agent-discovered improvements and forces manual rediscovery of better tradeoffs.

### Treat Rules as Advisory Suggestions Agents Can Override Inline
- **Rejected:** Breaks predictability, violates `AGENTS.md` Invariant #2, and reintroduces agent drift.

## 4. Consequences & Trade-offs

- **Positive:**
  - Combines deterministic compliance during execution with high-signal, structured improvement proposals when genuinely better options exist.
  - Preserves a clean upgrade path to `IMMUTABLE_BOUNDARY` whenever the owner wants to permanently lock a rule.
- **Negative / Costs:**
  - Agents must format proposals with a tradeoffs table and impact summary rather than terse one-line suggestions.

## 5. Verification / Enforcement

- Phase 0.2: Encode `rule_tier: MANDATORY_CHALLENGEABLE` in `ADR-0001`..`ADR-0026`, `AGENTS.md` Invariant #2, and `.agents/rules/change-proposal-protocol.md`.
