---
title: Architecture Decision Records — Index
document_class: CONTROLLED_STANDARD
status: APPROVED
owner: repo-owner
version: "1.3"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-02
---

# Architecture Decision Records (`~/repos/software-factory/docs/adr/`)

> **STATUS: APPROVED (`26 APPROVED` · `0 PROPOSED` — updated 2026-01-02)**
>
> Per Document Governance Standard V1 §14 and `ADR-0026`, all `26` ADRs are `APPROVED` with `rule_tier: MANDATORY_CHALLENGEABLE`. Agents MUST follow every ADR during execution and may propose improvements only via a structured Change Proposal (tradeoffs table + impact description).

## Decision Log Traceability Matrix

| Decision | ADR | Title | Scope / Readiness | Rule Tier | Status |
|---|---|---|---|---|---|
| `D1` | [ADR-0001](./ADR-0001-kvm-vms-on-arch-host.md) | KVM Virtual Machines on Arch Linux Host | Core v1 (Phase 1) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D2` | — | *(Manual review of every OS update)* | ⛔ Superseded by `D2′` (`ADR-0002`) | — | `SUPERSEDED` |
| `D2′` | [ADR-0002](./ADR-0002-nightly-arch-hygiene-patchgate.md) | Automatic Nightly Arch Hygiene (Patchgate) | Backlog (`B1`) / Pilot #1 | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D3` | [ADR-0003](./ADR-0003-per-repo-cloud-egress-classification.md) | Per-Repo Cloud Egress Classification (`data_class`) | Core v1 (Phase 0/1) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D4` | [ADR-0004](./ADR-0004-ultra-quota-governor.md) | Antigravity Ultra Quota Governor (v1.2) | Core v1 (Phase 1) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D5` | [ADR-0005](./ADR-0005-pilot-sequencing-and-poc-gate.md) | Pilot Sequencing & PoC Validation Gate (v1.1) | Phase 0–2 | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D6` | [ADR-0006](./ADR-0006-zero-subscription-spend-gate.md) | Zero-Subscription Policy & Hardware Spend Gate (v1.1) | Financial Policy | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D7` | [ADR-0007](./ADR-0007-operator-time-and-upkeep-budget.md) | Operator Time & Steady-State Upkeep Budget (v1.1) | Operational Policy | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D8` | — | *(Off-site backup requirement)* | ⛔ Superseded by `D8′` (`ADR-0008`) | — | `SUPERSEDED` |
| `D8′` | [ADR-0008](./ADR-0008-on-site-off-device-backups.md) | On-Site, Off-Device Pull/Append-Only Backups (v1.2) | Backlog (`B8`) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D9` | — | *(Fact: LAN/Tailscale-only reachability baseline; IPv4 test negative)* | Environmental Fact (`ADR-0009`, `ADR-0016`) | — | `HISTORICAL_RECORD` |
| `D10` | [ADR-0009](./ADR-0009-router-independence-and-semi-trusted-lan.md) | Router Independence (upstream LAN router) & Semi-Trusted LAN | Core v1 / Portability | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D11` | — | *(Fact: Operator mobile device is mobile device)* | Environmental Fact (`ADR-0024`) | — | `HISTORICAL_RECORD` |
| `D12` | [ADR-0010](./ADR-0010-agy-privacy-and-telemetry-controls.md) | Antigravity Privacy & Telemetry Controls | Core v1 (Phase 0/1) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D13` | [ADR-0011](./ADR-0011-factory-vm-placement-on-primary-host.md) | Factory VM Placement on `primary-host` | Core v1 (Phase 1) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D14` | [ADR-0012](./ADR-0012-iac-portability-and-permanent-cage-wall.md) | IaC Portability Contract & Permanent Cage Isolation | Core v1 (All Phases) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D15` | [ADR-0013](./ADR-0013-graduated-thermal-governor.md) | Graduated CPU Thermal Governor (`factory.slice`) | Phase 0.5 / Phase 1 | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D16` | [ADR-0014](./ADR-0014-sops-age-secrets-management.md) | Encrypted Git Secrets via SOPS + `age` | Backlog (`B3`) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D17` | [ADR-0015](./ADR-0015-tailscale-acl-family-isolation.md) | Deny-by-Default Tailscale ACLs for Family Users | Phase 1.4 / Backlog (`B5`) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D18` | [ADR-0016](./ADR-0016-ipv6-exposure-verification-gate.md) | Empirical Cellular IPv6 Exposure Verification Gate | Phase 0.5 Gate (`B7`) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D19` | [ADR-0017](./ADR-0017-retire-legacy-container-ui.md) | Retire Unused Legacy Container Web UI & Audit Host Containers/Services (v1.1) | Phase 0.5 Gate (`B7`) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D20` | [ADR-0024](./ADR-0024-matrix-tuwunel-unified-e2ee-hub.md) | Unified Self-Hosted Matrix E2EE Hub (`Tuwunel` + `Element X`) | Post-`B4` (`ntfy.sh` P1 interim) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D21` | [ADR-0018](./ADR-0018-ansible-roles-provenance-and-independence.md) | Ansible Roles Provenance & Clean-Room Independence (v1.1) | Phase 1.5 | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| `D22` | [ADR-0019](./ADR-0019-snapraid-deletion-guard-and-idle-io.md) | SnapRAID v2 Mass-Deletion Guard & Idle-Priority I/O (v1.1) | Phase 0.5 (Mandatory) / `B14` | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| *Directive* | [ADR-0020](./ADR-0020-tiered-model-and-effort-escalation.md) | Tiered Model & Effort Escalation Policy (v1.1) | Core v1 (Phase 1.8 / PoC) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| *Directive* | [ADR-0021](./ADR-0021-minimal-code-comments-policy.md) | Minimal Code Comments Policy | Core v1 (All Phases) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| *Directive* | [ADR-0022](./ADR-0022-mechanical-enforcement-over-prose.md) | Mechanical Anti-Slop Enforcement Over Prose | Core v1 (All Phases) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| *Directive* | [ADR-0023](./ADR-0023-daily-vulnerability-and-crypto-watch.md) | Daily Vulnerability, Crypto & Whole-Stack Release Watch (`vuln-watch`, v1.2) | Phase 1.5 / Patchgate (`B1`) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| *Directive* | [ADR-0025](./ADR-0025-two-repo-split-agent-configs-and-software-factory.md) | Two-Repo Split — `agent-configs` & `software-factory` | Core v1 (Phase 0.2) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |
| *Directive* | [ADR-0026](./ADR-0026-rule-enforcement-tiers-and-change-proposals.md) | Rule Enforcement Tiers & Structured Change Proposals | Governance (All Phases) | `MANDATORY_CHALLENGEABLE` | `APPROVED` |

## Notes

- **Directory path:** `~/repos/software-factory/docs/adr/` (updated from `~/repos/legacy-hub/docs/adr/` per `ADR-0025`).
- **Optional consolidation:** `ADR-0001` (`D1`), `ADR-0011` (`D13`), and `ADR-0012` (`D14`) are kept individual for 1:1 decision-log traceability and cross-reference each other.
- **Notifier (`D20`) resolved as `ADR-0024` (`APPROVED`):** Self-hosted **Matrix (`Tuwunel` + `Element X`/Desktop)** with isolated `Personal` notes Space (zero AI bot) and `Factory` Space (`ntfy.sh` interim in Phase 1 until `B4` domain is live).
- **Mandatory Phase 0.5 scripts:** Both `thermal-governor` (`ADR-0013`) and `snapraid-sync.sh` v2 (`ADR-0019`) are tracked under `~/repos/software-factory/infra/scripts/`.
