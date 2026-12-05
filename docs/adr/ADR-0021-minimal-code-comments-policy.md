---
title: "ADR-0021: Minimal Code Comments Policy"
adr_id: ADR-0021
source_decision: "Owner Directive (2026-01-01)"
document_class: AUTHORITATIVE
status: APPROVED
owner: repo-owner
version: "1.0"
authoritative: true
approved_date: 2026-01-01
rule_tier: MANDATORY_CHALLENGEABLE
date: 2026-01-01
related_adrs:
  - ADR-0005
  - ADR-0020
---

# ADR-0021: Minimal Code Comments Policy

> **STATUS: APPROVED** — Approved by `repo-owner` on 2026-01-01 (`rule_tier: MANDATORY_CHALLENGEABLE` per `ADR-0026`). Agents MUST follow this ADR; proposed improvements require a structured change proposal with a tradeoffs table and impact description.

## 1. Context

In an agent-authored and agent-maintained codebase, verbose inline comments create two compounding problems:
1. **Stale-comment authority drift:** When implementation changes without updating adjacent comments, future agents read outdated comments and treat them as hard domain rules or invariants—producing subtle bugs and unnecessary `ARCHITECTURE_CHANGE_REQUIRED` stops.
2. **Double token tax:** Agents pay tokens both to generate comments and to re-read them on every subsequent task in codebases primarily maintained by agents rather than humans.

## 2. Decision

Enforce a **minimal-comment standard** across `~/repos/agent-configs`, `~/repos/software-factory`, and all onboarded repositories (codified in `AGENTS.md` Invariant #9 while keeping `AGENTS.md` ≤ 10 total invariants):

1. **Inline comments are strictly non-authoritative:** Comments never override types, schemas, tests, specs, or ADRs.
2. **Prohibited comments:**
   - Narration comments explaining *what* straightforward code does.
   - Ticket/changelog commentary ("fixed bug X", "added for Y").
   - Commented-out dead code (git history preserves deleted code).
   - Unsolicited docstrings/comment blocks on simple private helpers.
3. **Permitted comments (brief, 1–2 lines, non-obvious *why* only):**
   - Hardware or OS errata (e.g., CPU `Tctl` boost spike debounce, Docker `FORWARD DROP` interaction).
   - Upstream API/protocol quirks or invariants not expressible in types/tests (with an ADR or ticket reference).
   - Required license/schema headers.
4. **Where intent belongs:** Express contracts and rules in **strong types, schemas, explicit names, unit/contract tests, specs, and ADRs**—not prose inside source files.

## 3. Alternatives Considered

### Standard Human-Tutorial Commenting / Verbose Docstrings Everywhere
- **Rejected:** Wastes context tokens on every file read and increases stale-comment hallucinations across autonomous runs.

### Zero Comments Under Any Circumstances
- **Rejected:** Removing brief "why" notes for non-obvious hardware/upstream workarounds risks future agents "cleaning up" load-bearing fixes.

## 4. Consequences & Trade-offs

- **Positive:**
  - Shrinks context consumption across both local (host GPU) and cloud (`agy`) agents.
  - Eliminates stale-comment traps while keeping code self-describing via types and tests.
- **Negative / Costs:**
  - Requires keeping `AGENTS.md` Invariant #9 crisp and checking for comment bloat / stale comments during code review.

## 5. Verification / Enforcement

- Enforced via `AGENTS.md` Invariant #9 and audited during `/code-review` and fresh-session critic MR checks.
