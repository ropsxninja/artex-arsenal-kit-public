# ARTEX + Arsenal Kit — Technical Manual

**Installation, configuration, operation and maintenance** · v1.1 · December 2026

> **Authorized security assessments only.** The manual and this kit are intended for
> authorized engagements, labs and bug bounty scopes. They do not grant authorization and
> do not bypass ARTEX scope, target-gate or approval controls. You are responsible for
> having written permission before testing any target.

The complete guide is published as a PDF:

**[Download the manual — ARTEX + Arsenal Kit v1.1 (PDF, 25 pages, A4)](ARTEX-Arsenal-Kit-Manual-v1.1-en.pdf)**

| Field | Value |
| --- | --- |
| Title | ARTEX + Arsenal Kit — Technical Manual for Installation, Configuration, Operation and Maintenance |
| Document version | 1.1 · December 2026 |
| Product baseline | ARTEX `v0.7.2` · `artex-arsenal-kit-public` `v1.3.1-public` |
| Maintainer | ropsxninja |
| License | MIT for the Arsenal Kit; original credits and notices preserved |
| Audience | Security professionals, red teams, penetration testers, lab administrators and ARTEX operators |

## Contents

| # | Section | Page |
| --- | --- | --- |
| 01 | ARTEX introduction, scope and architecture | 3 |
| 02 | Skills, tools and the Arsenal Kit ecosystem | 5 |
| 03 | ARTEX requirements, preparation and installation | 8 |
| 04 | LLM models and profile configuration | 11 |
| 05 | Task management, agents and exploration memory | 12 |
| 06 | Findings, evidence, traffic and report generation | 15 |
| 07 | Arsenal Kit installation, configuration and operation | 17 |
| 08 | Security, approvals, isolation and hardening | 19 |
| 09 | Advanced operations, lab, troubleshooting, maintenance and licenses | 22 |

Section 09 closes with a quick reference, PostgreSQL maintenance, backups, controlled
updates, license/credits and the disclaimer.

## Version note

The original ARTEX manual documents port `8887` and older paths/variables. This edition is
aligned with ARTEX `v0.7.2`: dashboard on `8787`, capture proxy on `8788`, and
`POSTGRES_PASSWORD` / `ARTEX_RUNNER_TOKEN` as the required secrets. Do not mix commands or
variables from different versions.

## Related documentation

- [Installation guide](INSTALL.md) — Windows, macOS and Linux, profiles, troubleshooting and uninstall.
- [Skills](SKILLS.md) — skill layout, authoring and catalog.
- [Custom tools](CUSTOM_TOOLS.md) — tool wrappers and parameters.
- [MCP presets](MCP.md) — Burp, Metasploit, IDA Pro, Ghidra, radare2, Binary Ninja, Frida, REA and NeuroSploit.
- [Architecture](ARCHITECTURE.md) — how the kit fits into ARTEX.
- [Best practices](BEST_PRACTICES.md) · [Stealth](STEALTH.md) · [OPSEC and decoys](OPSEC-DECOYS.md).

## Document conventions

| Convention | Meaning |
| --- | --- |
| Command | Operational example to review and run in the correct environment. |
| Warning | Operational, security or compatibility risk. |
| Scope | Assets, ranges, ports, time windows and techniques explicitly authorized. |
| Evidence | Verifiable data supporting a fact or finding. |

---

Maintained by [ropsxninja](https://github.com/ropsxninja). The PDF is the authoritative
version of this manual; this page is the repository entry point.
