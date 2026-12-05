---
title: "ADR-0018: Ansible Roles Provenance & Clean-Room Independence"
adr_id: ADR-0018
source_decision: D21
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.1"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
related_adrs:
  - ADR-0001
  - ADR-0011
  - ADR-0012
---

# ADR-0018: Ansible Roles Provenance & Clean-Room Independence

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

The read-only archived reference repository at `~/repos/external-reference-iac` (owned by the user's reference author) contains ~420 lines of Ansible roles covering `gitlab`, `backup`, `firewall`, and `tailscale` for Debian/Ubuntu Linux. Because `forge` will run Debian 13 or Ubuntu LTS (`ADR-0001`, `ADR-0011`), Phase 1.5 needs idempotent provisioning roles for those services plus `cage`, `runner`, `broker`, and `thermal_governor`.

## 2. Decision

Commit definitively to **writing all Software Factory Ansible roles from scratch (clean-room)** inside `~/repos/software-factory/infra/ansible/` (`D21`):

1. **Read-only archive boundary preserved:** `~/repos/external-reference-iac` MUST NEVER be modified or copied from.
2. **Clean-room roles authored from scratch:** Write standalone, idempotent Ansible roles (`forge`/`gitlab`, `cage`, `runner`, `broker`, `firewall`, `backup`, `thermal_governor`) directly inside `~/repos/software-factory/infra/ansible/` (drafted with agents, linted locally with `ansible-lint`, and reviewed/applied by `repo-owner`).
3. **Zero external dependency:** No code reuse or permission ask from `~/repos/external-reference-iac` is needed or used.

## 3. Alternatives Considered

### Copy or Adapt Roles From `~/repos/external-reference-iac` (`REJECTED`)
- **Rejected:** Owner elected full clean-room independence rather than borrowing or adapting external reference Ansible roles.

## 4. Consequences & Trade-offs

- **Positive:**
  - Keeps Phase 1 completely unblocked with unambiguous clean-room provenance.
  - Produces Ansible roles tailored specifically to the `forge`/`cage`/`runner` KVM VM topology and Portability Contract (`ADR-0012`).
- **Negative / Costs:**
  - Minor authoring/testing effort for clean-room roles during Phase 1.5 (well within the sprint week 1 budget).

## 5. Verification / Enforcement

- Phase 1.5: All provisioning roles live in `~/repos/software-factory/infra/ansible/`, pass `ansible-lint` and idempotency re-runs against the `forge` VM, and leave `~/repos/external-reference-iac` completely unmodified.
