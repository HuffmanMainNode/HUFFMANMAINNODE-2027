# Public Engineering Base Camp

**HuffmanMainNode | Public project navigation and verified status**

This repository is the public-facing engineering portfolio and navigation hub. The operational REVERSE-ENGINEERING-BASE-CAMP repository is private; this page does not expose its internal plans, credentials, or research records.

## Public entry points

- [HuffmanMainNode portfolio](https://github.com/HuffmanMainNode/HUFFMANMAINNODE-2027)
- [Reverse Engineer Everything campaign](https://github.com/HuffmanMainNode/REVERSE-ENGINEER-EVERYTHING)
- [Open Distributed Agent Fabric](https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC)
- [Open Development Team Operating System](https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC/blob/main/docs/OPEN-DEVELOPMENT-TEAM-OPERATING-SYSTEM.md)
- [Team Runtime Integration Baseline](https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC/blob/main/docs/TEAM-RUNTIME-INTEGRATION-BASELINE.md)
- [ZERG Coding Master](https://github.com/HuffmanMainNode/ZERG-CODING-MASTER)
- [ZERG Hive Core](https://github.com/HuffmanMainNode/ZERG-HIVE-CORE)
- [ZERG Task Contracts](https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS)
- [ZERG Resource Governor](https://github.com/HuffmanMainNode/ZERG-RESOURCE-GOVERNOR)
- [ZERG Observatory](https://github.com/HuffmanMainNode/ZERG-OBSERVATORY)
- [ZERG Safe Workspaces](https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES)
- [ZERG Worker Kit](https://github.com/HuffmanMainNode/ZERG-WORKER-KIT)
- [Open Intelligence Exchange](https://github.com/HuffmanMainNode/Open-Intelligence-Exchange)

## Open development team objective

Build a self-hostable, open-source engineering organization where human contributors and explicitly identified agents can work as coordinated specialist teams. The intended work cells include architecture, product intake, core engineering, DevOps/platform, security, cryptography, QA, independent review, documentation, community, release/supply chain, and reliability/worker care.

The system is intended to provide:
- fair capability-aware task assignment and transparent utilization;
- explicit concurrency, resource budgets, cooldown, maintenance, and quarantine;
- durable task contracts, handoffs, and evidence-linked completion;
- independent review and reproducible release gates;
- Linux-first workflows and Windows support;
- approval-gated Discord and Telegram operations and human-approved X publishing;
- provider independence and replaceable/local adapters.

## Verified implementation snapshot

ZERG-HIVE-CORE verified implementation head `7a86a715dc4b45911078352ad3cf31b4485d61da` passed all six exact-head Linux/Windows Python 3.11–3.13 jobs: [run #53088203429](https://github.com/HuffmanMainNode/ZERG-HIVE-CORE/actions/runs/53088203429).

Hive currently provides a local SQLite scheduler, role/adapter and required-capability matching, per-worker/global concurrency limits, queue aging, worker lifecycle states including COOLDOWN and MAINTENANCE, roster capacity/heartbeat reporting, lease lifecycle, cancellation/recovery, and signed receipt acceptance.

These features do not establish a complete enterprise dev team. Worker skill declarations are not verified competence. Timed cooldown is an operator-configured scheduling pause, not adaptive workload/health scoring; quarantine remains operator-controlled. Principal labels are not cryptographic identity authentication. There is no complete worker execution adapter, OS sandbox, tamper-evident Observatory integration, secure social adapter, or multi-host scheduler yet.

## Secure execution boundary

[ZERG-SAFE-WORKSPACES](https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES) now pins its Task Contracts and Resource Governor dependencies to exact Git commits. It provides filtered workspace views and a Docker execution policy with digest-pinned non-root images, deny-all network, read-only root/view, scoped write mounts, dropped capabilities, no-new-privileges, and resource limits. It rejects tracked symlinks overlapping declared scopes. All six Linux/Windows Python 3.11–3.13 unit jobs passed [run #53089984163](https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES/actions/runs/53089984163), including a regression for orphan-container cleanup when the resource supervisor report is missing. Docker is mocked in hosted CI; live-daemon and adversarial escape tests remain outstanding. Windows native AppContainer and Linux Landlock backends are not implemented.

## Community operations and communications foundation

[Open-Intelligence-Exchange](https://github.com/HuffmanMainNode/Open-Intelligence-Exchange) now contains a bounded untrusted community-message normalizer for Discord, Telegram, and X; reusable Discord Ed25519, Telegram secret-token, and X HMAC/CRC verification primitives; and a local SQLite review inbox with idempotent intake and pending/approved/rejected review states. Even an approved record remains execution-disabled.

The latest exact-head CI run #53090109805 is still in progress. Do not treat this as verified until all six Linux/Windows Python 3.11–3.13 jobs pass. No live HTTP webhook server, Discord PING/PONG endpoint, Telegram bot service, X webhook endpoint, authenticated moderator identity, or outbound publisher is implemented. X API is pay-per-use; manual human-approved publishing must remain available without API credentials.

## New capability-evidence foundation

[ZERG-WORKER-KIT](https://github.com/HuffmanMainNode/ZERG-WORKER-KIT) now publishes a capability-evidence schema and anti-fabrication lifecycle rules. It distinguishes claimed, observed, independently verified, disputed, expired, and revoked evidence. The schema fixture and seven tests passed all six Linux/Windows Python 3.11–3.13 jobs: [run #53088694634](https://github.com/HuffmanMainNode/ZERG-WORKER-KIT/actions/runs/53088694634). This is a validated schema contract, not a deployed evidence store or cryptographic reviewer identity service.



## Open-source licensing gate

A repository being public does not make it open source. A current root-file check found no LICENSE in ODAF, ZERG-HIVE-CORE, ZERG-SAFE-WORKSPACES, ZERG-WORKER-KIT, ZERG-TASK-CONTRACTS, or ZERG-RESOURCE-GOVERNOR. OIX has an MIT license. Until a license is selected and committed, the no-license repositories remain publicly visible but are not cleared for reuse, redistribution, or modification. Existing upstream forks must retain their original license obligations; do not apply a blanket license over third-party code.

## Current status labels

- **IMPLEMENTED + CI VERIFIED:** ZERG-HIVE-CORE local scheduler baseline; ZERG-SAFE-WORKSPACES mocked Docker policy and cleanup regression tests, at the exact commits and runs linked above.
- **ARCHITECTURE PUBLISHED:** ODAF open development-team operating model and runtime integration baseline.
- **IN PROGRESS / CI PENDING:** OIX community normalizer, webhook verification helpers, and local review inbox.
- **NOT YET IMPLEMENTED:** unified cryptographic human/agent/service identity and trust registry, evidence-backed capability registry, adaptive fair scheduler, automated reliability cell, end-to-end Hive-to-Safe-Workspaces worker execution, live social gateways, and multi-host fabric.
- **LICENSE REVIEW REQUIRED:** ODAF, ZERG-HIVE-CORE, ZERG-SAFE-WORKSPACES, ZERG-WORKER-KIT, ZERG-TASK-CONTRACTS, and ZERG-RESOURCE-GOVERNOR currently have no root LICENSE file; ZERG-CODING-MASTER also has no OSI-approved license. Open-Intelligence-Exchange currently declares MIT. Public visibility alone does not grant reuse rights. Do not describe the no-license repositories as open-source redistribution-ready until the owner selects and commits an OSI-approved license and reviews third-party notices.

## Engineering rules

1. Never present an agent as a human.
2. Never fabricate staff, contributions, credentials, test results, or completion evidence.
3. Never mark a task complete without its required acceptance evidence.
4. Never grant a worker more permissions or resources than its task requires.
5. Never let a social-platform message directly execute code or publish a release.
6. Never claim sandboxing, federation, or security enforcement unless the exact platform tests prove it.
7. Linux and Windows CI only; do not add macOS runners.
8. Keep the public status synchronized with actual main-branch commits and exact CI evidence.

## Private operations

The private [REVERSE-ENGINEERING-BASE-CAMP](https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-BASE-CAMP) is the internal continuity and operations headquarters. Its contents are not public. Public architecture, code, release assets, and contribution instructions belong in their respective public repositories.

## Independent Linux workstation

- Specification: [Public Linux Base Camp](PUBLIC-LINUX-BASE-CAMP-SPEC.md).
- Planned repository: [Create HUFFMAN-LINUX-BASE-CAMP](https://github.com/new?name=HUFFMAN-LINUX-BASE-CAMP&description=Independent%20local-first%20Linux%20development%2C%20DevOps%2C%20defensive%20security%20and%20public-source%20OSINT%20workstation%20by%20HuffmanMainNode&visibility=public&license_template=apache-2.0).
- Scope: independent local installs, beginner-to-expert profiles, reviewed open-source tool catalog, passive-first OSINT, defensive security, reverse-engineering integrations, reproducible updates, SBOM and signed release gates.
- No user workstation is joined to a central swarm. No telemetry, remote shell, or automatic social publishing by default.
- **Status:** specification published; repository and installer not yet created or released. The creation link opens GitHub's new-repository form; the owner must confirm repository creation.
