---
title: "ADR-0007: Operator Time & Steady-State Upkeep Budget"
adr_id: ADR-0007
source_decision: D7
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.1"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
related_adrs:
  - ADR-0002
  - ADR-0005
  - ADR-0006
---

# ADR-0007: Operator Time & Steady-State Upkeep Budget

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

Master plan v3.1 proposed deploying 12+ interconnected self-hosted systems (GitLab, Nexus, SonarQube, Trivy, Gitleaks, Kaniko, Graphify, Obsidian MCP, Hermes, LiteLLM, `git-ai`/`jj`, Postgres queue, 4K Gaming Guard) for a single operator. Maintaining that fleet would easily consume more time than the factory saves, directly contradicting `EC-032` (*No Speculative Infrastructure*).

The operator's available time is strictly bounded: **~2 hours/week in steady state**, plus an intensive sprint window of **~2 weeks × 12 hours over dedicated sprint window**.

## 2. Decision

Adopt the operator's real time budget as a **first-class architectural constraint**:

1. **Schedule alignment:**
   - **Phase 0 (Desktop only):** ~2 hours/week until dedicated sprint window.
   - **Phase 1 (Server spine):** Winter break, week 1.
   - **Phase 2 (Pilot #1 Patchgate + ~10-ticket PoC):** Winter break, week 2.
2. **Steady-state upkeep cap:** Ongoing maintenance of the Software Factory MUST remain **≤ ~1 hour/week** (a mandatory PoC pass criterion in `ADR-0005`).
3. **Strict `EC-032` v1 cut:** Exclude Nexus CE, SonarQube CE, Hermes, LiteLLM, Graphify/Obsidian MCP, ui-reviewer, auto Gaming Guard, `git-ai`/`jj`, Postgres queue, and public Jam from v1. Any future component MUST demonstrate a concrete trigger and fit within the ≤1 h/week maintenance ceiling.
4. **Small reviewable MRs (split, never hide work):** Enforce small vertical slice MRs (~400-line diff cap) so human review stays **≤ 15 minutes/MR**. **Never hide work, omit implementation detail, or over-summarize** to fit under 400 lines; when a change legitimately exceeds ~400 lines, **split it into 2 or more small, stacked/sequential MRs** (as many slices as needed) so every MR remains complete, transparent, and easy to review.

## 3. Alternatives Considered

### Retain Full v3.1 12-System Architecture in v1 (`SUPERSEDED`)
- **Superseded:** Exceeds a 1-person ≤1 h/week maintenance ceiling, violates `EC-032`, and risks abandoning the factory before shipping any software.

## 4. Consequences & Trade-offs

- **Positive:**
  - Makes Phase 0 and Phase 1 realistically completable within the available dedicated sprint window sprint.
  - Prevents operational burnout and keeps the factory serving product velocity rather than vice versa.
- **Negative / Costs:**
  - Postpones convenience features (automated chat orchestration, code graphs, artifact caching) until earned by actual friction.

## 5. Verification / Enforcement

- Phase 0.4 & Phase 2: Track operator review minutes and weekly maintenance time in `docs/history/sessions.md`; enforce ≤1 h/week upkeep as a hard PoC exit gate.
