---
title: "ADR-0024: Unified Self-Hosted Matrix E2EE Hub (Tuwunel + Element X/Desktop)"
adr_id: ADR-0024
source_decision: D20
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.3"
authoritative: true
approved_date: 2026-01-01
updated_date: 2026-12-23
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
supersedes: "Signal (2nd phone # declined) and SimpleX Chat (no independent iOS multi-device sync)"
related_adrs:
  - ADR-0006
  - ADR-0009
  - ADR-0023
---

# ADR-0024: Unified Self-Hosted Matrix E2EE Hub (`Tuwunel` + `Element X` / Desktop)

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01; v1.1 revision (`tailscale serve` + `/previews/`), v1.2 (`#pm-chat` local-Ollama PM Lead front-desk, reaction approvals, owner-review hash ledger, and cheap plan-review gate), and v1.3 (uncapped default grilling, `privacy_recommendation`, `🔒`/`🛡️`/`🧹` reactions, thermal-recovery notifications, and MSC2677 unencrypted `m.reaction` handling) approved (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description. Resolves `decision_log.md` (`D20`).

## 1. Context

Resolving `D20` required balancing five constraints:
1. **No second phone number:** Owner declined acquiring a dedicated phone number, ruling out **Signal**.
2. **True independent multi-device E2EE sync (operator-workstation + mobile device):** **SimpleX Chat** requires pairing desktop to an active, open iOS app (iOS suspends background links), making it unsuitable for seamless multi-device notes and approvals.
3. **Private personal notes replacing Discord self-DMs:** Owner wants synced notes/lists across desktop and phone without Discord—or any AI agent—having access to personal notes.
4. **Desktop-first factory control + phone approvals:** Manage issues/MRs/code primarily from desktop, while approving tickets/plans and receiving urgent alerts from phone.
5. **Phase 1 velocity (`EC-032`):** Phase 1 must not be blocked waiting on buying a domain (`B4`).

## 2. Decision

Adopt **`NotifierPort`** with a **two-stage rollout** culminating in a self-hosted **Matrix (`Tuwunel` + `Element X` / `Element Desktop`)** unified E2EE hub:

1. **Phase 1 Day-1 Interim (`ntfy.sh`):** Use `ntfy.sh` with a long random topic carrying **non-sensitive status text only** for Day-1 ops, thermal, quota, SnapRAID, and `vuln-watch` alerts so Phase 1 stays on schedule without waiting for a domain.
2. **Target Unified Hub ($0, zero domain required via Tailscale Serve):**
   - **Homeserver:** **Tuwunel** (single lightweight Rust binary + embedded RocksDB, closed registration, federation disabled) exposed via **`tailscale serve`** at `https://primary-host.<tailnet>.ts.net` (free Let's Encrypt TLS certificate from Tailscale, zero public inbound ports, accessible only to owner admin devices per `ADR-0015`). Outbound HTTPS to `matrix.org:443` enables Element X iOS APNs wake-up notifications while message fetch and decryption remain strictly over Tailscale.
   - **HTML/Markdown Previews:** A read-only `/previews/` static route behind `tailscale serve` serves full interactive HTML reports and Markdown artifacts over Tailscale so the bot posts an E2EE Markdown summary plus a 1-tap preview link for the mobile browser.
   - **Clients:** **Element X** on mobile device (native Simplified Sliding Sync, QR device linking, Secure Backup) + **Element Desktop / Web** on Linux desktop.
   - **Optional later (`B4`):** A custom domain (`matrix.<domain>` behind NPM 443) remains optional only if federation or custom `@user:domain` handles are ever desired.
3. **Cryptographic Isolation via Separate Matrix Spaces (Mandatory):**
   - **`Personal` Space (`#notes`, `#lists`, `#scratchpad`):** E2EE enabled at room creation; **the AI/factory bot user is NEVER invited to these rooms**, guaranteeing personal notes are unreachable by agents or factory harnesses.
   - **`Factory` Space (`#ops-alerts`, `#approvals`, `#vuln-watch`, `#pm-chat`):** E2EE rooms where the bot posts MR briefs, daily `vuln-watch` advisories (`ADR-0023`), thermal/quota alerts, inline grilling questions, and ticket/plan approval prompts. **`#pm-chat`** is the dedicated local-Ollama PM Lead front-desk room (100% offline, `$0`, skipped when thermal `HOLD` is active) for conversational status queries, issue drafting, and critiquing splits.
4. **Strict Command, Approval & Merge Authority Boundary (`v1.3`):**
   - Ops commands (`status / pause / resume / hold / kill`) remain 100% deterministic with zero LLM dependency. The bot posts a one-shot active-status notice to `#ops-alerts` and `#pm-chat` whenever thermal `HOLD` clears.
   - **Default uncapped grilling & 1-tap UX:** `#pm-chat` grills by default with no upper question cap (recommended defaults attached) before drafting. Draft cards include a `privacy_recommendation` and pre-seed `✅` (create), `❌` (discard), `🔒` (toggle `local-dev-only`), `🛡️` (toggle `local-review-only`), and `🧹` (clear rolling bucket-isolated memory) reactions; `local_only` repos omit `🔒`/`🛡️`. Per Matrix spec MSC2677, `m.reaction` events arrive unencrypted inside E2EE rooms and are accepted only for allowlisted rooms/senders on closed loopback Tuwunel for `create_issue`/`apply_triage` (all text commands and swipe-replies `triage_answer`/`triage_revise` strictly require decrypted, verified, pinned E2EE devices).
   - **Zero write tools in freeform chat & zero GitLab token in the bot user:** The Matrix bot has zero shell/file tools and cannot read the forge API token; it writes validated intents to a host action spool executed by a privileged host worker.
   - **Strict per-repo `local_only` isolation:** Conversation context, drafts, and read-only issue caches are isolated per `repo_name` / `data_class`; `local_only` context is never injected into cloud-capable prompts or child tickets. Outbound cloud prompts are secret-scanned before cloud egress opens.
   - **Deterministic owner-review gate (`issue_sha256`):** Every write job verifies that the live issue matches either (a) a root-owned `/srv/factory/state/owner-approvals.json` (`0600`) record from a pinned Element X device with exact `issue_sha256` match, or (b) a human maintainer `owner-reviewed` GitLab label added at or after the issue's `updated_at`. Any edit invalidates prior approval.
   - **Cheap adversarial plan-review gate:** Triage splits proposing `> 2` child issues or merges combining `> 3` issues automatically trigger a fresh-session `plan_review` (lightweight cloud model for cloud-approved repos; local model for `local_only`) fed the initial prompt, grilling answers, and proposed JSON before applying changes.
   - **Final `main` merges, deploys, and `cloud-approved` egress approvals remain strictly in the GitLab UI with 2FA** (accessible from both desktop and mobile browser over Tailscale `forge.<tailnet>.ts.net`).
5. **Hermes Multi-Device Context (Phase 2+, `EC-032`):**
   - Hermes (`v0.23.x` / Hermes Desktop Multi-Gateway via Tailscale) may be evaluated in Phase 2+ as an optional server-side gateway into Matrix, strictly bound by the zero-shell-tools rule and excluded from the `Personal` Space.

## 3. Alternatives Considered

### Signal Bot (`REJECTED`)
- **Rejected:** Requires a dedicated second phone number (`D20` constraint violated).

### SimpleX Chat (`DEPRIORITIZED`)
- **Rejected as primary hub:** Lacks independent cloud/server-synced multi-device state; desktop relies on a live link to an open iOS app.

### Self-Hosted `ntfy` + `upstream-base-url` Only
- **Kept as optional ops-ping companion:** Excellent for one-way urgent push buttons with blind `poll_request` wake-ups, but lacks synced multi-device E2EE notes rooms.

### Delta Chat (Autocrypt / Chatmail)
- **Kept as fallback:** True E2EE without a phone number, but Matrix Spaces + Element X provide cleaner room/notes organization and native Hermes/bot SDK alignment.

## 4. Consequences & Trade-offs

- **Positive:**
  - Eliminates Discord from personal notes while giving instant desktop + mobile phone E2EE sync for both notes and factory approvals.
  - Cryptographically isolates personal notes from the AI bot at the room-membership level.
  - Single Rust binary (`Tuwunel`) keeps RAM/upkeep low without Python/Postgres/Redis overhead.
- **Negative / Costs:**
  - Requires Tailscale active on the operator's mobile device (split-tunnel default, Exit Node `None`) to fetch messages and open `/previews/` HTML reports; iOS push wake-up requires outbound HTTPS to `matrix.org:443`.
  - Matrix server name ties to `*.ts.net` unless migrated to a custom domain (`B4`) later.
  - Owner MUST store the Matrix Secure Backup Recovery Key safely (in the operator's password manager alongside an offline + `ADR-0008` backup) so wiped devices never lose encrypted notes history.

## 5. Verification / Enforcement

- Phase 1.3: Wire `ntfy.sh` interim across `thermal-governor`, `snapraid-sync.sh`, host monitoring, and `vuln-watch`.
- Post-Phase 1 dispatcher activation: Deploy Tuwunel with closed registration and federation disabled via `tailscale serve` on `primary-host.<tailnet>.ts.net`, verify `/previews/` HTML preview access is owner-only over Tailscale, link Linux desktop Element + mobile phone Element X via QR + Secure Backup, verify bot account has **zero membership** in `Personal` Space, and run a test approval + `vuln-watch` Priority-5 alert in `Factory` Space.
