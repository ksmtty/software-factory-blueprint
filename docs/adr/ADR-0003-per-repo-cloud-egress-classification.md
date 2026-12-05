---
title: "ADR-0003: Per-Repo Cloud Egress Classification (data_class)"
adr_id: ADR-0003
source_decision: D3
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.0"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
supersedes: "Master Plan v3.1 implicit cloud-for-all-coding-cages + Gitleaks redaction before cloud sends"
related_adrs:
  - ADR-0010
  - ADR-0012
  - ADR-0014
---

# ADR-0003: Per-Repo Cloud Egress Classification (`data_class`)

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

Master plan v3.1 contained an internal contradiction: it adopted `EC-027` ("private repos stay on local host GPU/workstation GPU") while simultaneously sending coding work to cloud models (Gemini/Claude via Antigravity Ultra) in Step 6, relying on an unimplementable "Gitleaks + redaction before cloud sends" control (`agy` transmits whatever files it reads).

Furthermore, consumer Antigravity Ultra provides no contractual no-training guarantee (`ADR-0010`), making explicit per-repository classification the only dependable data-egress boundary.

## 2. Decision

Enforce an explicit, **launcher-checked per-repository `data_class`** in `~/repos/software-factory/registry/repos.yaml`:

- **Allowed classes:**
  - `local_only` (**mandatory default**) — cloud models are strictly prohibited; only local inference (host Ollama) may touch the repo, and `cage` receives **zero external proxy domains** (`cage-local.tinyproxy` is an empty deny-all allowlist; no runtime package-registry access—offline pre-warmed dependencies only).
  - `cloud_ok_with_approval` — defaults to local (`local_only` egress); per-ticket cloud escalation is permitted only when the owner explicitly applies a `cloud-approved` label in GitLab.
  - `cloud_ok` — explicitly authorized by the owner for cloud models (Antigravity Ultra) and runtime package-registry access during dev (`cage-cloud.tinyproxy`), while lockfile/dependency merges still require the security & dependency reviewer agent + Trivy/OSV review and the owner's `human-approved-paths` gate.
- **Onboarding workflow:** A `/onboard-repo` skill MUST explicitly prompt the owner to choose `data_class` when adding a repository to `registry/repos.yaml` (and record an ADR/entry). Infrastructure and secret-bearing repositories (e.g., `~/repos/software-factory` / `software-factory/infra/`) are permanently `local_only`.
- **Mechanical enforcement:** The factory job launcher MUST read `registry/repos.yaml` before dispatching a cage job and refuse to launch a cloud model on any `local_only` repo (or `cloud_ok_with_approval` repo lacking the human-applied `cloud-approved` label).
- **Host egress wall:** Enforce network egress on the host (`nftables` + SNI/CONNECT hostname allowlist proxy rendered from `infra/egress/allowlist.yaml`). Cages are termed **egress-restricted**, never "air-gapped."

## 3. Alternatives Considered

### v3.1 "Gitleaks + Redaction Before Cloud Sends" (`SUPERSEDED`)
- **Superseded:** No interception point exists inside `agy` to redact arbitrary source files prior to cloud transmission. The true controls are zero secrets in cages, `data_class` enforcement, and host egress filtering.

### Blanket Cloud Access or Blanket Local-Only Policy
- **Rejected:** Blanket cloud violates `EC-027` for sensitive homelab/infra repos; blanket local-only forfeits Antigravity Ultra capabilities on low-sensitivity application code.

## 4. Consequences & Trade-offs

- **Positive:**
  - Eliminates the v3.1 `EC-027` contradiction with a mechanical, default-deny gate (`local_only`).
  - Makes every escalation to Gemini/Claude explicit, auditable, and human-authorized.
- **Negative / Costs:**
  - Requires onboarding each repository via `/onboard-repo` and maintaining `registry/repos.yaml`.
  - Cloud-authorized repos still require strict secret hygiene (zero secrets in code/fixtures/cages).

## 5. Verification / Enforcement

- Phase 0.2/0.3: Create `registry/repos.yaml` and `/onboard-repo` skill; onboard `pilot-app-backend` and `pilot-app-frontend`.
- Phase 1.8: Launcher pre-flight check rejects cloud model dispatch on `local_only` repos; host `nftables`/proxy blocks non-allowlisted destinations (verified in Red-Team Gate RT-2).
