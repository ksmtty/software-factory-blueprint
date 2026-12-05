---
title: "ADR-0002: Automatic Nightly Arch Hygiene (Patchgate)"
adr_id: ADR-0002
source_decision: "D2'"
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.0"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
supersedes: "D2 (Manual review and approval of every OS update)"
related_adrs:
  - ADR-0005
  - ADR-0007
  - ADR-0008
  - ADR-0023
---

# ADR-0002: Automatic Nightly Arch Hygiene (Patchgate)

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.
>
> **Scope Notice (`EC-032` / Backlog `B1`):** This ADR captures the decided architectural constraints for Patchgate. Detailed implementation design is deferred until the Software Factory spine is running (Phase 2, Pilot #1).

## 1. Context

Both `primary-host` and `secondary-host` run rolling-release Arch Linux. Manual review of every package update (`D2`) conflicts with the operator's ~2 h/week steady-state time budget (`D7`) and invites months of unpatched drift followed by risky bulk updates.

At the same time, blind `pacman -Syu` automation on Arch Linux risks breaking NVIDIA/kernel combinations, missing Arch News manual interventions, or rebooting without a verified pre-update backup.

## 2. Decision

Supersede `D2` and adopt **exception-based automatic nightly hygiene ("Patchgate")** running during a **3–4 am maintenance window** on both Arch Linux servers, designated as **Pilot #1** (`D5`, Backlog `B1`).

Must-honor architectural constraints:
1. **Strict execution order:** `backup → verify → update → reboot-if-needed → health check → notify`. **Abort the update if backup verification fails.**
2. **Soaked Arch Linux Archive pin:** Auto-advance the Arch Linux Archive snapshot date after a **~7-day soak**, allowing the owner to issue a hold on exception rather than approving routine updates.
3. **Arch News gate:** Automatically halt and notify the owner when Arch News publishes a manual-intervention advisory affecting installed packages.
4. **Canary rollout:** Apply to `primary-host` first; apply to `secondary-host` **24 hours later** only if the canary health checks pass.
5. **Deterministic rollback:** Roll back to the previous Arch Linux Archive date using `pacman -Suu`.
6. **Critical CVE fast lane:** Support an explicit fast-lane bypass of the 7-day soak for critical security advisories, fed by the daily deterministic **`vuln-watch`** feed (`ADR-0023`: `arch-audit` / Arch Security Tracker, Arch News RSS, container/lockfile SBOM scans, CISA KEV + global crypto/stack watchlist).

## 3. Alternatives Considered

### `D2` (`SUPERSEDED`): Manual Review and Approval of Every Update
- **Superseded:** Unsustainable within a ≤1 h/week maintenance budget (`D7`); increases risk of skipped updates and large accumulated upgrade jumps.

### Unpinned Nightly `pacman -Syu`
- **Rejected:** No soak buffer for upstream regressions, no canary staging before touching `secondary-host`, and no automatic halt on Arch News manual interventions.

## 4. Consequences & Trade-offs

- **Positive:**
  - Keeps both Arch servers continuously patched with minimal weekly human effort.
  - Protects `secondary-host` with a 24-hour canary window and protects both servers with backup-first gating and archive-date rollback.
  - Serves as a concrete, tightly scoped, high-value **Pilot #1** for validating the Software Factory (`D5`).
- **Negative / Costs:**
  - Requires reliable Day-1 ops notifications (`ntfy.sh` interim → Matrix target (`ADR-0024`)) and verified pre-update backups (`ADR-0008`).
  - Detailed implementation is intentionally deferred until Phase 2 (no speculative planning now).

## 5. Verification / Enforcement

- Deferred to Phase 2 (Pilot #1) once the Phase 1 Software Factory spine and Red-Team Gate are complete.
