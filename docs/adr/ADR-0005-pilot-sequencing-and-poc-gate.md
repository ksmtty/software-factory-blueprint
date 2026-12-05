---
title: "ADR-0005: Pilot Sequencing & PoC Validation Gate"
adr_id: ADR-0005
source_decision: D5
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.1"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
supersedes: "Master Plan v3.1 Phase 4 (flagship-app / self-hosted media server Public Jam as first pilot)"
related_adrs:
  - ADR-0002
  - ADR-0006
  - ADR-0007
---

# ADR-0005: Pilot Sequencing & PoC Validation Gate

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

Master plan v3.1 selected `flagship-app` (self-hosted media server discovery + edge prefetch + cross-device sync + public shareable Jam links) as the factory's first pilot. The adversarial review (`N20`, `N25`) showed that piloting a brand-new complex product makes it impossible to distinguish factory failures from product complexity, and provides no objective measurement of whether the factory actually improves engineering velocity over interactive work.

## 2. Decision

Start small with tightly scoped pilots and a measured Proof-of-Concept (PoC) gate; keep `flagship-app` as the **north star**, not the initial pilot:

1. **Pilot ordering (`D5`):**
   - **Pilot #1 (confirmed):** **Patchgate** (nightly Arch hygiene tool; `ADR-0002` / Backlog `B1`).
   - **Pilot #2:** **Pilot App project (`pilot-app-frontend` and `pilot-app-backend`)** — onboard both existing repositories together as the Pilot App pilot.
   - *Calibration note:* Because both `pilot-app-backend` and `pilot-app-frontend` already exist today, Phase 0 onboards both repos in `registry/repos.yaml`, records 2+ interactive baseline sessions across Pilot App in `docs/history/sessions.md`, and Phase 1.10 uses one small Pilot App ticket as the first supervised pipeline smoke test before Phase 2 launches the Patchgate pilot.
2. **PoC test cohort (~10 tickets):** Execute roughly **10 well-specified tickets** across **Patchgate** and **Pilot App (`pilot-app-frontend` & `pilot-app-backend`)**, split approximately **half local model / half cloud model**.
3. **Objective PoC pass criteria:**
   - **≥ 60%** of tickets merged with **≤ 1 rework round**.
   - **≤ 15 minutes** human review time per MR.
   - **Zero** security, egress, or governance boundary violations.
   - **≤ 1 hour/week** steady-state factory upkeep (`D7`).
4. **North-star product guardrails (`flagship-app`):** When eventually built, keep upstream media API clients unmodified (build Jam/Discovery as companion services) and replace public anonymous Jam links with invite-only, authenticated, expiring access.

## 3. Alternatives Considered

### v3.1 `flagship-app` as First Factory Pilot (`SUPERSEDED`)
- **Superseded:** Conflates multi-service product risk with factory infrastructure validation and delays measurable feedback.

### Informal "Feels Good" Factory Assessment
- **Rejected:** Without Phase 0 interactive baseline metrics (`sessions.md`) and explicit thresholds, hardware investment (`D6`) would be guesswork.

## 4. Consequences & Trade-offs

- **Positive:**
  - Delivers immediate homelab utility (Patchgate) while objectively testing both local and cloud agent paths.
  - Creates a clean apples-to-apples comparison against Phase 0 interactive sessions.
- **Negative / Costs:**
  - Defers `flagship-app` feature work until the factory proves itself on smaller targets.

## 5. Verification / Enforcement

- Phase 0.4: Log ≥2 interactive baseline sessions in `docs/history/sessions.md`.
- Phase 1.10 & Phase 2: Log every PoC ticket in `docs/history/sessions.md` and evaluate the 4 pass criteria before authorizing any hardware spend (`ADR-0006`).
