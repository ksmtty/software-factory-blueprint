---
title: "ADR-0016: Empirical Cellular IPv6 Exposure Verification Gate"
adr_id: ADR-0016
source_decision: D18
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.0"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
related_adrs:
  - ADR-0009
  - ADR-0017
---

# ADR-0016: Empirical Cellular IPv6 Exposure Verification Gate

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

Baseline preflight auditing on `primary-host` confirmed:
- The server holds a **public global IPv6 address** (`2001:db8::1`) on residential fiber ISP.
- Multiple legacy host services (container management UI `<ADMIN_PORT>`, proxy admin `<PROXY_ADMIN_PORT>`, object-store, monitoring UI, Ollama, and an unattributed listener `<UNKNOWN_PORT>`) must not bind to `0.0.0.0`/`[::]`.
- Inbound IPv6 filtering on the upstream router should never be assumed without empirical verification.

While IPv6 inbound connections are typically blocked by the upstream LAN router firewall, the assumption that "attackers would need root to exploit it" is rejected—any internet-reachable port on a global IPv6 address is directly exposed if the router allows inbound IPv6 traffic, and container management UIs are root-equivalent Docker control planes.

## 2. Decision

Make a **2-minute empirical cellular IPv6 exposure test** a mandatory **Phase 0.5 exit gate** before proceeding to Phase 1:

1. From the owner's mobile device on **cellular data with Wi-Fi OFF**, attempt to open:
   `http://[2001:db8::1]:<ADMIN_PORT>`
2. **Expected result:** Connection times out / fails to load.
3. **Mandatory escalation rule:** If the page loads or responds, treat it as an immediate high-severity exposure incident and lock down host firewall / IPv6 bindings the **same day** before continuing any factory work.

## 3. Alternatives Considered

### Assume Router Blocks Inbound IPv6 Without Testing
- **Rejected:** Violates adversarial verification ("every claim treated as false until proven"); testing takes ~2 minutes and avoids catastrophic root-equivalent internet exposure.

## 4. Consequences & Trade-offs

- **Positive:**
  - Empirically closes a major blind spot in 2 minutes at $0 cost.
  - Feeds directly into Backlog `B7` (binding legacy admin UIs off `0.0.0.0`/`[::]` and identifying `<UNKNOWN_PORT>`).
- **Negative / Costs:**
  - None (2 minutes of operator effort).

## 5. Verification / Enforcement

- Phase 0.5 exit gate: Test executed on cellular (Wi-Fi off) and result logged before starting Phase 1.
