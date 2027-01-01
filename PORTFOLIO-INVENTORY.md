# Public Repository Inventory

Snapshot date: 2026-12-31  
Account: [HuffmanMainNode](https://github.com/HuffmanMainNode)

This inventory records the public repositories visible in the account search at the snapshot date. It is a navigation and audit-coverage register, **not** a claim that every repository has been fully audited, is original code, is operational, or is release-ready.

## Audit-state vocabulary

- **Code-audited / CI evidence recorded** — source and workflow scope were inspected; linked CI evidence exists for the stated commit. This does not mean independent security certification.
- **Partial audit** — selected source, tests, and workflow paths inspected; more code or provenance review remains.
- **Inventory only** — repository metadata/tree was inventoried; detailed source audit remains open.
- **Documentation / schema only** — no executable runtime was found in the inspected tree.
- **Release blocked** — release artifact, settings, or evidence gate remains unresolved.

## Active engineering and defensive systems

| Repository | Snapshot assessment |
|---|---|
| [Huffman-Reverse-Intelligence](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence) | Public pre-alpha design/documentation only; no public analysis engine. |
| [HUFFMAN-LINUX-BASE-CAMP](https://github.com/HuffmanMainNode/HUFFMAN-LINUX-BASE-CAMP) | Code-audited initial workstation; Ubuntu/Debian installer with five profiles, Rusty identity/swarm/task configuration CLI, curated manifests and local install verification. CI passed on source commit `5433854a`; latest ecosystem/docs commits are queued for exact-head CI. Live AI execution and signed release remain open. |
| [Huffman-Cyber-Observatory](https://github.com/HuffmanMainNode/Huffman-Cyber-Observatory) | Code-audited; Linux/Windows Python 3.11–3.13 CI and independent reproducible build passed on current recorded head. Unreleased; security hardening/review remains open. |
| [Huffman-Defensive-Intelligence](https://github.com/HuffmanMainNode/Huffman-Defensive-Intelligence) | Code-audited; Linux/Windows Python 3.11–3.13 CI passed. Local event integration only; no WAN transport or distributed consensus. |
| [Open-Intelligence-Exchange](https://github.com/HuffmanMainNode/Open-Intelligence-Exchange) | Partial audit; prior transport baseline passed Linux/Windows Python 3.11–3.13 (#53086388871). New Discord Ed25519, Telegram secret-token, X HMAC/CRC, bounded untrusted intake, and SQLite review-inbox work is in CI; exact-head run #53089472596 pending. No live platform server or SDK adapters. Experimental transport remains loopback-scoped. |
| [Huffman-Protocol](https://github.com/HuffmanMainNode/Huffman-Protocol) | Partial audit; local protocol registry/conformance/evidence tooling. Linux/Windows Python 3.11–3.13 and A2A matrix passed all eight jobs on exact head (#53086739793). Existing v0.1.0 prerelease has one ZIP asset requiring distribution review. |
| [Huffman-Cryptographic-Readiness-Kit](https://github.com/HuffmanMainNode/Huffman-Cryptographic-Readiness-Kit) | Partial audit; early-alpha cryptographic inventory and migration-planning toolkit. Latest observed Linux Python 3.11–3.13 CI passed; no Windows matrix yet. Not a production migration engine or validated compliance implementation. |
| [Agent-Gauntlet](https://github.com/HuffmanMainNode/Agent-Gauntlet) | Partial audit; local deterministic challenge/response evaluation and evidence tooling. Ubuntu Python 3.11–3.13 CI passed. Optional local command adapter is explicitly unsandboxed. |
| [Cui-Bono-Audit-Tool](https://github.com/HuffmanMainNode/Cui-Bono-Audit-Tool) | Partial audit; current README narrows implemented scope to local scanners, policy checks, and evidence verification. Linux/Windows security regression jobs passed (#53087188029); package metadata and terms now align with the MIT LICENSE. Legacy modules remain prototypes. |
| [Project_Lazarus_OSINT](https://github.com/HuffmanMainNode/Project_Lazarus_OSINT) | Partial audit; experimental local public-disclosure research tool. Linux/Windows Python 3.10–3.13 matrix passed all eight jobs (#53087359749). Legacy database provenance and publication authorization require human review; unverified committee links are disabled for scoring. |
| [Protocol-Helios](https://github.com/HuffmanMainNode/Protocol-Helios) | Partial audit; offline public repository catalog and validator. Linux/Windows Python 3.11–3.13 matrix passed all six jobs (#53087506914); upstream status is not automatically confirmed. |
| [mesh-archivist-engine](https://github.com/HuffmanMainNode/mesh-archivist-engine) | Partial audit; local repository mesh tooling with POSIX file-locking dependency. Existing v1.0.0 has no assets; v1.0.1 publish attempt was rolled back because immutable-release verification failed. |
| [cas-xdp-supervisor](https://github.com/HuffmanMainNode/cas-xdp-supervisor) | Partial audit; read-only Python supervisor prototype. CI passed on Ubuntu; no host enforcement or cross-component runtime is claimed. |
| [cas-threat-index](https://github.com/HuffmanMainNode/cas-threat-index) | Partial audit; offline artifact provenance and local trust-store verification prototype. |
| [posix-containment-kit](https://github.com/HuffmanMainNode/posix-containment-kit) | Partial audit; POSIX-scoped containment prototype. |
| [xdp-ingress-primitives](https://github.com/HuffmanMainNode/xdp-ingress-primitives) | Partial audit; Linux XDP ingress primitive and Python rule tooling; kernel enforcement claims require separate verification. |
| [canary-labyrinth-httpd](https://github.com/HuffmanMainNode/canary-labyrinth-httpd) | Partial audit; local HTTP canary prototype with minimized event output. |

## Research, OSINT, and evidence projects

| Repository | Snapshot assessment |
|---|---|
| [OPEN-CAPABILITY-LAB](https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB) | Code-audited scaffold; Linux/Windows CI passed. No completed capability reconstruction claimed. |
| [OPEN-RESEARCH-GRID](https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID) | Code-audited; bounded JSON input, duplicate-key rejection, URL checks; Linux/Windows CI passed. |
| [REVERSE-ENGINEERING-TARGETS](https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS) | Code-audited; descriptor-based bounded reads and path protections; Linux/Windows CI passed. |
| [REVERSE-ENGINEER-EVERYTHING](https://github.com/HuffmanMainNode/REVERSE-ENGINEER-EVERYTHING) | Public campaign roadmap and target register; not a software runtime. |
| [Open-Intelligence-Fabric](https://github.com/HuffmanMainNode/Open-Intelligence-Fabric) | Inventory only / partial source review; small schema and evidence-format foundation, not a running fabric. |
| [OIF-Research-Observatory](https://github.com/HuffmanMainNode/OIF-Research-Observatory) | Partial audit; offline JSONL evidence ledger, not a crawler or source-authenticity service. |
| [OIF-Cognitive-Systems](https://github.com/HuffmanMainNode/OIF-Cognitive-Systems) | Partial audit; dependency-aware plan and evidence-linked conclusion primitives, not human-cognition replication. |
| [OI-Swarm-Intelligence](https://github.com/HuffmanMainNode/OI-Swarm-Intelligence) | Partial audit; deterministic capability matching and policy-gated assignment planning, not agent execution or a distributed swarm. |
| [OIF-AI-Security](https://github.com/HuffmanMainNode/OIF-AI-Security) | Partial audit; deny-by-default tool policy examples and heuristic injection signal checks, not complete agent security. |
| [OIF-Cyber-Intelligence](https://github.com/HuffmanMainNode/OIF-Cyber-Intelligence) | Inventory only; detailed source audit pending. |
| [OIF-Conformance-Lab](https://github.com/HuffmanMainNode/OIF-Conformance-Lab) | Inventory only; detailed source audit pending. |
| [OIF-Collective-Intelligence](https://github.com/HuffmanMainNode/OIF-Collective-Intelligence) | Inventory only; detailed source audit pending. |
| [OIF-Systems-Intelligence](https://github.com/HuffmanMainNode/OIF-Systems-Intelligence) | Inventory only; detailed source audit pending. |
| [OIF-Model-Intelligence](https://github.com/HuffmanMainNode/OIF-Model-Intelligence) | Inventory only; detailed source audit pending. |
| [Project-Helios-US-Archive](https://github.com/HuffmanMainNode/Project-Helios-US-Archive) | Inventory only; archive provenance and source licensing review pending. |
| [Curated-Modern-OSINT-Tools](https://github.com/HuffmanMainNode/Curated-Modern-OSINT-Tools) | Inventory only; catalog/repository-link and licensing review pending. |
| [Huffman-Public-Archive-Topology](https://github.com/HuffmanMainNode/Huffman-Public-Archive-Topology) | Inventory only; detailed source audit pending. |

## Distributed systems, ZERG, and mesh foundations

| Repository | Snapshot assessment |
|---|---|
| [OPEN-DISTRIBUTED-AGENT-FABRIC](https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC) | Documentation/architecture only; enterprise development-team operating model published. No integrated runtime. No OSI-approved license selected; redistribution gate remains open. |
| [ZERG-TASK-CONTRACTS](https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS) | Code-audited; local contract/receipt validation and conflict analysis; Linux/Windows CI passed. |
| [ZERG-HIVE-CORE](https://github.com/HuffmanMainNode/ZERG-HIVE-CORE) | Code-audited; local SQLite scheduler/leases, required-capability matching, hourly queue aging, human/agent/service principal disclosure, timed/manual cooldown, maintenance/quarantine/offline states, heartbeat health, roster utilization, and non-mutating doctor diagnostics. Exact-head Linux/Windows Python 3.11–3.13 passed #53088203429. Not authenticated multi-host federation or competence certification. |
| [ZERG-RESOURCE-GOVERNOR](https://github.com/HuffmanMainNode/ZERG-RESOURCE-GOVERNOR) | Code-audited; local process supervisor; Linux/Windows CI passed. Windows hard CPU/memory Job Object enforcement remains absent. |
| [ZERG-AGENT-CONTINUITY-CENTER](https://github.com/HuffmanMainNode/ZERG-AGENT-CONTINUITY-CENTER) | Documentation/schema foundation; no executable continuity service found. |
| [ZERG-WORKER-KIT](https://github.com/HuffmanMainNode/ZERG-WORKER-KIT) | Declarative worker skill manifests and capability-evidence schema (CLAIMED/OBSERVED/VERIFIED/DISPUTED/EXPIRED/REVOKED); seven Linux/Windows schema tests passed #53088694634. No evidence store, cryptographic reviewer identity, reviewer authorization, or Hive integration. |
| [ZERG-SAFE-WORKSPACES](https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES) | Partial code audit; filtered contract-scoped Git workspaces, Docker deny-all network/read-only root/non-root digest-pinned image/scoped writable mounts/resource limits, patch export and scope/symlink audit. Linux/Windows unit matrix passed #53089984163, including orphan-container cleanup after supervisor failure. Hosted CI mocks Docker; no live daemon or adversarial escape test, no native Windows AppContainer or Linux Landlock/bubblewrap backend. |
| [ZERG-OBSERVATORY](https://github.com/HuffmanMainNode/ZERG-OBSERVATORY) | Partial audit; append-only JSONL event ledger with SHA-256 chain, SQLite projection, schema checks, idempotent append, tamper detection and concurrent append tests. A schema exception escaping as raw `ValidationError` was fixed and the latest test/CLI run passed (#53091499259). No distributed transport or independent security certification. |
| [ZERG-CODING-ECOSYSTEM](https://github.com/HuffmanMainNode/ZERG-CODING-ECOSYSTEM) | Registry and component map; no executable runtime test suite found in the inspected tree. |
| [ZERG-STUDIO](https://github.com/HuffmanMainNode/ZERG-STUDIO) | Documentation/examples only in inspected tree. |
| [ZERG-CODING-STANDARD](https://github.com/HuffmanMainNode/ZERG-CODING-STANDARD) | Standards/documentation and scripts; no test suite found in inspected tree. |
| [ZERG-CODING-MASTER](https://github.com/HuffmanMainNode/ZERG-CODING-MASTER) | Registry and schema documentation; no test suite found in inspected tree. |
| [ZERG-FEEDBACK-ENGINE](https://github.com/HuffmanMainNode/ZERG-FEEDBACK-ENGINE) | Documentation/schema foundation; no executable runtime found in inspected tree. |
| [repo-mesh-blueprint](https://github.com/HuffmanMainNode/repo-mesh-blueprint) | Mesh node contract and schema templates; detailed source audit pending. |
| [Multi-Agent-Swarm-Guardrails](https://github.com/HuffmanMainNode/Multi-Agent-Swarm-Guardrails) | Inventory only; detailed source audit pending. |
| [-Open-Swarm](https://github.com/HuffmanMainNode/-Open-Swarm) | Inventory only / partial source review; detailed audit pending. |
| [Open-Swarm-ForkByHuffmanMainNode](https://github.com/HuffmanMainNode/Open-Swarm-ForkByHuffmanMainNode) | Fork-labelled repository; audit original upstream, fork delta, and license separately. |
| [tushka-swarm-collective-ForkByHuffmanMainNode](https://github.com/HuffmanMainNode/tushka-swarm-collective-ForkByHuffmanMainNode) | Fork-labelled repository; audit original upstream, fork delta, and license separately. |

## Portfolio, governance, community, and archive repositories

| Repository | Snapshot assessment |
|---|---|
| [HUFFMANMAINNODE-2027](https://github.com/HuffmanMainNode/HUFFMANMAINNODE-2027) | Public portfolio and status record. |
| [HuffmanMainNode](https://github.com/HuffmanMainNode/HuffmanMainNode) | Profile repository. |
| [HuffmanMainNode-Initiative](https://github.com/HuffmanMainNode/HuffmanMainNode-Initiative) | Governance/initiative documents; no test suite found in inspected tree. |
| [GateSmashers](https://github.com/HuffmanMainNode/GateSmashers) | Independent movement/governance and generation documentation; runtime audit pending. |
| [GATECRASHERS-ORIGIN](https://github.com/HuffmanMainNode/GATECRASHERS-ORIGIN) | Historical project archive and lessons learned; runtime audit pending. |
| [Happy-Halloween-2026](https://github.com/HuffmanMainNode/Happy-Halloween-2026) | Small event/experiment repository; audit pending. |
| [Halloween-OSINT-2026](https://github.com/HuffmanMainNode/Halloween-OSINT-2026) | OSINT project; audit pending. |
| [Halloween2-OSINT-2026](https://github.com/HuffmanMainNode/Halloween2-OSINT-2026) | Empty or near-empty repository at snapshot; no capability claim. |
| [Halloween-2026OSINT](https://github.com/HuffmanMainNode/Halloween-2026OSINT) | Empty or near-empty repository at snapshot; no capability claim. |
| [Coming-Soon-Project-AVI](https://github.com/HuffmanMainNode/Coming-Soon-Project-AVI) | Inventory only; implementation status pending. |
| [OpenWorkSpace](https://github.com/HuffmanMainNode/OpenWorkSpace) | Inventory only; detailed source audit pending. |
| [bit-chat-Jibberlink](https://github.com/HuffmanMainNode/bit-chat-Jibberlink) | Inventory only; detailed source audit pending. |

## Fork-labelled, imported, and third-party-derived repositories

Repositories whose names indicate a fork, test fork, or imported upstream are not automatically treated as original HuffmanMainNode implementations. Their original upstream, fork delta, license compatibility, provenance, and security posture require separate review.

- [council-of-high-intelligence-ForkByMrCakes931](https://github.com/HuffmanMainNode/council-of-high-intelligence-ForkByMrCakes931)
- [cvelistV5-ForkByMrCakes931](https://github.com/HuffmanMainNode/cvelistV5-ForkByMrCakes931)
- [osiris-ForkByMrCakes931](https://github.com/HuffmanMainNode/osiris-ForkByMrCakes931)
- [Shadowbroker-MrCakes931--TestingFork](https://github.com/HuffmanMainNode/Shadowbroker-MrCakes931--TestingFork)
- [opentui-Fork-MrCakes931](https://github.com/HuffmanMainNode/opentui-Fork-MrCakes931)
- [skills-service-ForkByMrCakes931-ZEROTRUST](https://github.com/HuffmanMainNode/skills-service-ForkByMrCakes931-ZEROTRUST)
- [opencode-beta-MrCakes931-Testing](https://github.com/HuffmanMainNode/opencode-beta-MrCakes931-Testing)
- [ghidra-ForkByMrCakes931](https://github.com/HuffmanMainNode/ghidra-ForkByMrCakes931)
- [ARC-AGI-3-Agents-ForkByMrCakes931](https://github.com/HuffmanMainNode/ARC-AGI-3-Agents-ForkByMrCakes931)
- [ELITE-Ingestion-Core-ForkByMrCakes931](https://github.com/HuffmanMainNode/ELITE-Ingestion-Core-ForkByMrCakes931)
- [ELITE-Protocol-ForkByMrCakes931](https://github.com/HuffmanMainNode/ELITE-Protocol-ForkByMrCakes931)
- [ELITE-Agent-Commons-ForkByMrCakes931](https://github.com/HuffmanMainNode/ELITE-Agent-Commons-ForkByMrCakes931)
- [Huffman-Network-Atlas-ForkByMrCakes931](https://github.com/HuffmanMainNode/Huffman-Network-Atlas-ForkByMrCakes931)
- [Journalism-Tools-ForkByMrCakes931](https://github.com/HuffmanMainNode/Journalism-Tools-ForkByMrCakes931)
- [OPEN-OSINT-ForkByHuffmanMainNode](https://github.com/HuffmanMainNode/OPEN-OSINT-ForkByHuffmanMainNode)
- [ADVERSARY-ATLAS-ForkByHuffmanMainNode](https://github.com/HuffmanMainNode/ADVERSARY-ATLAS-ForkByHuffmanMainNode)
- [CLAUS-0-ForkByHuffmanMainNode](https://github.com/HuffmanMainNode/CLAUS-0-ForkByHuffmanMainNode)
- [OPEN-SECURITY-LAB-ForkByHuffmanMainNode](https://github.com/HuffmanMainNode/OPEN-SECURITY-LAB-ForkByHuffmanMainNode)
- [AGENT-VAULT-ForkByHuffmanMainNode](https://github.com/HuffmanMainNode/AGENT-VAULT-ForkByHuffmanMainNode)
- [MODEL-LAB-ForkByHuffmanMainNode](https://github.com/HuffmanMainNode/MODEL-LAB-ForkByHuffmanMainNode)
- [Pepe-Claus-ForkByHuffmanMainNode](https://github.com/HuffmanMainNode/Pepe-Claus-ForkByHuffmanMainNode)
- [honeycade-TestForkByHuffmanMainNode](https://github.com/HuffmanMainNode/honeycade-TestForkByHuffmanMainNode)

## Remaining repositories requiring detailed audit

The following repositories were present in the public account inventory but have not yet received a full source-level audit in this pass:

- [Curated-Modern-OSINT-Tools](https://github.com/HuffmanMainNode/Curated-Modern-OSINT-Tools)
- [Project-Helios-US-Archive](https://github.com/HuffmanMainNode/Project-Helios-US-Archive)
- [Huffman-Public-Archive-Topology](https://github.com/HuffmanMainNode/Huffman-Public-Archive-Topology)
- [OIF-Cyber-Intelligence](https://github.com/HuffmanMainNode/OIF-Cyber-Intelligence)
- [OIF-Conformance-Lab](https://github.com/HuffmanMainNode/OIF-Conformance-Lab)
- [OIF-Collective-Intelligence](https://github.com/HuffmanMainNode/OIF-Collective-Intelligence)
- [OIF-Systems-Intelligence](https://github.com/HuffmanMainNode/OIF-Systems-Intelligence)
- [OIF-Model-Intelligence](https://github.com/HuffmanMainNode/OIF-Model-Intelligence)
- [Multi-Agent-Swarm-Guardrails](https://github.com/HuffmanMainNode/Multi-Agent-Swarm-Guardrails)
- [HuffmanMainNode-Initiative](https://github.com/HuffmanMainNode/HuffmanMainNode-Initiative)
- [XQC-ZERG-CODING-PROFILE](https://github.com/HuffmanMainNode/XQC-ZERG-CODING-PROFILE)
- [ZERG-FEEDBACK-ENGINE](https://github.com/HuffmanMainNode/ZERG-FEEDBACK-ENGINE)
- [ZERG-OBSERVATORY](https://github.com/HuffmanMainNode/ZERG-OBSERVATORY)
- [ZERG-CODING-ECOSYSTEM](https://github.com/HuffmanMainNode/ZERG-CODING-ECOSYSTEM)
- [ZERG-STUDIO](https://github.com/HuffmanMainNode/ZERG-STUDIO)
- [ZERG-CODING-STANDARD](https://github.com/HuffmanMainNode/ZERG-CODING-STANDARD)
- [ZERG-CODING-MASTER](https://github.com/HuffmanMainNode/ZERG-CODING-MASTER)
- [ZERG-SAFE-WORKSPACES](https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES)
- [OpenWorkSpace](https://github.com/HuffmanMainNode/OpenWorkSpace)
- [bit-chat-Jibberlink](https://github.com/HuffmanMainNode/bit-chat-Jibberlink)
- [Coming-Soon-Project-AVI](https://github.com/HuffmanMainNode/Coming-Soon-Project-AVI)
- [Happy-Halloween-2026](https://github.com/HuffmanMainNode/Happy-Halloween-2026)
- [Halloween-OSINT-2026](https://github.com/HuffmanMainNode/Halloween-OSINT-2026)
- [Halloween2-OSINT-2026](https://github.com/HuffmanMainNode/Halloween2-OSINT-2026)
- [Halloween-2026OSINT](https://github.com/HuffmanMainNode/Halloween-2026OSINT)

## Maintenance rule

Every future portfolio update must record the exact repository head, workflow run, supported OS/Python matrix, release/tag state, and known limitations. Do not copy a passing run from an older commit to imply the current head is green. Do not describe a repository as a runtime unless source code and tests demonstrate that runtime.


## Licensing audit — 2027-01-01

The audit found missing root license files in original repositories. MIT licenses have now been committed to OPEN-RESEARCH-GRID, REVERSE-ENGINEERING-TARGETS, REVERSE-ENGINEER-EVERYTHING, OPEN-DISTRIBUTED-AGENT-FABRIC, Huffman-Reverse-Intelligence, ZERG-TASK-CONTRACTS, ZERG-HIVE-CORE, ZERG-RESOURCE-GOVERNOR, ZERG-OBSERVATORY, ZERG-SAFE-WORKSPACES, ZERG-WORKER-KIT, and ZERG-AGENT-CONTINUITY-CENTER. MIT package metadata was added to Python projects where applicable. Existing MIT and Apache-2.0 licenses were preserved; no existing license was replaced.

This establishes repository-level license declarations for these original projects, not a completed third-party provenance audit. Dependencies, copied code, examples, data, and upstream components must retain their original license obligations and notices. Forks must not be blanket-relicensed.
