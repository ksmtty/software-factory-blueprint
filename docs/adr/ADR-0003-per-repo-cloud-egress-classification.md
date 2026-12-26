---
title: "ADR-0003: Per-Repo Cloud Egress Classification (data_class)"
adr_id: ADR-0003
source_decision: D3
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.2"
authoritative: true
approved_date: 2026-01-01
updated_date: 2026-12-23
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
supersedes: "Master Plan v3.1 implicit cloud-for-all-coding-cages + Gitleaks redaction before cloud sends"
related_adrs:
  - ADR-0010
  - ADR-0012
  - ADR-0014
---

# ADR-0003: Per-Repo Cloud Egress Classification (`data_class`)

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). v1.1 Change Proposal (H6: zero cage package registries + `www.googleapis.com` cloud-only) approved 2026-12-22; v1.2 (repo-level `cloud_ok` default for vetted app repos + per-ticket `local-dev-only`/`local-review-only` opt-down labels) approved 2026-12-23. Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

Master plan v3.1 contained an internal contradiction: it adopted `EC-027` ("private repos stay on local host GPU/workstation GPU") while simultaneously sending coding work to cloud models (Gemini/Claude via Antigravity Ultra) in Step 6, relying on an unimplementable "Gitleaks + redaction before cloud sends" control (`agy` transmits whatever files it reads).

Furthermore, consumer Antigravity Ultra provides no contractual no-training guarantee (`ADR-0010`), making explicit per-repository classification the only dependable data-egress boundary.

## 2. Decision

Enforce an explicit, **launcher-checked per-repository `data_class`** in `~/repos/software-factory/registry/repos.yaml`:

- **Allowed classes:**
  - `local_only` (**mandatory default**) — cloud models are strictly prohibited; only local inference (host Ollama) may touch the repo, and `cage` receives **zero external proxy domains** (`cage-local.tinyproxy` is an empty deny-all allowlist; no runtime package-registry access—offline pre-warmed dependencies only).
  - `cloud_ok_with_approval` — defaults to local (`local_only` egress); per-ticket cloud escalation is permitted only when the owner explicitly applies a `cloud-approved` label in GitLab.
  - `cloud_ok` — explicitly authorized by the owner for cloud models (Antigravity Ultra) during cloud egress windows (`cage-cloud.tinyproxy`). `pilot-app-backend` and `pilot-app-frontend` may use `cloud_ok` once vetted (v1.2); infrastructure repos remain permanently `local_only`. `cage` never receives runtime package-registry access for any `data_class`; dependencies come only from offline pre-warmed caches. Lockfile/dependency merges still require the security & dependency reviewer agent + Trivy/OSV review and the owner's `human-approved-paths` gate.
- **Per-ticket local-only opt-down labels (v1.2, strictly downward):**
  - `local-dev-only`: Forces `triage`, `plan`, `implement`, and `qa` onto local Ollama (offline `cage-local`), scoping local changes tightly while allowing cloud `adversarial_review` / `plan_review` unless `local-review-only` is also set. **Caveat:** When only `local-dev-only` is set, the cloud reviewer still inspects the diff and repo files inside `cage` — use **both** labels (or a `local_only` repo) when secrets or private data must never leave the host.
  - `local-review-only`: Forces `adversarial_review`, `plan_review`, and `security_deps` onto local Ollama (offline `cage-local`).
  - Opt-down labels never escalate a `local_only` or unapproved `cloud_ok_with_approval` repo to cloud. Any presence of the label forces local execution (fail-closed toward local).
- **Onboarding workflow:** A `/onboard-repo` skill MUST explicitly prompt the owner to choose `data_class` when adding a repository to `registry/repos.yaml` (and record an ADR/entry). Infrastructure and secret-bearing repositories (e.g., `~/repos/software-factory` / `software-factory/infra/`) are permanently `local_only`.
- **Mechanical enforcement:** The factory job launcher MUST read `registry/repos.yaml` before dispatching a cage job and refuse to launch a cloud model on any `local_only` repo (or `cloud_ok_with_approval` repo lacking the human-applied `cloud-approved` label).
- **Host egress wall:** Enforce network egress on the host (`nftables` + SNI/CONNECT hostname allowlist proxy rendered from `infra/egress/allowlist.yaml`). Cages are termed **egress-restricted**, never "air-gapped."

### §2.1 Cloud Egress Window: Accepted Residual Risk (v1.1)

- `cage-cloud.tinyproxy` includes `www.googleapis.com`, which `agy` requires for its eligibility check (`/oauth2/v2/userinfo`) on both `agy -p` and `agy usage --json`.
- Because `tinyproxy` filters TLS `CONNECT` by hostname only (not URL path), a prompt-injected cloud job can send data to attacker-owned Google resources during a cloud egress window, including the `agent` user's OAuth token.
- Compensating controls:
  - (a) Only `cloud_ok` repos or `cloud_ok_with_approval` repos with a human-applied `cloud-approved` label may open the cloud egress window.
  - (b) A global cage lock (`/run/factory/cage.lock`) serializes jobs, and the `cage-local` profile is forced and read back after every cloud job, before every local job, and at boot (`tinyproxy-cage-reset.service`).
  - (c) Per-UID inboxes/outboxes, `umask 077`, `trap` cleanup, `pkill`, golden config reinstall, and a fail-closed local-residue hygiene check before every cloud job prevent `local_only` data from being present during the window.
  - (d) Advisory briefs and outbox bundles are secret-scanned before publication or push.
  - (e) The owner checks the OAuth token's scopes manually and maintains a revocation runbook (never automated).
  - (f) No code runs `agy usage` inside `cage` today (usage arrives via `--usage-json`). Any future in-cage `agy usage` probe MUST run inside the same locked cloud egress window and only after `decide_launch` has cleared the job for cloud.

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
  - Cloud windows cannot prevent exfiltration to Google-hosted attacker resources; protection relies on what `cage` contains during the window and on token revocation.

## 5. Verification / Enforcement

- Phase 0.2/0.3: Create `registry/repos.yaml` and `/onboard-repo` skill; onboard `pilot-app-backend` and `pilot-app-frontend`.
- Phase 1.8: Launcher pre-flight check rejects cloud model dispatch on `local_only` repos; host `nftables`/proxy blocks non-allowlisted destinations (verified in Red-Team Gate RT-2).
- v1.1: `test_egress.py` pins the exact `cage-cloud` domain set; the dispatcher's cloud-window hygiene check fails closed.
