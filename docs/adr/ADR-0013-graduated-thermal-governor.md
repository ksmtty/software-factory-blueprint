---
title: "ADR-0013: Graduated CPU Thermal Governor (factory.slice)"
adr_id: ADR-0013
source_decision: D15
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.0"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
supersedes: "Single-sample >90 C thermal_watchdog.sh hard shutdown as primary control"
related_adrs:
  - ADR-0001
  - ADR-0011
  - ADR-0012
---

# ADR-0013: Graduated CPU Thermal Governor (`factory.slice`)

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

Preflight diagnostics on `primary-host` (CPU 5 host CPU, `cpu-temp-sensor` `Tctl`) revealed that historical "unsafe shutdowns" were caused by thermal events rather than power loss (a UPS is already present). While thermal averages sit in the 60s °C after repasting—and a replacement CPU cooler is installed later—the existing single-sample `thermal_watchdog.sh` risks abruptly shutting down the entire server (including family databases, Postgres, and SnapRAID parity writes) on transient CPU `Tctl` boost spikes once CI builds and VMs add sustained CPU load.

## 2. Decision

Adopt the built, dry-run-tested **`thermal-governor` daemon** (`scripts/thermal-governor`, `thermal-governor.service`, `/etc/thermal-governor.conf`) as a first-class factory safety component targeting systemd **`factory.slice`** (and interruptible containers via `THROTTLE_CONTAINERS` pre-factory):

| Level | Trigger (`cpu-temp-sensor` `Tctl`, 1 s sample) | Action |
|---|---|---|
| **L0 NORMAL** | Restore: 60 s avg **< 75 °C** (and current < 85 °C) for 60 s | Step down one level at a time (hysteresis); remove `HOLD` at L0 |
| **L1 REDUCE** | 60 s rolling avg **≥ 80 °C** | Cap `factory.slice` `CPUQuota=600%` (6 of 12 threads), write `/run/thermal-governor/HOLD` (launcher refuses new jobs), notify phone |
| **L2 CUT** | **≥ 85 °C** for **2 consecutive seconds** (debounced) | Immediate `CPUQuota=100%` (1 core), maintain `HOLD`, notify phone |
| **L3 FREEZE** | **≥ 88 °C** for **3 consecutive seconds** | `systemctl freeze factory.slice` (halts factory heat generation), notify phone |
| **SHUTDOWN** | **≥ 90 °C** sustained for **20 s** *while already frozen (L3)* | Heat source is outside factory → thaw units cleanly & `systemctl poweroff` + critical alert |
| **EMERGENCY** | **≥ 95 °C** for **3 s** at any level (host CPU max op temp) | Thaw units cleanly & immediate `systemctl poweroff` + critical alert |

- **Launcher integration:** The factory job launcher MUST check `/run/thermal-governor/HOLD` before starting any new job.
- **Clean exit safety:** On daemon stop/restart/crash, `trap cleanup` always thaws and removes runtime CPU caps.
- **Post-upgrade retention:** When the new CPU cooler is installed later, keep `thermal-governor` active as a permanent safety net (thresholds may be relaxed later if warranted).
- **Legacy watchdog retirement:** Once `thermal-governor` passes its sanity/burn-in checks, **disable and retire the old single-sample `thermal_watchdog.sh` completely** (keeping a single-sample script at 94–95 °C would risk preempting `thermal-governor`'s 2 s / 3 s CPU `Tctl` debouncing). `thermal-governor.service` enforces `Restart=always` (`RestartSec=2`, `Nice=-10`), and CPU hardware `PROCHOT`/`THERMTRIP` serves as the final silicon backstop.

## 3. Alternatives Considered

### Keep Single-Sample `thermal_watchdog.sh` (>90 °C Immediate Poweroff) (`SUPERSEDED`)
- **Superseded:** Vulnerable to CPU `Tctl` secondary operatorentary spikes, causes unnecessary hard/unplanned shutdowns of family services, and cannot selectively throttle factory workloads.

### Wait Until the Upgraded Cooler Arrives Before Running Any Thermal Control
- **Rejected:** Leaves `primary-host` unprotected during Phase 0/1 setup and removes defense-in-depth against fan failure or dust accumulation later.

## 4. Consequences & Trade-offs

- **Positive:**
  - Protects family services from abrupt shutdowns by throttling/freezing `factory.slice` first.
  - Already implemented and dry-run tested; deployable in Phase 0.5 at $0 cost.
  - Compatible with both VMs and bare-metal units (`ADR-0012`).
- **Negative / Costs:**
  - Removing the legacy single-sample script leaves `thermal-governor.service` (`Restart=always`) plus CPU silicon `PROCHOT`/`THERMTRIP` as the sole software/hardware layers, so completing the Phase 0.5 `DRY_RUN=1` sanity check and Phase 1.2 `stress-ng` step-down test is mandatory.

## 5. Verification / Enforcement

- Phase 0.5: Install binary, `.conf`, and `.service`; run `DRY_RUN=1 MAX_RUNTIME_SECS=30 /usr/local/bin/thermal-governor`; enable service and verify `journalctl -u thermal-governor`; disable and retire legacy `thermal_watchdog.sh` timer/cron.
- Phase 1.2: Verify live step-down via `systemd-run --slice=factory.slice stress-ng --cpu 12 --timeout 180` and confirm launcher obeys `/run/thermal-governor/HOLD`.
