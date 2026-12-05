---
title: "ADR-0025: Two-Repo Split — agent-configs & software-factory"
adr_id: ADR-0025
source_decision: "Owner Directive (2026-01-01)"
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.0"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
supersedes: "Master Plan v3.2 single hub repo (~/repos/home)"
related_adrs:
  - ADR-0003
  - ADR-0008
  - ADR-0012
  - ADR-0018
  - ADR-0026
---

# ADR-0025: Two-Repo Split — `agent-configs` & `software-factory`

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

Master Plan v3.2 originally placed both universal agent instructions/skills (`.agents/`, `AGENTS.md`, `docs/governance/`) and Software Factory infrastructure/research (`infra/`, `registry/repos.yaml`, `docs/adr/`, `docs/research/`, `software_factory_master_plan.html`) inside a single `~/repos/legacy-hub` hub repository.

Mixing universal cross-repository practices with infrastructure topology and research notes creates avoidable coupling:
1. **`data_class` separation (`ADR-0003`):** Infrastructure and SOPS-encrypted files MUST remain permanently `local_only`, whereas universal agent rules and skills should stay free of server topology and secrets so they can be used across every repository safely.
2. **Read-only mount hygiene:** Both the desktop (`~/.gemini/config/`) and the `cage` VM consume a read-only clone of universal agent practices. Splitting out `agent-configs` ensures `docs/research/` (untrusted prompt-injection boundary) and `infra/` are physically absent from the read-only mount.

## 2. Decision

Supersede the single `~/repos/legacy-hub` hub repository layout with a clean **two-repository split**:

1. **`~/repos/agent-configs` (Universal Agent Practices for Every Repo Ever):**
   - Holds `AGENTS.md` (≤ 10 universal `always_on` invariants), `.agents/rules/` (`trigger: model_decision`), `.agents/skills/` (Matt Pocock's unmodified stage-spine skills: `grill-me`, `to-spec`, `to-tickets`, `tdd`, `code-review`, plus selected official Anthropic skills from `anthropics/skills`), `.agents/hooks.json` + `.agents/hooks/` (accident guardrails only), and `docs/governance/` (`DOCUMENT_GOVERNANCE_STANDARD_V1.md`, `ENGINEERING_CONSTITUTION.md`).
   - Contains **zero** server topology, **zero** secrets, and **zero** `docs/research/`.
   - Desktop `~/.gemini/config/` points to a timer-refreshed **read-only clone** at `~/.local/share/agent-configs-ro`, and `cage` VMs mount a read-only copy of `agent-configs/.agents`.
2. **`~/repos/software-factory` (Factory Architecture, Registry & Infrastructure — Permanently `local_only`):**
   - Holds `software_factory_master_plan.html`, `docs/adr/` (`ADR-0001`..`ADR-0026`), `docs/research/` (strictly non-normative; NEVER mounted into `cage` VMs), `docs/history/sessions.md`, `registry/repos.yaml`, `infra/` (`scripts/`, `egress/allowlist.yaml`, clean-room `ansible/`, `cloud-init/`), and optional factory-specific repo-local `AGENTS.md` / `.agents/` overlays (such as `/onboard-repo`).
   - Permanently classified `data_class: local_only` in `registry/repos.yaml` (`ADR-0003`).
3. **Separate off-device mirrors (`ADR-0008`):**
   - Mirror both repositories independently to `primary-host:/srv/git/agent-configs.git` and `primary-host:/srv/git/software-factory.git` until GitLab CE on `forge` takes over in Phase 1.

## 3. Alternatives Considered

### Single `~/repos/legacy-hub` Hub Repository (`SUPERSEDED`)
- **Superseded:** Conflates universal agent hygiene with `local_only` server infrastructure and requires extra filtering to keep `docs/research/` and `infra/` out of read-only desktop/`cage` clones.

## 4. Consequences & Trade-offs

- **Positive:**
  - Clean physical isolation between universal agent practices and `local_only` infrastructure/research.
  - Allows `agent-configs` to evolve as the single portable baseline across every repository without carrying homelab details.
- **Negative / Costs:**
  - Requires maintaining two git repositories and two off-device bare mirrors during Phase 0.

## 5. Verification / Enforcement

- Phase 0.2: Initialize git in both `~/repos/agent-configs` and `~/repos/software-factory`, verify zero server topology/secrets in `agent-configs`, and confirm `software-factory` is marked `local_only` + `permanent_local_only: true` in `registry/repos.yaml`.
