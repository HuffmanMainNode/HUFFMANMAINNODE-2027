# Public Pathway Execution Plan

Snapshot: 2027-01-01
Scope: the seven public pathway repositories created in the 2026-12-31/2027-01-01 build window.
Authority: this is a public coordination plan. Repository-local source, tests, licenses, and security rules remain authoritative.

## Operating rules

1. Implement in small, reviewable commits with tests and documented acceptance criteria.
2. Do not describe documentation, schemas, templates, or successful packaging as an operational runtime.
3. Do not duplicate existing orchestration, task-contract, identity, messaging, or evidence systems. Audit existing ZERG, OIX, Huffman Protocol, and related public repositories before adding interfaces.
4. Linux and Windows CI only. Do not add macOS runners.
5. Preserve local-first and least-privilege defaults. No hidden telemetry, automatic social publishing, or execution authority from untrusted inputs.
6. Record exact commit SHAs and matching CI runs. A workflow result is evidence only for the commit it tested.
7. Use authorized targets and public/appropriately licensed materials. Do not publish secrets, private data, or unauthorized material.

## Seven-repository pathway

| Repository | Verified starting point | Next implementation gate |
|---|---|---|
| [HUFFMANMAINNODE-2027](https://github.com/HuffmanMainNode/HUFFMANMAINNODE-2027) | Public portfolio and project index exist. | Keep this plan, the project index, and inventory synchronized with exact evidence and limitations. |
| [HUFFMAN-LINUX-BASE-CAMP](https://github.com/HuffmanMainNode/HUFFMAN-LINUX-BASE-CAMP) | Rust/installer checks and release-artifact workflow most recently passed; earlier runs failed. | Reproduce installer and Rust checks from clean Ubuntu/Debian and Windows environments; document supported distributions, rollback, and artifact verification. |
| [OPEN-RESEARCH-GRID](https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID) | Python package/CLI, bounded JSON intake and CI matrix exist; recent CI passed. | Define and implement a versioned research-record lifecycle with provenance, status transitions, deterministic export, and regression tests. |
| [OPEN-CAPABILITY-LAB](https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB) | Python scaffold, dossier validation and package workflow exist; recent tests and packaging passed. | Select one lawful, documented capability target; publish its capability contract, evidence dossier, licensing review, baseline, and acceptance tests before claiming reconstruction. |
| [OPEN-DISTRIBUTED-AGENT-FABRIC](https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC) | Architecture and team operating model are published; source/documentation bundle passed. No runtime is claimed. | Audit existing ZERG/OIX/Protocol interfaces; write a compatibility map and implement a minimal local roster/scheduler prototype with deterministic tests, no remote execution. |
| [REVERSE-ENGINEER-EVERYTHING](https://github.com/HuffmanMainNode/REVERSE-ENGINEER-EVERYTHING) | Public campaign roadmap and source/documentation bundle exist; not a runtime. | Turn the roadmap into a traceable capability-to-target matrix linking evidence, authorized scope, tools, acceptance criteria, and downstream implementation repositories. |
| [REVERSE-ENGINEERING-TARGETS](https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS) | Local registry validator and CI/package workflow exist; recent CI passed. | Add a small, licensed, non-sensitive regression fixture set with stable IDs, hashes, provenance, scope, and expected metadata; validate fixtures in CI. |

## Dependency order

1. Keep the master index and evidence ledger accurate.
2. Stabilize the Linux workstation and research/target registries.
3. Select one capability target and define measurable acceptance criteria.
4. Map existing distributed-system contracts before implementing Agent Fabric runtime code.
5. Connect reverse-engineering tools to authorized, reproducible target fixtures.
6. Publish versioned releases only after clean-environment installation, tests, provenance, license, and artifact-integrity checks pass.

## Release gate

A project may be marked VERIFIED only when its stated acceptance criteria pass on the exact commit and evidence is linked. A release additionally requires a version, changelog, license and third-party notices, reproducible package checks, checksums, supported-platform notes, and a clear limitations/security statement.

## Current limitations

This plan does not claim that the seven repositories are fully integrated, production-ready, independently security-audited, or complete. Current workflow success does not establish those properties. Open issues and PRs, complete source audits, branch protection, release assets, and runtime behavior must be checked repository by repository.
