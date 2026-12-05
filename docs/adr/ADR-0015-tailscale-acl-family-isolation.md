---
title: "ADR-0015: Deny-by-Default Tailscale ACLs for Family Users"
adr_id: ADR-0015
source_decision: D17
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.0"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
related_adrs:
  - ADR-0009
  - ADR-0011
  - ADR-0012
---

# ADR-0015: Deny-by-Default Tailscale ACLs for Family Users

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.
>
> **Scope Notice:** The factory-scoped ACL slice runs in Phase 1.4 (`phase0_phase1_checklist.md`); broader tailnet hardening is tracked in Backlog `B5` (do not over-plan yet).

## 1. Context

Tailscale provides zero-cost, CGNAT-safe private access across devices without relying on the upstream LAN router (`ADR-0009`). Non-owner household users (`household-user-1`, `household-user-2`) are regular, non-technical tailnet users who only need media access (host-media/self-hosted media server, plus Pi-hole on `secondary-host`).

With Tailscale's default allow-all policy, any device on the tailnet—including a compromised family laptop or phone—would be able to reach the new `forge` VM (`GitLab CE`) and server administrative ports.

## 2. Decision

Replace Tailscale's default allow-all policy with a **deny-by-default ACL policy using device tags** (`D17`, Phase 1.4, Backlog `B5`):

1. **Least-privilege rules:**
   - **Owner (`repo-owner`):** access to all tailnet services, including `tag:forge`.
   - **Non-owner household users (`household-user-1`, `household-user-2`):** access strictly limited to **host-media / self-hosted media server media ports** on the servers (plus Pi-hole DNS on `secondary-host`).
   - **`tag:forge` (`forge` VM):** reachable **exclusively from the owner**; invisible/blocked from family users and untagged devices.
2. **Key expiry hygiene (Backlog `B5`):** Disable Tailscale key expiry **only on tagged servers**, never on personal/family user devices.
3. **Pre-save safety tests:** Every ACL edit MUST include a Tailscale policy **`tests` block** asserting that household users' host-media/self-hosted media server access still passes *and* their access to `tag:forge` is denied before saving.

## 3. Alternatives Considered

### Keep Default Allow-All Tailscale Policy
- **Rejected:** Exposes GitLab CE (`forge`) and administrative endpoints to non-technical family devices unnecessarily.

### Build Custom Caddy mTLS + Public Port 443 Instead of Tailscale for Phase 1
- **Rejected:** Native host-media mobile apps do not support OS mTLS client certificates, and Tailscale already solves private connectivity at $0 with zero public exposure.

## 4. Consequences & Trade-offs

- **Positive:**
  - Protects `forge` from non-owner tailnet devices while keeping family media working seamlessly.
  - Automated policy `tests` prevent accidental media outages for non-owner household users.
- **Negative / Costs:**
  - Adding new family services later requires an explicit ACL update and test entry.

## 5. Verification / Enforcement

- Phase 1.4: Author deny-by-default Tailscale ACL + `tests` block; confirm tests pass before saving; verify `forge.<tailnet>.ts.net` is reachable only by owner.
- Backlog `B5`: Complete remaining tag/key-expiry audit once the factory is running.
