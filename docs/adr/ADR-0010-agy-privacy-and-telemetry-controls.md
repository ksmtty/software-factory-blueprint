---
title: "ADR-0010: Antigravity Privacy & Telemetry Controls"
adr_id: ADR-0010
source_decision: D12
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.0"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
supersedes: "Master Plan v3.1 assumption of Gitleaks redaction before cloud sends"
related_adrs:
  - ADR-0003
  - ADR-0004
---

# ADR-0010: Antigravity Privacy & Telemetry Controls

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

The owner explicitly prioritizes minimizing personal data exposure to cloud providers. The adversarial review investigated Antigravity CLI (`agy`) under a consumer Antigravity Ultra subscription and established three critical privacy facts:
1. `agy` has **no temporary-chat / zero-retention mode**.
2. Turning CLI **telemetry OFF** opts out of model training and human review under Antigravity's terms (subject to standard abuse/legal exceptions), and pausing **Gemini Apps Activity** reduces account-level retention.
3. Because consumer Ultra carries **no enterprise/contractual no-training SLA**, account toggles alone cannot serve as the sole security control for sensitive repositories or secrets.

## 2. Decision

Codify explicit **privacy and telemetry hygiene** for every desktop and cage `agy` installation, backed by `data_class` (`ADR-0003`) as the primary privacy wall:

1. **Mandatory account & CLI settings (Phase 0.1):**
   - Set Antigravity CLI **telemetry to OFF** on both the operator-workstation and the `cage` VM.
   - **Pause Gemini Apps Activity** on the Google account used by `agy`.
   - Record the exact OAuth scopes granted to Antigravity and confirm **no active GCP billing account** is attached.
2. **Primary privacy boundary = `data_class` (`ADR-0003`):**
   - Because consumer Ultra lacks a contractual no-training guarantee and has no temporary-chat mode, any sensitive, secret-bearing, or infrastructure repository MUST stay `local_only` so it is never sent to cloud endpoints.
3. **Remove non-existent redaction control:**
   - Formally mark v3.1's *"Gitleaks + redaction before cloud sends"* as `SUPERSEDED`. The real control is **zero secrets inside the cage** (`EC-028`) + broker Gitleaks verification before git push.

## 3. Alternatives Considered

### Rely on Pre-Send Redaction Proxy or Assume Consumer Ultra Has Zero Retention (`SUPERSEDED`)
- **Superseded:** `agy` sends file contents directly over TLS; no redaction hook exists, and consumer plans lack contractual zero-retention guarantees.

### Upgrade to host-vaultrprise / Vertex AI Zero-Data-Retention Contracts
- **Rejected:** Violates `D6` (zero new recurring subscriptions or metered cloud billing).

## 4. Consequences & Trade-offs

- **Positive:**
  - Accurately models the real privacy posture of consumer Antigravity Ultra without false assurance.
  - Minimizes telemetry/activity collection while ensuring truly private repos never leave local hardware.
- **Negative / Costs:**
  - Requires manual Phase 0.1 verification of the exact CLI telemetry setting key and headless token storage location.

## 5. Verification / Enforcement

- Phase 0.1: Record telemetry key, paused Gemini Apps Activity confirmation, OAuth scopes, zero-billing confirmation, and headless token path in `docs/research/agy-capabilities.md`.
- Phase 1.8: Bake telemetry-OFF configuration into the `cage` VM cloud-init / Ansible provisioning role.
