---
title: "ADR-0014: Encrypted Git Secrets via SOPS + age"
adr_id: ADR-0014
source_decision: D16
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.0"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
related_adrs:
  - ADR-0003
  - ADR-0008
  - ADR-0012
---

# ADR-0014: Encrypted Git Secrets via SOPS + `age`

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.
>
> **Scope Notice (`EC-032` / Backlog `B3`):** This ADR captures the chosen secrets mechanism and hard boundaries. Full migration of existing homelab secrets is deferred to Backlog `B3` (do not plan in detail yet).

## 1. Context

Infrastructure-as-code portability (`ADR-0012`) requires version-controlling host, Ansible, and container configurations in `~/repos/software-factory/infra/`, while `EC-028` strictly prohibits committing plaintext secrets to source control. Running a dedicated secret-management cluster (such as HashiCorp Vault or Infisical) would violate `EC-032` (*No Speculative Infrastructure*) and `D7` (≤1 h/week upkeep).

## 2. Decision

Adopt **`SOPS` with `age` keys** for storing encrypted infrastructure secrets in git (Backlog `B3`):

1. **Zero plaintext secrets in git:** All secret values in version-controlled YAML/env/Ansible files MUST be encrypted with SOPS + `age` (`EC-028`).
2. **Strict `local_only` classification:** The infrastructure repository holding SOPS-encrypted files MUST remain classified `local_only` in `registry/repos.yaml` (`ADR-0003`) and MUST NEVER be mounted into autonomous `cage` VMs.
3. **Private key hygiene:** Decryption `age` private keys stay off git, outside cages, and backed up safely under `ADR-0008` (with the owner's recovery copies stored in the operator's password manager alongside an offline backup).

## 3. Alternatives Considered

### Plaintext `.env` Files Outside Git (Manual Copy)
- **Rejected:** Breaks IaC reproducibility (`ADR-0012`) and increases disaster-recovery friction.

### Self-Hosted Secrets Server (HashiCorp Vault / OpenBao)
- **Rejected:** High operational overhead, extra stateful service to unseal and back up, violates `EC-032` and `D7`.

### `git-crypt` or Ansible Vault Only
- **Rejected:** SOPS + `age` encrypts only values (preserving YAML/JSON diff readability), avoids GPG key-management complexity, and works cleanly across Ansible, Docker Compose, and shell tooling.

## 4. Consequences & Trade-offs

- **Positive:**
  - Zero running daemon overhead, clean git diffs on keys, simple recovery with an offline `age` key backup.
  - Strictly enforces `EC-028` and `EC-032`.
- **Negative / Costs:**
  - Losing the `age` private key permanently locks encrypted repo secrets; key backup discipline is mandatory.

## 5. Verification / Enforcement

- CI Gitleaks gate blocks accidental plaintext secret commits across all repositories.
- Full secret migration executes later under Backlog `B3`.
