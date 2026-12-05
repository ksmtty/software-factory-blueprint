---
title: "ADR-0017: Retire Unused Legacy Container Web UI & Audit Host Containers/Services"
adr_id: ADR-0017
source_decision: D19
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.1"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
related_adrs:
  - ADR-0006
  - ADR-0009
  - ADR-0016
---

# ADR-0017: Retire Unused Legacy Container Web UI & Audit Host Containers/Services

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

Preflight inspection showed **legacy container web UI** running on `primary-host` listening on `0.0.0.0`/`[::]:<legacy-ui-port>` with direct access to `/var/run/docker.sock`. Because Docker socket access grants effective host root privileges, legacy container web UI is a **root-equivalent web UI** listening on a semi-trusted LAN (and potentially global IPv6 prior to `ADR-0016` verification).

The owner confirmed that legacy container web UI—and **most of the other running Docker containers and host services on `primary-host`**—are no longer actively used, and suspects stale items such as stale application backups are consuming substantial space on the 500 GB NVMe SSD.

## 2. Decision

**Shut down and retire legacy container web UI immediately in Phase 0.5, and perform a full audit of all running Docker containers and host services on `primary-host`** (`D19`, Phase 0.5 / Backlog `B7`):

1. **Retire legacy container web UI immediately:** Run `docker compose down` from legacy container web UI's stack directory; do not replace legacy container web UI with another web-based Docker socket UI. Manage active Compose stacks declaratively in git (Backlog `B2`).
2. **Container & host service audit:** Inventory every running Docker container (`docker ps -a`), Compose stack, listening port (`ss -tlnp`, including unknown listeners such as `*:<unmapped-port>`), and enabled systemd service on `primary-host`.
3. **Prune unused workloads & stale backups:** With owner sign-off, stop/disable unused containers and services—keeping the active family stack (`photos`, `cloud-storage`, `media`) healthy—and clean up stale artifacts (e.g., stale application backups) to reclaim both attack surface and NVMe SSD capacity (`ADR-0006` v1.1).

## 3. Alternatives Considered

### Keep legacy container web UI and Unused Containers Running Behind a Reverse Proxy
- **Rejected:** Maintaining unused root-equivalent control planes and idle containers adds `0.0.0.0` attack surface, CVE exposure (`ADR-0023`), RAM/CPU overhead, and SSD bloat with zero operational value.

## 4. Consequences & Trade-offs

- **Positive:**
  - Immediately eliminates a root-equivalent `/var/run/docker.sock` web listener on `<legacy-ui-port>`.
  - Shrinks the active container/port footprint and reclaims NVMe SSD headroom at `$0`.
  - Zero disruption to active family services—managed Compose stacks continue running independently.
- **Negative / Costs:**
  - Requires ~15 minutes of owner review during Phase 0.5/B7 to confirm which legacy containers/services and old backups are safe to retire.

## 5. Verification / Enforcement

- Phase 0.5: Execute `docker compose down` in legacy container web UI's stack folder; verify the legacy container UI port is no longer listening via `ss -tlnp`; export `docker ps -a` + `ss -tlnp` + `systemctl list-units --type=service --state=running` + SSD usage breakdown for owner-approved cleanup; confirm family stacks remain healthy.
