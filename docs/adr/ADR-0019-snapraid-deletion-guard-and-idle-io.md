---
title: "ADR-0019: SnapRAID v2 Mass-Deletion Guard & Idle-Priority I/O"
adr_id: ADR-0019
source_decision: D22
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.1"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
supersedes: "Unguarded plain snapraid sync script"
related_adrs:
  - ADR-0008
  - ADR-0011
---

# ADR-0019: SnapRAID v2 Mass-Deletion Guard & Idle-Priority I/O

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

`primary-host` stores cold media and backups across **4 portable external USB drives (likely SMR)** pooled via MergerFS and protected by SnapRAID (`/mnt/parity1`, `/mnt/disk1`, `/mnt/disk2`, `/mnt/disk3`). The owner plans for roughly **+3 TB of additional storage growth** on `primary-host` while keeping the operator-workstation SSD (~1.6 TB free) mostly untouched and spending `$0` on new drives (`ADR-0006`).

Running an unguarded `snapraid sync` carries a critical failure mode: if a USB drive disconnects (leaving an empty mountpoint), or if a script error / ransomware mass-deletes files, a plain `snapraid sync` faithfully updates parity to match the loss—permanently destroying the ability to recover the missing files. Additionally, full-priority sync/scrub I/O over USB can degrade live host media/photo services responsiveness, and silent failures previously produced no alerts.

## 2. Decision

Adopt **Option A** (keep all 4 USB drives on `primary-host` in MergerFS + SnapRAID, paired with `ADR-0008` v1.2 deduplicated, retention-pruned Tier-1 pull backups to the operator-workstation) and deploy **`scripts/snapraid-sync.sh` v2** (`D22`, Phase 0.5 / Backlog `B14`) with four mandatory safeguards:

1. **Mount & non-empty verification:** Before running `snapraid touch` or `diff`, verify every required mountpoint (`/mnt/parity1`, `/mnt/disk1`, `/mnt/disk2`, `/mnt/disk3`) is actively mounted **and non-empty**. Abort and alert if any check fails.
2. **Mass-deletion guard:** Parse `snapraid diff` output before syncing. If removed files exceed **`MAX_REMOVED=100`** (configurable), **abort with exit code `3`** and send a priority-5 alert unless explicitly overridden after human inspection via `FORCE=1 ./snapraid-sync.sh`.
3. **Idle-priority I/O:** Execute `snapraid sync` and `snapraid scrub -p 8 -o 10` under `nice -n 19 ionice -c3` so live family media (host media/photo services) stays responsive.
4. **Health check & alerting:** Run `snapraid status` after scrub, log to `journalctl -t snapraid-sync`, and emit alerts via `NTFY_URL` (non-sensitive summary counts/errors only; transitions to `NotifierPort` once finalized).

Note: SnapRAID remains a parity layer for static cold data—**not a backup** (`ADR-0008`) and **never a target for churning factory/Docker/cache workloads** (`ADR-0011`). Confirm `df -h /mnt/*` on `primary-host` (`UNKNOWN_REQUIRES_REVIEW`) to verify ≥ 3 TB free pool headroom for planned growth.

## 3. Alternatives Considered

### Keep Plain `snapraid sync` (`SUPERSEDED`)
- **Superseded:** Silently encodes USB drive drops or accidental mass deletions into parity, causing irreversible data loss.

### Option B: Move `parity1` USB Drive to Linux desktop Desktop as a Dedicated Pull-Backup Target (`REJECTED FOR NOW`)
- **Rejected:** Uses 0 GB on desktop SSD, but eliminates single-drive SnapRAID parity protection for server media. Option A preserves server capacity + parity while bounding desktop SSD usage (`ADR-0008` v1.2).

### Option C: Convert the 4 USB SMR Drives to ZFS / Btrfs RAID / `mreference authorm` (`REJECTED`)
- **Rejected:** High risk of USB SMR resilver stalls or array corruption on USB disconnects, plus lower usable capacity across mismatched drive sizes.

### Buy New Non-SMR SATA/SAS Drives Immediately (`REJECTED`)
- **Rejected:** Violates `D6` (no hardware purchases before PoC passes).

## 4. Consequences & Trade-offs

- **Positive:**
  - Keeps maximum server pool capacity (+3 TB planned growth) and SnapRAID single-drive media parity at `$0` hardware cost.
  - Eliminates the single most dangerous SnapRAID operational failure mode (parity overwrite after USB drop or mass deletion).
  - Keeps host media/photo services responsive during scrubs and provides Day-1 visibility into parity health.
  - Script is already written and ready to test manually in Phase 0.5.
- **Negative / Costs:**
  - Legitimate bulk deletions (>100 files) require deliberate manual confirmation (`FORCE=1 ./snapraid-sync.sh`).
  - `df -h /mnt/*` headroom check (`UNKNOWN_REQUIRES_REVIEW`) must be verified on `primary-host` to confirm ≥ 3 TB free space.

## 5. Verification / Enforcement

- **Phase 0.2:** Version-control `snapraid-sync.sh` v2 under `~/repos/software-factory/infra/scripts/` (`ADR-0012`).
- **Phase 0.5 (MANDATORY) / Backlog `B14`:** Verify `df -h /mnt/*` headroom, install `scripts/snapraid-sync.sh` v2, run it once manually, wire `NTFY_URL` (non-sensitive text only; transitions to Matrix `NotifierPort` under `ADR-0024`), confirm `journalctl -t snapraid-sync` and phone notification output, and schedule it in place of the legacy sync command.
