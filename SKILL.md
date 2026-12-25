---
name: documentation-and-adrs
description: >-
  Authors Architecture Decision Records (ADRs), API references, READMEs, and
  changelogs focused on explaining the WHY behind decisions. Use when recording
  architectural tradeoffs, updating READMEs, or writing changelogs.
license: MIT
compatibility: Markdown repositories (docs/adr/, README.md, CHANGELOG.md)
metadata:
  author: Henry
  version: "1.1.0"
  category: systems-and-backend
allowed-tools: read_file write_file edit_file run_command
---

# Documentation & ADRs

## Overview

Captures the reasoning ("why"), rejected alternatives, and operational runbooks behind technical decisions without duplicating self-evident code.

Follow `references/shared/git-policy.md` for commits, and see [eval-cases.md](references/eval-cases.md).

## When to Use

- **Use when:** Making a non-trivial architecture/stack decision, shipping a breaking change, or updating project `README.md` / `CHANGELOG.md`.
- **NOT for:** Office Word/PDF/Excel formatting (use `office-stem-orchestrator`).

## Core Process

1. **Author ADRs (`docs/adr/NNN-title.md`):** Record `Context`, `Decision`, `Alternatives Considered` (with pros/cons), and `Consequences` (operational/cost impact).
2. **Document the WHY, Not Syntax:** Explain invariants, non-obvious edge cases, and failure modes; omit line-by-line narration of self-explanatory code.
3. **Keep READMEs Runnable:** Include concise architecture map, prerequisites, `.env.example` keys, and verified setup/test commands.
4. **Maintain Scannable Changelogs:** Group release notes under `Added`, `Changed`, `Fixed`, and `Breaking` with migration pointers.
5. **Verify Commands & Links:** Execute or check every CLI command and relative file link before committing in 100% English.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Skip the ADR; we'll remember why we chose SQLite." | Six months later, nobody remembers constraints; write a 20-line ADR now. |
| "Copy function signatures into prose docs." | Duplicated prose drifts from code; link to the contract and explain the why. |

## Red Flags

- ADRs missing `Alternatives Considered` or `Consequences`.
- README setup commands that were never tested or broken relative links.

## Verification

- [ ] ADR contains Context, Decision, Alternatives, and Consequences; README commands verified ([eval-cases.md](references/eval-cases.md)).
