---
title: "ADR-0008: On-Site, Off-Device Pull/Append-Only Backups"
adr_id: ADR-0008
source_decision: "D8'"
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.2"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
supersedes: "D8 (Mandatory off-site backup / reciprocal swap with reference author)"
related_adrs:
  - ADR-0002
  - ADR-0006
  - ADR-0019
---

# ADR-0008: On-Site, Off-Device Pull/Append-Only Backups

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.
>
> **Scope Notice (`EC-032` / Backlog `B8`):** This ADR records the decided backup boundary and safety requirements. Full cross-host backup automation is tracked in Backlog `B8` and is not planned in detail yet; Phase 1.5 covers the immediate GitLab backup + scratch-VM restore test.

## 1. Context

The adversarial review (`N14`) flagged the lack of off-site backups and proposed a reciprocal encrypted `restic`/`borg` swap with external NAS over Tailscale (`D8`). In addition, `primary-host`'s primary SSD has no snapshots, SnapRAID is parity rather than a backup, and a compromised machine with push/delete access to its own backup target could destroy backups (ransomware/misconfiguration).

The owner clarified that `secondary-host` is not at the house yet and has very little free storage, so it is **not** a suitable backup target. Meanwhile, the owner's operator-workstation (~1.6 TB SSD free, kept mostly untouched for desktop workloads) and `primary-host` share the same house LAN (currently 1 GbE, planned 2.5 GbE unmanaged switch), and the owner selected **Option A** (`ADR-0019` v1.1): keep all 4 USB drives on `primary-host` while pulling deduplicated, tightly bounded backups of **irreplaceable Tier-1 data only** to the operator-workstation without letting snapshot history grow unbounded.

GitLab backups also exclude `gitlab-secrets.json` and `gitlab.rb` by default—losing them renders encrypted database columns unusable on restore.

## 2. Decision

Supersede `D8` and adopt **on-site, off-device, Option A pull-based deduplicated backups** strictly between the owner's two in-house machines (**`operator-workstation ↔ primary-host`**, excluding `secondary-host`):

1. **Risk acceptance:** No off-site backup is required at this time; the owner explicitly accepts residential fire/theft risk to avoid external cloud fees (`D6`) and cross-household operational coupling.
2. **Tier-1 irreplaceable scope only (Option A):** All 4 portable USB drives stay on `primary-host` in MergerFS + SnapRAID (`ADR-0019` v1.1). `operator-workstation` pulls encrypted backups **exclusively for Tier-1 irreplaceable datasets** (photos, cloud documents, encrypted media, GitLab backups + `gitlab-secrets.json` + `gitlab.rb`, homelab configs, and bootstrap mirrors for `~/repos/agent-configs` & `~/repos/software-factory`), **explicitly excluding replaceable replaceable media libraries**.
3. **Tamper-resistant pull transport:** Backup transport MUST be **pull-based** from the receiver (`operator-workstation` pulls from `primary-host`), so a compromised source host or agent has zero write/delete privileges on the backup repository.
4. **Chunk-level deduplication (diffs only) + strict retention pruning:** Use `restic` or `borg` **content-addressed chunk-level deduplication** so incremental snapshots store **diffs only** rather than full duplicate copies. Execute a **strict retention & prune policy** from the desktop pull receiver (e.g., `--keep-last 3` or `--keep-daily 7 --keep-weekly 2` + `prune`, replacing the oldest snapshot with the latest) so total repository size stays flat and bounded.
5. **Size cap monitoring & alerting (`UNKNOWN_REQUIRES_REVIEW` for exact GB cap):** Place the desktop backup repository inside a dedicated, **strictly size-capped directory** on the operator-workstation SSD. Measure repository disk usage after every pull/prune run, emit a `NotifierPort` warning at **80% of the configured GB cap**, and halt/alert before consuming unbudgeted desktop SSD space. *(Exact desktop GB cap to be finalized once `df -h /mnt/*` and Tier-1 irreplaceable dataset GB size are measured on `primary-host`.)*
6. **GitLab completeness & restore drills:** Nightly GitLab backups MUST include `gitlab-backup`, `gitlab-secrets.json`, and `gitlab.rb` stored off the SSD (`/mnt/pool/backups/gitlab` in Phase 1.5, plus cross-host copy to `operator-workstation` in Backlog `B8`). Restore a GitLab backup once into a scratch VM before Phase 1 exit, then run quarterly restore drills.

## 3. Alternatives Considered

### `D8` (`SUPERSEDED`): Mandatory Off-Site Backup (Cloud Object Storage or Reciprocal Swap with Reference author)
- **Superseded:** Paid cloud storage violates `D6` (zero subscriptions); reciprocal swap adds cross-household coordination the owner elected not to take on now while accepting fire risk.

### Include `secondary-host` in Backup Rotation (`SUPERSEDED` v1.0 → v1.1)
- **Superseded:** `secondary-host` is not at the house yet and lacks free disk capacity (~72% full 1 TB HDD).

### Option B (`ADR-0019` v1.1): Move `parity1` USB Drive to Linux desktop Desktop
- **Deferred / Not Selected:** Keeps 0 GB on desktop SSD, but sacrifices SnapRAID single-drive parity on `primary-host`; Option A preserves server parity while capping desktop SSD usage via Tier-1 filtering + deduplication + pruning.

### Push-Based Overwrite `rsync` With Full Delete Privileges
- **Rejected:** A ransomware event, buggy script, or compromised host can overwrite or wipe the destination backup immediately.

## 4. Consequences & Trade-offs

- **Positive:**
  - Protects Tier-1 irreplaceable data against SSD failure, accidental deletion, failed OS updates (`ADR-0002`), bootstrap circularity, and source-host ransomware via receiver-pulled `restic`/`borg` diffs.
  - Prevents unbounded desktop SSD bloat via chunk deduplication, strict `--keep-*` + `prune` replacement, exclusion of replaceable media libraries, and an 80% size-cap alert.
  - Zero subscription cost and fast LAN transfer (`1 GbE` now, `2.5 GbE` switch planned).
- **Negative / Costs:**
  - Does not protect against simultaneous whole-house catastrophic loss (fire/theft)—explicitly accepted by the owner.
  - Exact desktop SSD GB cap remains `UNKNOWN_REQUIRES_REVIEW` until Tier-1 dataset size is measured on `primary-host`.

## 5. Verification / Enforcement

- Phase 0.2: Mirror `~/repos/agent-configs` to `primary-host:/srv/git/agent-configs.git` and `~/repos/software-factory` to `primary-host:/srv/git/software-factory.git`.
- Phase 1.5: Nightly `gitlab-backup` + `gitlab-secrets.json` + `gitlab.rb` → `/mnt/pool/backups/gitlab` + verified restore into a scratch VM.
- Backlog `B8`: Measure Tier-1 irreplaceable GB size (`UNKNOWN_REQUIRES_REVIEW`), set desktop SSD GB cap, implement `operator-workstation ← primary-host` `restic`/`borg` pull + prune + 80% size-cap alert, and run quarterly restore drills.
