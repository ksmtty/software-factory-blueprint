# Personal SDLC Software Factory — Public Architecture Blueprint

A sanitized, shareable architectural blueprint and ADR pack for a hardened, single-operator, self-hosted SDLC Software Factory running on KVM virtual machines with mechanical CI/CD gates, local/cloud model tiering, and human-in-the-loop merge control.

> **Privacy Notice:** Hostnames, IP addresses, service names, hardware SKUs, and personal repository names have been replaced with generic placeholders (`primary-host`, `secondary-host`, `operator-workstation`, `pilot-app-backend`, `pilot-app-frontend`, `flagship-app`, `2001:db8::1`).

## Core Architecture Highlights

- **Two-Repo Split ([ADR-0025](./docs/adr/ADR-0025-two-repo-split-agent-configs-and-software-factory.md)):** Universal agent practices (`AGENTS.md`, `.agents/{rules,skills,hooks.json}`, governance docs) live in a separate `agent-configs` repository cloned read-only into `~/.local/share/agent-configs-ro` and mounted `:ro` into coding cages. Infrastructure, ADRs, and research stay isolated in `software-factory` (`data_class: local_only`).
- **KVM Kernel Isolation ([ADR-0001](./docs/adr/ADR-0001-kvm-vms-on-arch-host.md), [ADR-0011](./docs/adr/ADR-0011-factory-vm-placement-on-primary-host.md), [ADR-0012](./docs/adr/ADR-0012-iac-portability-and-permanent-cage-wall.md)):** Three dedicated VMs (`forge` for GitLab CE, `cage` for native agent execution, `runner` for CI) on an isolated `libvirt` bridge (`factory-net`) under systemd `factory.slice`, keeping `cage` and `runner` permanently inside VMs/microVMs.
- **Zero-Credentials Git Bundle Broker ([ADR-0003](./docs/adr/ADR-0003-per-repo-cloud-egress-classification.md), [ADR-0010](./docs/adr/ADR-0010-agy-privacy-and-telemetry-controls.md)):** Autonomous coding cages hold zero GitLab credentials or SSH keys. A host-side broker exchanges git bundles (`inbox/` → `outbox/`), runs secret scanning and protected-path checks, and pushes via least-privilege Project Access Tokens.
- **Per-Repo Egress Classification (`data_class`):** Every onboarded repo defaults to `local_only` (local inference only); cloud models require explicit `cloud_ok` or human-applied `cloud-approved` labels, backed by a single host-enforced [egress allowlist](./infra/egress/allowlist.example.yaml).
- **Thermal & Quota Governors ([ADR-0004](./docs/adr/ADR-0004-ultra-quota-governor.md), [ADR-0013](./docs/adr/ADR-0013-graduated-thermal-governor.md)):** Graduated `factory.slice` CPU throttling/freezing protects host services, while dual-provider, dual-window quota tracking prevents autonomous loops from exhausting weekly interactive headroom.
- **Mechanical Anti-Slop & Daily Security Watch ([ADR-0021](./docs/adr/ADR-0021-minimal-code-comments-policy.md), [ADR-0022](./docs/adr/ADR-0022-mechanical-enforcement-over-prose.md), [ADR-0023](./ADR-0023-daily-vulnerability-and-crypto-watch.md)):** Keep `AGENTS.md` ≤ 10 invariants, promote repeated mistakes into deterministic linters/CI gates, and run daily `vuln-watch` checks across OS packages, container SBOMs, network components, and cryptographic primitives.
- **Challengeable Rule Tiers ([ADR-0026](./docs/adr/ADR-0026-rule-enforcement-tiers-and-change-proposals.md)):** Rules start as `MANDATORY_CHALLENGEABLE` (must obey during execution; improvements proposed via structured Tradeoffs Table + exact impact description) and can be promoted to `IMMUTABLE_BOUNDARY`.

## Contents

- **Interactive Blueprint Overview:** [software_factory_blueprint.html](./software_factory_blueprint.html)
- **All 26 Generalized ADRs:** [docs/adr/README.md](./docs/adr/README.md)
- **Example Repository Registry:** [registry/repos.example.yaml](./registry/repos.example.yaml)
- **Example Egress Allowlist:** [infra/egress/allowlist.example.yaml](./infra/egress/allowlist.example.yaml)
- **Example Session & PoC Metrics Log:** [docs/history/sessions.example.md](./docs/history/sessions.example.md)
