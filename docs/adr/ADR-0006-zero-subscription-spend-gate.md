---
title: "ADR-0006: Zero-Subscription Policy & Hardware Spend Gate"
adr_id: ADR-0006
source_decision: D6
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.1"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
related_adrs:
  - ADR-0004
  - ADR-0005
  - ADR-0011
  - ADR-0017
  - ADR-0026
---

# ADR-0006: Zero-Subscription Policy & Hardware Spend Gate

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

Self-hosted infrastructure and AI tooling easily drift into recurring cloud bills (VPS hosts, SaaS registries, metered LLM APIs) or premature hardware purchases (extra NVMe drives, GPUs, secondary servers) before the workflow has demonstrated measurable value.

The owner already has capable local hardware (`primary-host` with host CPU / 125 GB RAM / host GPU + operator-workstation with workstation CPU / 32 GB / workstation GPU), an existing Antigravity Ultra subscription, and a CPU cooler planned for upgrade. In addition, an NVMe SSD audit on `primary-host` (pruning stale application backups and unused Docker stacks per `ADR-0017`) is expected to reclaim substantial space—the owner estimates under 100 GB of the 500 GB SSD is actively needed—further reducing any pressure to buy storage upfront.

## 2. Decision

Enforce a **zero-autonomous-subscription policy** and gate all hardware spending on an empirical PoC pass (`ADR-0005`), while allowing well-justified paid-service proposals:

1. **Zero unapproved recurring subscriptions:** No VPS, no paid CI/registry SaaS, no paid GitLab/Nexus/SonarQube tiers, and no extra LLM API billing accounts by default. Cloud models come from the existing Antigravity Ultra plan unless explicitly approved by the owner.
2. **Paid-service proposals permitted with high-bar justification (`ADR-0026`):** Agents MAY propose a paid tool, API, or service when it would deliver a **significant positive improvement**, provided the proposal follows `ADR-0026` with a clear description of what changes and a structured **tradeoffs table** (cost, benefits, risks, self-hosted alternatives) for owner evaluation. Zero autonomous spend remains strictly enforced; owner approval is always required.
3. **Low-cost essentials permitted:** Cheap one-time or low annual utility costs (such as a ~$10/year domain via Cloudflare Registrar in Backlog `B4`) are acceptable when justified.
4. **$0 Phase 0 & Phase 1:** Nothing in Phase 0 or Phase 1 requires buying hardware; SSD cleanup (stale application backups + unused Docker containers under `ADR-0017`) handles Phase 1 storage headroom at `$0`.
5. **Hardware spend decision tree (evaluated only after the ~10-ticket PoC):**
   - **Local model path passes PoC** → invest in a dedicated **GPU** upgrade.
   - **Cloud-only path passes PoC** → invest in a dedicated **NVMe SSD** (for factory capacity/snapshots) + configure **UPS-NUT**.
   - **Both paths fail PoC** → spend **$0** on hardware.

## 3. Alternatives Considered

### Buy Dedicated Factory Hardware Upfront (Second NVMe / Upgraded GPU)
- **Rejected:** Risks sunk cost if the autonomous SDLC workflow fails to beat interactive desktop productivity within the operator's upkeep budget.

### Metered Cloud API Keys for Autonomous Runners
- **Rejected:** Violates zero-subscription constraint and introduces unbounded runaway-loop cost risk.

## 4. Consequences & Trade-offs

- **Positive:**
  - Eliminates runaway cloud spend and ties physical capital strictly to proven PoC outcomes.
  - Forces lean v1 engineering choices (`EC-032`) using free/open editions and existing resources.
- **Negative / Costs:**
  - Constrains Phase 1 SSD capacity to fixed VM caps (~200 GB, aided by pruning stale application backups/unused stacks on the 500 GB NVMe) and constrains cloud throughput to Ultra quota governor limits (`ADR-0004`).

## 5. Verification / Enforcement

- Phase 0.1: Confirm no active GCP billing account is linked to the Google account used by `agy`.
- Phase 2 closeout: Evaluate PoC metrics in `docs/history/sessions.md` against the decision tree before any purchase.
