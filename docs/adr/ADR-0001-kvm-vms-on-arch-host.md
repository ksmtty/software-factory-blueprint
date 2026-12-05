---
title: "ADR-0001: KVM Virtual Machines on Arch Linux Host"
adr_id: ADR-0001
source_decision: D1
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.0"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
supersedes: "Master Plan v3.1 ADR-01 Option A (Arch Linux + Isolated Docker + mandatory 20 GB tmpfs)"
related_adrs:
  - ADR-0011
  - ADR-0012
  - ADR-0013
---

# ADR-0001: KVM Virtual Machines on Arch Linux Host

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

The v3.1 master plan proposed running the autonomous Software Factory (GitLab CE, CI runners, and AI coding cages) directly inside Docker containers on the Arch Linux host (`primary-host`) alongside the live family stack (existing host services (photos, cloud storage, media)).

The v3.2 baseline adversarial review identified three structural blockers with that container-only design:
1. **Wrong trust boundary:** Autonomous agent workloads and CI pipelines would share the host Linux kernel with irreplaceable family photos and personal data.
2. **Unsupported GitLab Omnibus on Arch:** Official GitLab CE Omnibus packages target Debian/Ubuntu (`.deb`) and RHEL-family (`.rpm`), not Arch Linux.
3. **Nested sandbox breakage:** `agy --mode auto` uses Linux user/mount namespaces (bubblewrap-style), which Docker's default seccomp profile blocks unless weakened (`seccomp=unconfined`, `SYS_ADMIN`, or `--privileged`).

Preflight verification on `primary-host` confirmed `/dev/kvm` is present, 125 GB DDR4 RAM is available, and Arch Linux 7.3.6 runs without AppArmor/SELinux conflicts.

## 2. Decision

Adopt **KVM / `libvirt` virtual machines on the existing Arch Linux host** as the default isolation boundary for the Software Factory, **without wiping Arch Linux** or migrating to a bare-metal hypervisor such as Proxmox.

- Keep Arch Linux and the existing family Docker stack untouched on the host.
- Install `libvirt` and `qemu-base` on the host, resolving any Docker `FORWARD DROP` vs. `libvirt` clash with explicit `DOCKER-USER` / `libvirt` firewall rules.
- Run factory components inside dedicated VMs (`forge`, `cage`, `runner`) connected to an isolated `libvirt` network (`factory-net`) with fixed-max-size disk images so factory growth can never exhaust the host SSD partition.

## 3. Alternatives Considered

### Option A (`SUPERSEDED` — Master Plan v3.1 Default): Arch Linux + Isolated Docker Bridge
- **Rejected / Superseded:** Shares the host kernel between untrusted agent execution and family data, breaks nested `agy` sandboxing inside Docker, and lacks official GitLab Omnibus support on Arch.

### Option C: Wipe `primary-host` and Install Proxmox VE
- **Rejected:** Violates the hard constraint against wiping Arch Linux and disrupting live family services (existing host services (photos, cloud storage, media)).

## 4. Consequences & Trade-offs

- **Positive:**
  - Establishes a hardware-enforced kernel boundary between autonomous agents/CI and family services.
  - Allows running officially supported GitLab CE Omnibus on Debian 13 or Ubuntu LTS inside the `forge` VM.
  - Allows running `agy` natively with `enableTerminalSandbox: true` inside the `cage` VM and Docker/Testcontainers/BuildKit inside the `runner` VM without weakening host security.
  - Isolates GitLab from Arch rolling-release kernel/package updates.
- **Negative / Costs:**
  - Adds modest RAM and disk allocation overhead (~200 GB capped across 3 VMs out of 253 GB currently free on the 500 GB NVMe SSD).
  - Requires careful Docker + `libvirt` firewall coexistence (`DOCKER-USER`) and `factory.slice` CPU scheduling weights.

## 5. Verification / Enforcement

- Phase 1.1: Install `libvirt` + `qemu-base`, configure `factory-net` and `factory.slice`, verify existing family Docker containers remain healthy after firewall integration.
- Phase 1.9: Pass the 5-point Red-Team Gate inside the live `cage` VM before any unattended agent runs.
