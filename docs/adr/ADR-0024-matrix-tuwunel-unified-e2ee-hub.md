---
title: "ADR-0024: Unified Self-Hosted Matrix E2EE Hub (Tuwunel + Element X/Desktop)"
adr_id: ADR-0024
source_decision: D20
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.0"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
supersedes: "Signal (2nd phone # declined) and SimpleX Chat (no independent iOS multi-device sync)"
related_adrs:
  - ADR-0006
  - ADR-0009
  - ADR-0023
---

# ADR-0024: Unified Self-Hosted Matrix E2EE Hub (`Tuwunel` + `Element X` / Desktop)

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description. Resolves `decision_log.md` (`D20`).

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
2. **Target Unified Hub (once domain is configured in Backlog `B4`):**
   - **Homeserver:** **Tuwunel** (single lightweight Rust binary + embedded RocksDB, closed registration, federation disabled unless needed, behind NPM 443 at `matrix.<domain>`).
   - **Clients:** **Element X** on mobile device (native Simplified Sliding Sync, QR device linking, Secure Backup) + **Element Desktop / Web** on Linux desktop.
3. **Cryptographic Isolation via Separate Matrix Spaces (Mandatory):**
   - **`Personal` Space (`#notes`, `#lists`, `#scratchpad`):** E2EE enabled at room creation; **the AI/factory bot user is NEVER invited to these rooms**, guaranteeing personal notes are unreachable by agents or factory harnesses.
   - **`Factory` Space (`#ops-alerts`, `#approvals`, `#vuln-watch`):** E2EE rooms where the bot posts MR briefs, daily `vuln-watch` advisories (`ADR-0023`), thermal/quota alerts, and ticket/plan approval prompts.
4. **Strict Command & Merge Authority Boundary:**
   - Matrix bot commands are strictly limited to **`status / pause / resume / hold / kill` and ticket/plan approvals** (implemented as a fixed-command messenger—**zero shell/file tools**).
   - **Final `main` merges, deploys, and `cloud-approved` egress approvals remain in the GitLab UI with 2FA** (accessible from both desktop and mobile browser over Tailscale `forge.<tailnet>.ts.net`).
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
  - Requires the `~\$10/yr` domain + NPM 443 reverse proxy (`B4`), which is why `ntfy.sh` interim keeps Phase 1 unblocked.
  - Owner MUST store the Matrix Secure Backup Recovery Key safely (in the operator's password manager alongside an offline + `ADR-0008` backup) so wiped devices never lose encrypted notes history.

## 5. Verification / Enforcement

- Phase 1.3: Wire `ntfy.sh` interim across `thermal-governor`, `snapraid-sync.sh`, host monitoring, and `vuln-watch`.
- Post-`B4` domain activation: Deploy Tuwunel with closed registration, verify `/.well-known/matrix/client`, link Linux desktop Element + mobile phone Element X via QR + Secure Backup, verify bot account has **zero membership** in `Personal` Space, and run a test approval + `vuln-watch` Priority-5 alert in `Factory` Space.
