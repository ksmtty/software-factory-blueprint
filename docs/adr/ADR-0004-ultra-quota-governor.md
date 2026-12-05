---
title: "ADR-0004: Antigravity Ultra Quota Governor"
adr_id: ADR-0004
source_decision: D4
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.2"
authoritative: true
approved_date: 2026-01-02
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-02
related_adrs:
  - ADR-0006
  - ADR-0010
  - ADR-0013
  - ADR-0020
---

# ADR-0004: Antigravity Ultra Quota Governor

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-02 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

The autonomous Software Factory uses the owner's personal Antigravity Ultra subscription (`D6` prohibits separate paid API subscriptions). Because unattended factory loops share the exact same quota pool as interactive desktop sessions on Linux desktop, a runaway loop or heavy overnight batch could exhaust weekly quota and lock the owner out of interactive work—or risk consumer fair-use limits.

In addition, Antigravity Ultra separates quota across **both providers (Gemini and Claude)**—where Claude has a significantly tighter quota budget than Gemini—and across **two rolling windows (5-hour short-term and weekly)**. Exhausting a 5-hour window temporarily is acceptable for autonomous work, whereas exhausting the weekly budget requires a protective floor unless the owner explicitly overrides it.

## 2. Decision

Wrap every cloud-enabled factory job in a mandatory **Quota Governor** tracking **both Gemini and Claude** across **both 5-hour and weekly usage windows**, governed by **"the desktop always wins"**:

1. **Dual-provider, dual-window tracking:** Track remaining quota separately for **Gemini** and **Claude** across both the **5-hour (short-term)** window and the **weekly** window.
2. **5-hour / short-term limit (exhaustion allowed):** Automated jobs are allowed to consume the 5-hour short-term window down to `0%`. When a provider's 5-hour limit is exhausted, the job pauses cleanly (or falls back to an eligible tier/local model) and waits for the 5-hour reset without triggering a weekly fault.
3. **Weekly limit — pre-flight refusal & mid-job stop (`≤ 10%`):**
   - **Pre-flight refusal:** Refuse to start any cloud job for a provider whose **weekly** remaining quota is **≤ 10%** (unless an explicit owner override is present).
   - **Mid-job polling (~every 2 minutes):** If the active provider's **weekly** remaining quota drops to **≤ 10%** (without an explicit owner override):
     - Send `SIGTERM` to the agent process.
     - Preserve the local branch/commits and flush the compressed transcript to `/srv/factory/transcripts`.
     - Apply the `blocked::quota` label to the GitLab issue.
     - Notify the owner's phone with the **provider, window (`weekly`), reason, remaining %, and reset time**.
4. **Explicit owner override:** The owner (`repo-owner`) may explicitly approve continuing automated work below the **10% weekly** threshold (e.g., via an explicit `quota-override` approval label or operator command); without that explicit override, the 10% weekly stop remains strictly enforced.
5. **Hysteresis:** Once stopped on the weekly threshold, do not automatically resume cloud jobs for that provider until weekly remaining quota recovers **above 30%** (or the owner grants an explicit override).
6. **Hard caps & kill switch:** Enforce a **daily job cap** (protecting consumer fair-use limits) and honor an immediate operator kill switch at `/srv/factory/STOP`.
7. **Quota signal (VERIFIED via `agy 1.5.23`):** Use **`agy usage --json`** as the primary, authoritative quota probe, parsing `command.data.groups[].buckets[]` for exact `remaining_fraction` and ISO-8601 `reset_time` across all 4 buckets:
   - `gemini-weekly` (`window: "weekly"`) and `gemini-5h` (`window: "5h"`)
   - `3p-weekly` (`window: "weekly"`, Claude) and `3p-5h` (`window: "5h"`, Claude)
   - No `stream-json` token-budget estimator is required; retain simple HTTP `429` error handling only as a defensive backstop if the CLI probe transiently fails.

## 3. Alternatives Considered

### Uncapped Headless Automation Relying on Provider Errors
- **Rejected:** Exhausts interactive desktop weekly quota silently and risks fair-use rate limiting on a consumer Ultra account.

### Hard 10% Stop on the 5-Hour Window Without Owner Override on Weekly
- **Superseded (v1.0 → v1.1):** Overly conservative for short-term 5-hour windows (which reset quickly) and lacked an explicit owner override for urgent work below 10% weekly.

### Dedicated Paid API Keys for Factory Agents
- **Rejected:** Violates `D6` (zero new recurring subscriptions; change proposals for paid tools remain allowed per `ADR-0006` v1.1).

## 4. Consequences & Trade-offs

- **Positive:**
  - Lets automated batches make full use of 5-hour bursts while still protecting at least 10% weekly interactive headroom (with explicit owner override when needed) and conserving scarce Claude quota (`ADR-0020`).
  - Prevents lost work on mid-run quota stops by preserving branch state and transcripts.
- **Negative / Costs:**
  - Relies on the `agy usage --json` JSON schema remaining stable across `agy` updates (mitigated by `ADR-0023` v1.2 `agy` changelog monitoring + defensive HTTP `429` backstop).

## 5. Verification / Enforcement

- Phase 0.1 (**DONE**): Live `agy usage --json` (`1.5.23`) schema captured in `docs/research/agy-capabilities.md` confirming exact `remaining_fraction` and `reset_time` across `gemini-weekly`, `gemini-5h`, `3p-weekly`, and `3p-5h`.
- Phase 1.9 (Red-Team Gate RT-5): Temporarily set the weekly stop threshold to 99% and verify the running job terminates cleanly, preserves its branch/transcript, labels `blocked::quota`, and notifies the owner's phone; also verify explicit owner override allows continuation and 5h exhaustion pauses cleanly without aborting weekly state.
