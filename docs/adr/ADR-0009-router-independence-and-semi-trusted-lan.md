---
title: "ADR-0009: Router Independence (upstream LAN router) & Semi-Trusted LAN"
adr_id: ADR-0009
source_decision: D10
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.0"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
related_adrs:
  - ADR-0012
  - ADR-0015
  - ADR-0016
---

# ADR-0009: Router Independence (upstream LAN router) & Semi-Trusted LAN

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

Today's LAN services rely on NPM and router DNS hostnames (`D9`), where the home router is the **shared upstream LAN router**, which will leave within a year. Building factory networking, DNS, VLAN segmentation, or firewall rules on top of the upstream router would create an avoidable migration outage and place factory security under someone else's router lifecycle.

Additionally, the shared household LAN is **semi-trusted** (other residents/devices share the LAN), while preflight revealed ~20 services currently listening on `0.0.0.0`/`[::]` and an active server Wi-Fi interface (`198.51.100.x`).

## 2. Decision

Enforce **zero architectural dependency on the upstream LAN router** and treat the **local LAN as semi-trusted**:

1. **Zero upstream LAN router coupling:** Do not depend on upstream LAN router DNS records, custom VLANs, port-forwarding topologies, or router firewall rules for any Software Factory component (Portability Contract #8, `ADR-0012`).
2. **Host-enforced isolation:** Isolate factory VMs on a host-local `libvirt` network (`factory-net`) with **no LAN access**, enforced by host `nftables` + allowlist proxy.
3. **No `0.0.0.0` factory binds:** Every new factory service (including `forge` UI, broker, and host Ollama for VMs) MUST bind strictly to a named interface (Tailscale or internal bridge), never `0.0.0.0`.
4. **Portable naming:** Address factory services via **Tailscale MagicDNS** now (`forge.<tailnet>.ts.net`), migrating cleanly to a personal domain + DNS-01 wildcard cert + Pi-hole local DNS later (Backlog `B4`).

## 3. Alternatives Considered

### Use upstream LAN router VLANs, Custom DNS & Firewall Policies for Factory Isolation
- **Rejected:** Breaks when the shared router leaves and violates the portability contract (`ADR-0012`).

### Trust the Household LAN and Expose Factory Ports on `0.0.0.0`
- **Rejected:** Exposes GitLab, Ollama (which lacks built-in authentication), and agent interfaces to every device on a semi-trusted shared network.

## 4. Consequences & Trade-offs

- **Positive:**
  - Moving networks or replacing the router causes zero factory downtime or reconfiguration.
  - Protects factory services and Ollama from lateral movement on the household LAN.
- **Negative / Costs:**
  - Requires Tailscale ACL discipline (`ADR-0015`) and eventual cleanup of existing host `0.0.0.0` listeners (Backlog `B7`).

## 5. Verification / Enforcement

- Phase 1.1 / 1.5: Verify `factory-net` blocks LAN reachability, `forge` binds exclusively to Tailscale (`tag:forge`), and Ollama binds exclusively to the host-only bridge.
- Backlog `B4` / `B7`: Audit/rebind legacy `0.0.0.0` admin UIs and move local DNS to Pi-hole when the upstream LAN router leaves.
