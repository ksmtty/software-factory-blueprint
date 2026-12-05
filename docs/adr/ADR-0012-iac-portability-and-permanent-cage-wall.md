---
title: "ADR-0012: IaC Portability Contract & Permanent Cage Isolation"
adr_id: ADR-0012
source_decision: D14
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.0"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
related_adrs:
  - ADR-0001
  - ADR-0009
  - ADR-0011
  - ADR-0013
---

# ADR-0012: IaC Portability Contract & Permanent Cage Isolation

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

Running the factory in VMs on `primary-host` (`ADR-0011`) is the right Phase 1 choice, but the owner may later consolidate servers, add a dedicated host after the PoC passes (`ADR-0006`), or change upstream network hardware (`ADR-0009`). Hand-configured VMs with hard-coded IPs or ad-hoc host edits would trap the factory on `primary-host` and make migration a full rewrite.

At the same time, moving onto a dedicated box later must not tempt weakening the security boundary around autonomous agents and untrusted CI code.

## 2. Decision

Enforce an **8-point Portability Contract** across every Phase 1 and future infrastructure change so migrating from VMs to bare metal (or another host) is strictly an **Ansible inventory change**:

1. **Everything is code in `~/repos/software-factory/infra/`:** Provision via `cloud-init` + Ansible roles (`forge`, `cage`, `runner`, `broker`, `thermal_governor`).
2. **Address services by name:** Use Tailscale MagicDNS now (`forge.<tailnet>.ts.net`) and a personal domain later; never hard-code IP addresses in configs or scripts.
3. **State lives only in declared paths:** Persist state solely in `/srv/gitlab/{config,data,logs}`, `/srv/factory/{transcripts,state}`, and backups. Everything else MUST be rebuildable from git.
4. **Single egress policy file:** Define allowed destinations in one file (`infra/egress/allowlist.yaml`), rendered into `nftables` + proxy config wherever the outer wall runs. Notifications (`ntfy.sh` / Matrix) MUST be emitted strictly from the host or bundle broker — never from inside `cage` — and `cage` VM-to-VM lateral traffic to `forge`/`runner` MUST be dropped at both L2 (`table bridge`) and L3 (`table inet`).
5. **Slice-based resource limits:** Apply CPU weights and thermal throttling to systemd `factory.slice`, which works identically for VMs or bare-metal units.
6. **Zero `0.0.0.0` binds:** Bind every factory service strictly to a named interface (Tailscale or internal bridge).
7. **Permanent wall for `cage` and `runner`:** **`forge` may move to bare metal later, but `cage` and `runner` MUST ALWAYS remain inside a VM or microVM** even on a dedicated machine—the kernel boundary is the security requirement, not a hardware workaround. Provisioning/Ansible access on `cage` and `runner` MUST use a dedicated key-only `provisioner` sudo account (keeping the human `repo-owner` identity separate from automated VM provisioning, with `AllowAgentForwarding no`, `AllowTcpForwarding no`, and `0700` home isolation), while `agent` inside `cage` runs unprivileged with zero sudo and read-only `/srv/work/inbox` + `/opt/agent-configs`.
8. **Zero dependency on the upstream LAN router:** No upstream router DNS, VLAN, or firewall dependencies (`ADR-0009`).

## 3. Alternatives Considered

### Configure Phase 1 VMs Manually via SSH Commands
- **Rejected:** Creates snowflake VMs that are brittle to rebuild, hard to audit, and painful to migrate to new hardware after PoC.

### Allow Moving `cage` and `runner` Directly to Bare Metal on a Future Dedicated Box
- **Rejected:** Autonomous agents and MR pipelines execute untrusted code; a disposable VM/microVM boundary is permanent regardless of host hardware.

## 4. Consequences & Trade-offs

- **Positive:**
  - Guarantees clean hardware migration, disaster recovery rebuilds, and reproducible configuration drift checks.
  - Preserves defense-in-depth permanently for agent execution and CI runners.
- **Negative / Costs:**
  - Requires slightly more discipline during Phase 1 setup (writing Ansible roles and `allowlist.yaml` instead of ad-hoc commands).

## 5. Verification / Enforcement

- Phase 1.5–1.8: Provision `forge`, `cage`, and `runner` exclusively from `software-factory/infra/` code; validate rebuildability via the Phase 1.5 scratch-VM GitLab backup restore test.
