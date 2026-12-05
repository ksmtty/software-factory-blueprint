---
title: "ADR-0011: Factory VM Placement on primary-host"
adr_id: ADR-0011
source_decision: D13
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.0"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
related_adrs:
  - ADR-0001
  - ADR-0012
  - ADR-0013
---

# ADR-0011: Factory VM Placement on `primary-host`

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

Preflight measurements on v3.2 baseline compared the two available Arch servers:
- **`primary-host`:** host CPU (6C/12T), **125 GB DDR4 RAM**, host GPU (12 GB VRAM, idle), 500 GB host NVMe SSD (**253 GB free**, 7% wear), `/dev/kvm` available. Hosts live services (photos, cloud storage, media) and the 4-drive USB MergerFS/SnapRAID pool.
- **`secondary-host`:** secondary CPU (4C/4T), 16 GB RAM (**14 GB already used**), no swap, integrated iGPU, single 1 TB HDD (72% full), serves Pi-hole DNS for the secondary household.

`secondary-host` lacks RAM, SSD capacity, and GPU headroom to host either the Software Factory or the family stack without upgrades.

## 2. Decision

Place the Software Factory **inside three KVM VMs on `primary-host`** for Phase 1 and the PoC, leaving **both the existing family stack and `secondary-host` completely untouched**:

1. **Three dedicated VMs on `factory-net` (inside `factory.slice`):**
   - **`forge` VM** (Debian 13 / Ubuntu LTS, 2–4 vCPU, ~16 GB RAM, **~100 GB** fixed max disk): pinned GitLab CE Omnibus, container/package registries, and the host-side git bundle broker.
   - **`cage` VM** (disposable, snapshot-resettable, ~4 vCPU, ~24 GB RAM, **~40 GB** fixed max disk): unprivileged `agent` user running native `agy` + sandbox + quota governor; zero GitLab credentials.
   - **`runner` VM** (**~60 GB** fixed max disk): `gitlab-runner` + Docker executor inside the VM for authoritative CI, BuildKit/Buildah, Testcontainers, and Playwright.
2. **Host-side shared services:** Keep the **host GPU on the host** (Ollama bound exclusively to the internal bridge; host ML & media transcoding unaffected). Add host `zram-generator` swap.
3. **Storage safety:** Fixed max VM disk sizes (~200 GB of 253 GB free) guarantee factory caches/builds can never fill the host SSD partition used by family apps. Factory data and caches MUST NEVER be placed on the 4-drive SMR USB SnapRAID pool.
4. **Deferred consolidation:** `secondary-host` remains untouched at the secondary household; server consolidation is deferred to Backlog `B10` (requires ≥32 GB RAM, an SSD, and repointing its router DNS first).

## 3. Alternatives Considered

### Move Family Stack to `secondary-host` and Dedicate `primary-host` to the Factory
- **Rejected:** `secondary-host` has only 2 GB free RAM, a 72%-full HDD, no GPU, and hosts live Pi-hole DNS for the secondary household.

### Buy a Separate Dedicated Factory Host Now
- **Rejected:** Violates `D6` (no hardware purchases before PoC passes).

## 4. Consequences & Trade-offs

- **Positive:**
  - $0 upfront hardware cost and zero disruption to live family services or secondary host's home network.
  - Protects the family SSD partition via fixed VM image caps and protects family CPU responsiveness via `factory.slice` lower `CPUWeight`.
- **Negative / Costs:**
  - Leaves ~53 GB headroom on the 500 GB SSD after allocating ~200 GB across the three VM images, requiring cleanup policies and disk-usage alerts from Day 1.

## 5. Verification / Enforcement

- Phase 1.1: Create `factory.slice`, `factory-net`, `zram-generator`, and fixed-size VM images; verify family containers and disk headroom remain healthy.
- Phase 1.5–1.8: Provision `forge`, `runner`, and `cage` VMs and verify `secondary-host` is untouched.
