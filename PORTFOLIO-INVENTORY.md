# Public Repository Inventory

Snapshot date: 2026-12-31  
Account: [HuffmanMainNode](https://github.com/HuffmanMainNode)

This is the campaign-scoped inventory for the current HuffmanMainNode engineering, ZERG, OIF, research, defensive-security, and related project families. It is not a complete account-wide list of every legacy, unrelated, archived, forked, or independently governed repository. It is a navigation and audit-coverage register, **not** a claim that every listed repository has been fully audited, is original code, is operational, or is release-ready. Unrelated initiatives and cold-storage originals remain separate.

## Audit-state vocabulary

- **Code-audited / CI evidence recorded** — source and workflow scope were inspected; linked CI evidence exists for the stated commit. This does not mean independent security certification.
- **Partial audit** — selected source, tests, and workflow paths inspected; more code or provenance review remains.
- **Inventory only** — repository metadata/tree was inventoried; detailed source audit remains open.
- **Documentation / schema only** — no executable runtime was found in the inspected tree.
- **Release blocked** — release artifact, settings, or evidence gate remains unresolved.

## Active engineering and defensive systems

| Repository | Snapshot assessment |
|---|---|
| [Huffman-Reverse-Intelligence](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence) | MIT-licensed pre-alpha design and evidence-guided reconstruction specification; no public analysis engine. Source/documentation bundle built (#53093504495). |
| [HUFFMAN-LINUX-BASE-CAMP](https://github.com/HuffmanMainNode/HUFFMAN-LINUX-BASE-CAMP) | Apache-2.0 Ubuntu/Debian workstation installer with five profiles; Rusty strict TOML subset validation and local agent/team/task templates; optional ZERG Task Contracts adapter export. Linux/Windows Rust tests, installer and manifest checks passed on exact commit `698c2c610dea792898920d8f03166cd972b943a6` (#53095350471); Linux/Windows x86-64 Rusty packages built (#53095350462). Full TOML 1.0 and live agent execution remain open. |
| [Huffman-Cyber-Observatory](https://github.com/HuffmanMainNode/Huffman-Cyber-Observatory) | MIT-licensed defensive CLI/library. Linux/Windows CI and independent reproducible source/wheel builds passed; artifact and SHA-256 manifest uploaded with provenance attestations (#53085888677). Unreleased; security hardening/review remains open. |
| [Huffman-Defensive-Intelligence](https://github.com/HuffmanMainNode/Huffman-Defensive-Intelligence) | MIT-licensed local evidence integration and journal foundation; Linux/Windows CI and independent Python package/SBOM/checksum workflow passed (#53093466584). No WAN transport or distributed consensus. |
| [Open-Intelligence-Exchange](https://github.com/HuffmanMainNode/Open-Intelligence-Exchange) | MIT-licensed experimental identity, signed-message, evidence and local transport foundation. Independent source/wheel/SBOM/checksum package built successfully (#53093655423); broader CI on the same commit was still running at last check. No live platform server or production federation. |
| [Huffman-Protocol](https://github.com/HuffmanMainNode/Huffman-Protocol) | Partial audit; local protocol registry/conformance/evidence tooling. Linux/Windows Python 3.11–3.13 and A2A matrix passed all eight jobs on exact head (#53086739793). Existing v0.1.0 prerelease has one ZIP asset requiring distribution review. |
| [Huffman-Cryptographic-Readiness-Kit](https://github.com/HuffmanMainNode/Huffman-Cryptographic-Readiness-Kit) | Apache-2.0 local cryptographic readiness discovery toolkit. Package build, tests, CLI smoke test, SBOM and checksums passed (#53094852286). Uses a SHA-256 Git object repository; release workflow downloads the exact branch/tag source archive instead of relying on SHA-1-only checkout. |
| [Agent-Gauntlet](https://github.com/HuffmanMainNode/Agent-Gauntlet) | Partial audit; local deterministic challenge/response evaluation and evidence tooling. Ubuntu Python 3.11–3.13 CI passed. Optional local command adapter is explicitly unsandboxed. |
| [Cui-Bono-Audit-Tool](https://github.com/HuffmanMainNode/Cui-Bono-Audit-Tool) | MIT-licensed local audit scanners, policy checks and evidence verification; code/documentation-only source bundle built (#53094448299), excluding legacy exploit/vault datasets pending provenance review. Linux/Windows security regression CI passed (#53087188029); legacy modules remain prototypes. |
| [Project_Lazarus_OSINT](https://github.com/HuffmanMainNode/Project_Lazarus_OSINT) | MIT-licensed experimental local public-disclosure research tool. Linux/Windows Python 3.10–3.13 matrix passed (#53087359749); code/documentation-only source bundle built (#53094451503), excluding database and current-record datasets pending provenance review. Publication authorization remains human-gated. |
| [Protocol-Helios](https://github.com/HuffmanMainNode/Protocol-Helios) | MIT-licensed offline public repository catalog and validator. Linux/Windows Python 3.11–3.13 matrix passed (#53087506914); scoped code/documentation bundle built (#53094454376), excluding report/data collections. Upstream status is not automatically confirmed. |
| [mesh-archivist-engine](https://github.com/HuffmanMainNode/mesh-archivist-engine) | Partial audit; local repository mesh tooling with POSIX file-locking dependency. Existing v1.0.0 has no assets; v1.0.1 publish attempt was rolled back because immutable-release verification failed. |
| [cas-xdp-supervisor](https://github.com/HuffmanMainNode/cas-xdp-supervisor) | MIT-licensed read-only Python supervisor prototype; source/documentation bundle built (#53094458255). No host enforcement or cross-component runtime is claimed. |
| [cas-threat-index](https://github.com/HuffmanMainNode/cas-threat-index) | Partial audit; offline artifact provenance and local trust-store verification prototype. |
| [posix-containment-kit](https://github.com/HuffmanMainNode/posix-containment-kit) | MIT-licensed POSIX-scoped containment prototype; source/documentation bundle built (#53094461889). Not a hardened security boundary. |
| [xdp-ingress-primitives](https://github.com/HuffmanMainNode/xdp-ingress-primitives) | MIT-licensed Linux XDP ingress primitive and Python rule tooling; source/documentation bundle built (#53094465332). Kernel enforcement claims require separate verification. |
| [canary-labyrinth-httpd](https://github.com/HuffmanMainNode/canary-labyrinth-httpd) | MIT-licensed local HTTP canary prototype with minimized event output; source/documentation bundle built (#53094473931). Not a production HTTP service. |

## Research, OSINT, and evidence projects

| Repository | Snapshot assessment |
|---|---|
| [OPEN-CAPABILITY-LAB](https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB) | Code-audited scaffold; Linux/Windows CI passed. No completed capability reconstruction claimed. |
| [OPEN-RESEARCH-GRID](https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID) | MIT-licensed local research registry/CLI. Linux/Windows Python 3.10–3.12 tests, source/wheel builds, Twine checks, and wheel smoke tests passed (#53092775185); source/wheel/SHA-256 artifact uploaded (`sha256:f67da4337e263bf9ede9f6fee680722a47b44657bdae3f155ecbe9a6b8cc031a`). No permanent GitHub Release yet. |
| [REVERSE-ENGINEERING-TARGETS](https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS) | MIT-licensed local target registry/validator. Linux/Windows Python 3.11–3.13 package build, Twine check, and wheel smoke tests passed (#53092778789); source/wheel/SHA-256 artifact uploaded (`sha256:95c34280bc54548b6e400e5f1a52314c1f75bfd0af58c966c44214f4b30c6695`). Version-tag CI trigger added; permanent GitHub Release not published. |
| [REVERSE-ENGINEER-EVERYTHING](https://github.com/HuffmanMainNode/REVERSE-ENGINEER-EVERYTHING) | MIT-licensed public campaign roadmap and target register; not a software runtime. Independently downloadable source/documentation bundle built (#53093511548). |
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
| [Project-Helios-US-Archive](https://github.com/HuffmanMainNode/Project-Helios-US-Archive) | MIT applies to original repository materials; release remains blocked pending provenance and redistribution-rights review for archived legal books and third-party source material. No universal archive package is published. |
| [Curated-Modern-OSINT-Tools](https://github.com/HuffmanMainNode/Curated-Modern-OSINT-Tools) | MIT-licensed catalog and submodule manifest; catalog-only archive built (#53094709242). External tool submodules are not vendored and retain their own licenses; this is not a universal bundle of those tools. |
| [Huffman-Public-Archive-Topology](https://github.com/HuffmanMainNode/Huffman-Public-Archive-Topology) | MIT-licensed public archive/topology documentation and scripts; source bundle built (#53094120621). |

## Distributed systems, ZERG, and mesh foundations

| Repository | Snapshot assessment |
|---|---|
| [OPEN-DISTRIBUTED-AGENT-FABRIC](https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC) | MIT-licensed architecture and operating model only; no integrated runtime. Independently downloadable source/documentation bundle built and checksum recorded (#53093505589). |
| [ZERG-TASK-CONTRACTS](https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS) | MIT-licensed strict JSON/schema and receipt validation, write-conflict analysis, and Rusty TOML import adapter. Adapter preserves scope/forbidden paths and budgets; no write/network/shell/secret grants; human approval required. Linux/Windows tests and package/SBOM/checksum build passed (#53096146388, #53096146418). |
| [ZERG-HIVE-CORE](https://github.com/HuffmanMainNode/ZERG-HIVE-CORE) | MIT-licensed local SQLite scheduler, leases, capability matching, queue aging, worker lifecycle, heartbeat health and signed receipt acceptance. Consumer-side test proves Rusty TOML → ZERG JSON contract → local Hive queue admission; Linux/Windows Python 3.11–3.13 tests and package build passed (#53096141860, #53096141899). No worker execution, authenticated federation or proof of competence. |
| [ZERG-RESOURCE-GOVERNOR](https://github.com/HuffmanMainNode/ZERG-RESOURCE-GOVERNOR) | MIT-licensed local process supervisor and resource policy. Linux/Windows CI and independent Python package/SBOM/checksum build passed (#53093479298). Windows hard CPU/memory Job Object enforcement remains absent. |
| [ZERG-AGENT-CONTINUITY-CENTER](https://github.com/HuffmanMainNode/ZERG-AGENT-CONTINUITY-CENTER) | MIT-licensed documentation/schema foundation; no executable continuity service. Independently downloadable source/documentation bundle built (#53093500969). |
| [ZERG-WORKER-KIT](https://github.com/HuffmanMainNode/ZERG-WORKER-KIT) | MIT-licensed declarative worker skill manifests and capability-evidence schema; schema tests and independently downloadable source bundle passed (#53093493330). No evidence store, cryptographic reviewer identity, or Hive integration. |
| [ZERG-SAFE-WORKSPACES](https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES) | MIT-licensed filtered contract-scoped Git workspaces, Docker deny-all network/read-only root/non-root image/scoped mounts/resource limits, patch export and scope/symlink audit. Pinned to the current ZERG Task Contracts adapter revision; Linux/Windows CI and independent package/SBOM/checksum build passed (#53095488894, #53095488872). Hosted CI mocks Docker; live daemon/adversarial escape tests and native Windows AppContainer/Linux Landlock backends remain open. |
| [ZERG-OBSERVATORY](https://github.com/HuffmanMainNode/ZERG-OBSERVATORY) | MIT-licensed append-only JSONL ledger, SHA-256 chain, SQLite projection, schema checks, idempotent append, tamper detection and concurrent append tests. CI and independent package/SBOM/checksum build passed (#53093482516). No distributed transport or independent security certification. |
| [ZERG-CODING-ECOSYSTEM](https://github.com/HuffmanMainNode/ZERG-CODING-ECOSYSTEM) | MIT-licensed registry and component map; independently downloadable source bundle built (#53093992892). No executable runtime test suite found in inspected tree. |
| [ZERG-STUDIO](https://github.com/HuffmanMainNode/ZERG-STUDIO) | MIT-licensed documentation and examples; independently downloadable source bundle built (#53094004226). |
| [ZERG-CODING-STANDARD](https://github.com/HuffmanMainNode/ZERG-CODING-STANDARD) | MIT-licensed standards, examples and scripts; documentation validation and source bundle passed (#53094005597). |
| [ZERG-CODING-MASTER](https://github.com/HuffmanMainNode/ZERG-CODING-MASTER) | MIT-licensed registry/schema documentation; documentation validation and source bundle passed (#53094011749). |
| [ZERG-FEEDBACK-ENGINE](https://github.com/HuffmanMainNode/ZERG-FEEDBACK-ENGINE) | MIT-licensed documentation/schema foundation; source bundle built (#53094023652); no executable runtime found in inspected tree. |
| [repo-mesh-blueprint](https://github.com/HuffmanMainNode/repo-mesh-blueprint) | Apache-2.0 mesh node contract and schema templates; source/documentation bundle built (#53094698037). Detailed runtime integration remains open. |
| [Multi-Agent-Swarm-Guardrails](https://github.com/HuffmanMainNode/Multi-Agent-Swarm-Guardrails) | Apache-2.0 portable safety contracts and reference enforcement. CI and independent package/SBOM/checksum workflow passed (#53094874342); this is a reference enforcement library, not a runtime sandbox by itself. |
| [-Open-Swarm](https://github.com/HuffmanMainNode/-Open-Swarm) | Inventory only / partial source review; detailed audit pending. |
| [Open-Swarm-ForkByHuffmanMainNode](https://github.com/HuffmanMainNode/Open-Swarm-ForkByHuffmanMainNode) | Fork-labelled repository; audit original upstream, fork delta, and license separately. |
| [tushka-swarm-collective-ForkByHuffmanMainNode](https://github.com/HuffmanMainNode/tushka-swarm-collective-ForkByHuffmanMainNode) | Fork-labelled repository; audit original upstream, fork delta, and license separately. |

## Portfolio, governance, community, and archive repositories

| Repository | Snapshot assessment |
|---|---|
| [HUFFMANMAINNODE-2027](https://github.com/HuffmanMainNode/HUFFMANMAINNODE-2027) | Public portfolio and status record. |
| [HuffmanMainNode](https://github.com/HuffmanMainNode/HuffmanMainNode) | Profile repository; MIT license and source bundle added (#53094089031). |
| [HuffmanMainNode-Initiative](https://github.com/HuffmanMainNode/HuffmanMainNode-Initiative) | MIT-licensed initiative documentation and scripts; license scope clarified, documentation validation and source bundle passed (#53094137228). Participating repositories retain their own licenses. |
| [GateSmashers](https://github.com/HuffmanMainNode/GateSmashers) | Independent movement/governance and generation documentation; MIT license and source bundle added (#53094075929). Runtime audit remains separate. |
| [GATECRASHERS-ORIGIN](https://github.com/HuffmanMainNode/GATECRASHERS-ORIGIN) | Historical project archive and lessons learned; MIT license and source bundle added (#53094082239). Archive/evidence provenance remains subject to source review. |
| [Happy-Halloween-2026](https://github.com/HuffmanMainNode/Happy-Halloween-2026) | MIT-licensed event/collection experiment; source bundle and collection manifest validation both passed (#53094099338, #53094099328). |
| [Halloween-OSINT-2026](https://github.com/HuffmanMainNode/Halloween-OSINT-2026) | Apache-2.0 OSINT project; independent Python package, SBOM, SHA-256 and clean-wheel smoke-test pipeline passed (#53094430583). |
| [Halloween2-OSINT-2026](https://github.com/HuffmanMainNode/Halloween2-OSINT-2026) | Empty or near-empty repository at snapshot; no capability claim. |
| [Halloween-2026OSINT](https://github.com/HuffmanMainNode/Halloween-2026OSINT) | MIT-licensed README/archive project; source bundle built (#53094112449). |
| [Coming-Soon-Project-AVI](https://github.com/HuffmanMainNode/Coming-Soon-Project-AVI) | MIT-licensed project manifest and OSINT guide; manifest validation and source bundle passed (#53094114128). |
| [OpenWorkSpace](https://github.com/HuffmanMainNode/OpenWorkSpace) | Inventory only; detailed source audit pending. |
| [bit-chat-Jibberlink](https://github.com/HuffmanMainNode/bit-chat-Jibberlink) | Archived/read-only Android application with public-domain terms in LICENSE.md. Existing release pipeline builds two unsigned replicas, compares APK/AAB bytes, and attests the verified outputs. Latest Android CI run was cancelled (#44985291151); prior successful Android CI #42694097175. No new release candidate can be prepared while the repository remains archived. |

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

| [Curated-Modern-OSINT-Tools](https://github.com/HuffmanMainNode/Curated-Modern-OSINT-Tools) | MIT-licensed catalog and submodule manifest; catalog-only archive built (#53094709242). External tool submodules are not vendored and retain their own licenses; this is not a universal bundle of those tools. |
| [Project-Helios-US-Archive](https://github.com/HuffmanMainNode/Project-Helios-US-Archive) | MIT applies to original repository materials; release remains blocked pending provenance and redistribution-rights review for archived legal books and third-party source material. No universal archive package is published. |
| [Huffman-Public-Archive-Topology](https://github.com/HuffmanMainNode/Huffman-Public-Archive-Topology) | MIT-licensed public archive/topology documentation and scripts; source bundle built (#53094120621). |
- [OIF-Cyber-Intelligence](https://github.com/HuffmanMainNode/OIF-Cyber-Intelligence)
- [OIF-Conformance-Lab](https://github.com/HuffmanMainNode/OIF-Conformance-Lab)
- [OIF-Collective-Intelligence](https://github.com/HuffmanMainNode/OIF-Collective-Intelligence)
- [OIF-Systems-Intelligence](https://github.com/HuffmanMainNode/OIF-Systems-Intelligence)
- [OIF-Model-Intelligence](https://github.com/HuffmanMainNode/OIF-Model-Intelligence)
| [Multi-Agent-Swarm-Guardrails](https://github.com/HuffmanMainNode/Multi-Agent-Swarm-Guardrails) | Apache-2.0 portable safety contracts and reference enforcement. CI and independent package/SBOM/checksum workflow passed (#53094874342); this is a reference enforcement library, not a runtime sandbox by itself. |
| [HuffmanMainNode-Initiative](https://github.com/HuffmanMainNode/HuffmanMainNode-Initiative) | MIT-licensed initiative documentation and scripts; license scope clarified, documentation validation and source bundle passed (#53094137228). Participating repositories retain their own licenses. |
| [XQC-ZERG-CODING-PROFILE](https://github.com/HuffmanMainNode/XQC-ZERG-CODING-PROFILE) | MIT-licensed coding profile, registry and schema templates; source bundle built (#53094206984). |
| [ZERG-FEEDBACK-ENGINE](https://github.com/HuffmanMainNode/ZERG-FEEDBACK-ENGINE) | MIT-licensed documentation/schema foundation; source bundle built (#53094023652); no executable runtime found in inspected tree. |
| [ZERG-OBSERVATORY](https://github.com/HuffmanMainNode/ZERG-OBSERVATORY) | MIT-licensed append-only JSONL ledger, SHA-256 chain, SQLite projection, schema checks, idempotent append, tamper detection and concurrent append tests. CI and independent package/SBOM/checksum build passed (#53093482516). No distributed transport or independent security certification. |
| [ZERG-CODING-ECOSYSTEM](https://github.com/HuffmanMainNode/ZERG-CODING-ECOSYSTEM) | MIT-licensed registry and component map; independently downloadable source bundle built (#53093992892). No executable runtime test suite found in inspected tree. |
| [ZERG-STUDIO](https://github.com/HuffmanMainNode/ZERG-STUDIO) | MIT-licensed documentation and examples; independently downloadable source bundle built (#53094004226). |
| [ZERG-CODING-STANDARD](https://github.com/HuffmanMainNode/ZERG-CODING-STANDARD) | MIT-licensed standards, examples and scripts; documentation validation and source bundle passed (#53094005597). |
| [ZERG-CODING-MASTER](https://github.com/HuffmanMainNode/ZERG-CODING-MASTER) | MIT-licensed registry/schema documentation; documentation validation and source bundle passed (#53094011749). |
| [ZERG-SAFE-WORKSPACES](https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES) | MIT-licensed filtered contract-scoped Git workspaces, Docker deny-all network/read-only root/non-root image/scoped mounts/resource limits, patch export and scope/symlink audit. Pinned to the current ZERG Task Contracts adapter revision; Linux/Windows CI and independent package/SBOM/checksum build passed (#53095488894, #53095488872). Hosted CI mocks Docker; live daemon/adversarial escape tests and native Windows AppContainer/Linux Landlock backends remain open. |
- [OpenWorkSpace](https://github.com/HuffmanMainNode/OpenWorkSpace)
| [bit-chat-Jibberlink](https://github.com/HuffmanMainNode/bit-chat-Jibberlink) | Android application with public-domain terms in LICENSE.md. Existing release pipeline builds two unsigned replicas, compares APK/AAB bytes, and attests the verified outputs. Latest Android CI run was cancelled (#44985291151); prior successful Android CI #42694097175. A new tagged release build has not been run. |
| [Coming-Soon-Project-AVI](https://github.com/HuffmanMainNode/Coming-Soon-Project-AVI) | MIT-licensed project manifest and OSINT guide; manifest validation and source bundle passed (#53094114128). |
| [Happy-Halloween-2026](https://github.com/HuffmanMainNode/Happy-Halloween-2026) | MIT-licensed event/collection experiment; source bundle and collection manifest validation both passed (#53094099338, #53094099328). |
| [Halloween-OSINT-2026](https://github.com/HuffmanMainNode/Halloween-OSINT-2026) | Apache-2.0 OSINT project; independent Python package, SBOM, SHA-256 and clean-wheel smoke-test pipeline passed (#53094430583). |
- [Halloween2-OSINT-2026](https://github.com/HuffmanMainNode/Halloween2-OSINT-2026)
| [Halloween-2026OSINT](https://github.com/HuffmanMainNode/Halloween-2026OSINT) | MIT-licensed README/archive project; source bundle built (#53094112449). |

## Maintenance rule

Every future portfolio update must record the exact repository head, workflow run, supported OS/Python matrix, release/tag state, and known limitations. Do not copy a passing run from an older commit to imply the current head is green. Do not describe a repository as a runtime unless source code and tests demonstrate that runtime.


## Release package audit — 2027-01-01

The following main-branch workflows produced downloadable Actions artifacts. These are verified build artifacts, not permanent GitHub Releases; Actions retention is time-limited.

| Repository | Verified run | Distribution | Artifact digest |
|---|---:|---|---|
| [HUFFMAN-LINUX-BASE-CAMP](https://github.com/HuffmanMainNode/HUFFMAN-LINUX-BASE-CAMP) | Apache-2.0 Ubuntu/Debian workstation installer with five profiles; Rusty strict TOML subset validation and local agent/team/task templates; optional ZERG Task Contracts adapter export. Linux/Windows Rust tests, installer and manifest checks passed on exact commit `698c2c610dea792898920d8f03166cd972b943a6` (#53095350471); Linux/Windows x86-64 Rusty packages built (#53095350462). Full TOML 1.0 and live agent execution remain open. |
| [OPEN-RESEARCH-GRID](https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID) | [53093604422](https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID/actions/runs/53093604422) | Python sdist, wheel, SHA-256 | `sha256:99c1eca243aeaca6e8157bca6884867309f4dbede757aec6611cd25d8c28c935` |
| [REVERSE-ENGINEERING-TARGETS](https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS) | [53093790403](https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS/actions/runs/53093790403) | Python sdist, wheel, SHA-256 | `sha256:dcb05553a4fa5c47e79b1909cbfd2afcc7e4f693f3c24f72318e2519c609df93` |
| [OPEN-CAPABILITY-LAB](https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB) | [53093462612](https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB/actions/runs/53093462612) | Python package, SBOM, SHA-256 | `sha256:2e4e69751bd3b07f6c62aa5db73d87b8e741912f56479fad820d528447e5b763` |
| [Huffman-Defensive-Intelligence](https://github.com/HuffmanMainNode/Huffman-Defensive-Intelligence) | [53093466584](https://github.com/HuffmanMainNode/Huffman-Defensive-Intelligence/actions/runs/53093466584) | Python package, SBOM, SHA-256 | `sha256:edfe6c2a5063c976969b3c5176665b9379b12737384035b48a7cfe79c5a5b6ba` |
| [Open-Intelligence-Exchange](https://github.com/HuffmanMainNode/Open-Intelligence-Exchange) | [53093655423](https://github.com/HuffmanMainNode/Open-Intelligence-Exchange/actions/runs/53093655423) | Python package, SBOM, SHA-256 | `sha256:2f95959256ab3e4de387e17cb75ef9e55e5169036a79ca45c240ee5f8a49dd69` |
| [ZERG-TASK-CONTRACTS](https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS) | MIT-licensed strict JSON/schema and receipt validation, write-conflict analysis, and Rusty TOML import adapter. Adapter preserves scope/forbidden paths and budgets; no write/network/shell/secret grants; human approval required. Linux/Windows tests and package/SBOM/checksum build passed (#53096146388, #53096146418). |
| [ZERG-TASK-CONTRACTS](https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS) | MIT-licensed strict JSON/schema and receipt validation, write-conflict analysis, and Rusty TOML import adapter. Adapter preserves scope/forbidden paths and budgets; no write/network/shell/secret grants; human approval required. Linux/Windows tests and package/SBOM/checksum build passed (#53096146388, #53096146418). |
| [ZERG-HIVE-CORE](https://github.com/HuffmanMainNode/ZERG-HIVE-CORE) | MIT-licensed local SQLite scheduler, leases, capability matching, queue aging, worker lifecycle, heartbeat health and signed receipt acceptance. Consumer-side test proves Rusty TOML → ZERG JSON contract → local Hive queue admission; Linux/Windows Python 3.11–3.13 tests and package build passed (#53096141860, #53096141899). No worker execution, authenticated federation or proof of competence. |
| [ZERG-RESOURCE-GOVERNOR](https://github.com/HuffmanMainNode/ZERG-RESOURCE-GOVERNOR) | [53093479298](https://github.com/HuffmanMainNode/ZERG-RESOURCE-GOVERNOR/actions/runs/53093479298) | Python package, SBOM, SHA-256 | `sha256:cd33877cb39313909baa61efd926369e40984381e0f57043d94d28f4ec3e39e1` |
| [ZERG-OBSERVATORY](https://github.com/HuffmanMainNode/ZERG-OBSERVATORY) | [53093482516](https://github.com/HuffmanMainNode/ZERG-OBSERVATORY/actions/runs/53093482516) | Python package, SBOM, SHA-256 | `sha256:984489122adafe6d55f2a881e7799757f64e201e7157564fee8eeaf4cebd2720` |
| [ZERG-SAFE-WORKSPACES](https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES) | MIT-licensed filtered contract-scoped Git workspaces, Docker deny-all network/read-only root/non-root image/scoped mounts/resource limits, patch export and scope/symlink audit. Pinned to the current ZERG Task Contracts adapter revision; Linux/Windows CI and independent package/SBOM/checksum build passed (#53095488894, #53095488872). Hosted CI mocks Docker; live daemon/adversarial escape tests and native Windows AppContainer/Linux Landlock backends remain open. |
| [Huffman-Cyber-Observatory](https://github.com/HuffmanMainNode/Huffman-Cyber-Observatory) | [53085888677](https://github.com/HuffmanMainNode/Huffman-Cyber-Observatory/actions/runs/53085888677) | Reproducible Python package, provenance attestations, SHA-256 | `sha256:e274fa79798f4549b213f967dc29555f4b476790101e4a7cd91d5baed8d06a9a` |
| [ZERG-WORKER-KIT](https://github.com/HuffmanMainNode/ZERG-WORKER-KIT) | [53093493330](https://github.com/HuffmanMainNode/ZERG-WORKER-KIT/actions/runs/53093493330) | Source/documentation archive, SHA-256 | `sha256:b27203ccf6183cc927fcf0760e4f7dc8d7d1cacd75784052a4cd7fe27802e47d` |
| [ZERG-AGENT-CONTINUITY-CENTER](https://github.com/HuffmanMainNode/ZERG-AGENT-CONTINUITY-CENTER) | [53093500969](https://github.com/HuffmanMainNode/ZERG-AGENT-CONTINUITY-CENTER/actions/runs/53093500969) | Source/documentation archive, SHA-256 | `sha256:938f2b71f6817c29967b16e9639ae87cc7ae17c1e2966a589a6dfe04ce4c1e80` |
| [OPEN-DISTRIBUTED-AGENT-FABRIC](https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC) | [53093505589](https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC/actions/runs/53093505589) | Source/documentation archive, SHA-256 | `sha256:b5a49841e75cb6339c13efc6e612b553b9dc2a9fda8d311b26e2044957b590b1` |
| [Huffman-Reverse-Intelligence](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence) | [53093504495](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence/actions/runs/53093504495) | Source/documentation archive, SHA-256 | `sha256:8c000122e4fa515e0acec7e076ef31ca44ebc13dd88cd4b93e68b71da956fe28` |
| [REVERSE-ENGINEER-EVERYTHING](https://github.com/HuffmanMainNode/REVERSE-ENGINEER-EVERYTHING) | [53093511548](https://github.com/HuffmanMainNode/REVERSE-ENGINEER-EVERYTHING/actions/runs/53093511548) | Source/documentation archive, SHA-256 | `sha256:37a5c178539e947669625826b63d8f3d63a47eeb25d9f8e880cfa3c3027ad627` |

| [ZERG-CODING-ECOSYSTEM](https://github.com/HuffmanMainNode/ZERG-CODING-ECOSYSTEM) | [53093992892](https://github.com/HuffmanMainNode/ZERG-CODING-ECOSYSTEM/actions/runs/53093992892) | Source/documentation archive, SHA-256 | `sha256:d95b31f3d9c92b951121f593dcbc170aec4875299168fb420f4a2e3634be30be` |
| [ZERG-STUDIO](https://github.com/HuffmanMainNode/ZERG-STUDIO) | [53094004226](https://github.com/HuffmanMainNode/ZERG-STUDIO/actions/runs/53094004226) | Source/documentation archive, SHA-256 | `sha256:49cf87fe11c3ee536869c4ef77179753b67d1cfa83fad71fe2f96d5eb8f1a8ce` |
| [ZERG-CODING-STANDARD](https://github.com/HuffmanMainNode/ZERG-CODING-STANDARD) | [53094005597](https://github.com/HuffmanMainNode/ZERG-CODING-STANDARD/actions/runs/53094005597) | Source/documentation archive, SHA-256 | `sha256:79d7c4f71a2de33b178ec39d0e529043d47f8b9d0ead96bf6b7579da5838c890` |
| [ZERG-CODING-MASTER](https://github.com/HuffmanMainNode/ZERG-CODING-MASTER) | [53094011749](https://github.com/HuffmanMainNode/ZERG-CODING-MASTER/actions/runs/53094011749) | Source/documentation archive, SHA-256 | `sha256:75a1779e5e31997bc1f95e85020f3da8256cb3c992ff18c609ce5b35247ea326` |
| [ZERG-FEEDBACK-ENGINE](https://github.com/HuffmanMainNode/ZERG-FEEDBACK-ENGINE) | [53094023652](https://github.com/HuffmanMainNode/ZERG-FEEDBACK-ENGINE/actions/runs/53094023652) | Source/documentation archive, SHA-256 | `sha256:347d5b9722c470538605c047a0238b3c27123e7c77564b021c21ae8ded80dee5` |
| [GateSmashers](https://github.com/HuffmanMainNode/GateSmashers) | [53094075929](https://github.com/HuffmanMainNode/GateSmashers/actions/runs/53094075929) | Source/documentation archive, SHA-256 | `sha256:efc717a400ea681826524a6e294db146648c68816b244637163763cc81d33b45` |
| [GATECRASHERS-ORIGIN](https://github.com/HuffmanMainNode/GATECRASHERS-ORIGIN) | [53094082239](https://github.com/HuffmanMainNode/GATECRASHERS-ORIGIN/actions/runs/53094082239) | Source/documentation archive, SHA-256 | `sha256:f37301e85d8492ae4cb95f71e2bb1ac652d06dc460b467f2532eb04d2b4786ff` |
| [HuffmanMainNode](https://github.com/HuffmanMainNode/HuffmanMainNode) | [53094089031](https://github.com/HuffmanMainNode/HuffmanMainNode/actions/runs/53094089031) | Source/documentation archive, SHA-256 | `sha256:f2a2d18f6d31a09b0c386f95df953bdda46c863eb580103956ec8cfd99c33a0a` |
| [Happy-Halloween-2026](https://github.com/HuffmanMainNode/Happy-Halloween-2026) | MIT-licensed event/collection experiment; source bundle and collection manifest validation both passed (#53094099338, #53094099328). |
| [Halloween-2026OSINT](https://github.com/HuffmanMainNode/Halloween-2026OSINT) | [53094112449](https://github.com/HuffmanMainNode/Halloween-2026OSINT/actions/runs/53094112449) | Source/documentation archive, SHA-256 | `sha256:4885a17e71150198ac477116619d90e26f89be14f6237f78522da7c047fa02cb` |
| [Coming-Soon-Project-AVI](https://github.com/HuffmanMainNode/Coming-Soon-Project-AVI) | MIT-licensed project manifest and OSINT guide; manifest validation and source bundle passed (#53094114128). |
| [Huffman-Public-Archive-Topology](https://github.com/HuffmanMainNode/Huffman-Public-Archive-Topology) | MIT-licensed public archive/topology documentation and scripts; source bundle built (#53094120621). |
| [HuffmanMainNode-Initiative](https://github.com/HuffmanMainNode/HuffmanMainNode-Initiative) | [53094137228](https://github.com/HuffmanMainNode/HuffmanMainNode-Initiative/actions/runs/53094137228) | Source/documentation archive, SHA-256 | `sha256:81710ab1072a56a2dc96ea660a864584fa8024aa0e7634002db3bad88cd57ca2` |
| [XQC-ZERG-CODING-PROFILE](https://github.com/HuffmanMainNode/XQC-ZERG-CODING-PROFILE) | [53094206984](https://github.com/HuffmanMainNode/XQC-ZERG-CODING-PROFILE/actions/runs/53094206984) | Source/documentation archive, SHA-256 | `sha256:89a3fdbb3b0c40f5c1192483012ab66c48a3785c45209eb5167ccc70c4668ac9` |

| [Open-Intelligence-Fabric](https://github.com/HuffmanMainNode/Open-Intelligence-Fabric) | [53094533686](https://github.com/HuffmanMainNode/Open-Intelligence-Fabric/actions/runs/53094533686) | Python package, SBOM, SHA-256 | `sha256:3d7368b8ce1e07601c1fa6b745220e8160770670fcadc9d29e4a5a4014fd70a7` |
| [OIF-Research-Observatory](https://github.com/HuffmanMainNode/OIF-Research-Observatory) | [53094537992](https://github.com/HuffmanMainNode/OIF-Research-Observatory/actions/runs/53094537992) | Python package, SBOM, SHA-256 | `sha256:d72df91327bfe4d5bc3871102246bb17744de0b11120fa42db5923ec973b1fa7` |
| [OIF-Cognitive-Systems](https://github.com/HuffmanMainNode/OIF-Cognitive-Systems) | [53094540984](https://github.com/HuffmanMainNode/OIF-Cognitive-Systems/actions/runs/53094540984) | Python package, SBOM, SHA-256 | `sha256:56d09b81b33d8208276ac88fa7cbbbdb84146cfade915a932b20089a05f4ae5a` |
| [OI-Swarm-Intelligence](https://github.com/HuffmanMainNode/OI-Swarm-Intelligence) | [53094545845](https://github.com/HuffmanMainNode/OI-Swarm-Intelligence/actions/runs/53094545845) | Python package, SBOM, SHA-256 | `sha256:352a20a0a3cab9a476a34696bcbd1bac749474333b6478ff91d95f65bf69ff04` |
| [OIF-AI-Security](https://github.com/HuffmanMainNode/OIF-AI-Security) | [53094549620](https://github.com/HuffmanMainNode/OIF-AI-Security/actions/runs/53094549620) | Python package, SBOM, SHA-256 | `sha256:a85c8583f332f9c63c1dca24d13ef7d51fcefcec4695fb7119db3409f65a72f3` |
| [OIF-Cyber-Intelligence](https://github.com/HuffmanMainNode/OIF-Cyber-Intelligence) | [53094553305](https://github.com/HuffmanMainNode/OIF-Cyber-Intelligence/actions/runs/53094553305) | Python package, SBOM, SHA-256 | `sha256:e927d37a8c83e5c1468201ca0b1d2596cf987280311981bbc30a3e52e97c3341` |
| [OIF-Conformance-Lab](https://github.com/HuffmanMainNode/OIF-Conformance-Lab) | [53094557323](https://github.com/HuffmanMainNode/OIF-Conformance-Lab/actions/runs/53094557323) | Python package, SBOM, SHA-256 | `sha256:7b1cb486d3da8b580c797759fd87f40cddc3029ff11bccbc8a517a760fadb558` |
| [OIF-Collective-Intelligence](https://github.com/HuffmanMainNode/OIF-Collective-Intelligence) | [53094561627](https://github.com/HuffmanMainNode/OIF-Collective-Intelligence/actions/runs/53094561627) | Python package, SBOM, SHA-256 | `sha256:a6b99b193a3d978834871c2acf6b5d096771d4064930834878d47ad29b74efcc` |
| [OIF-Systems-Intelligence](https://github.com/HuffmanMainNode/OIF-Systems-Intelligence) | [53094565542](https://github.com/HuffmanMainNode/OIF-Systems-Intelligence/actions/runs/53094565542) | Python package, SBOM, SHA-256 | `sha256:c2d5fbf161a85d17a6cedebc2f68a4a8e434312992a1033452aad88a8f466ad6` |
| [OIF-Model-Intelligence](https://github.com/HuffmanMainNode/OIF-Model-Intelligence) | [53094568935](https://github.com/HuffmanMainNode/OIF-Model-Intelligence/actions/runs/53094568935) | Python package, SBOM, SHA-256 | `sha256:d54abab789e861e4556a0a274762440b159e57e15b6e39b7df8f89ac5f21a321` |
| [cas-threat-index](https://github.com/HuffmanMainNode/cas-threat-index) | [53094627244](https://github.com/HuffmanMainNode/cas-threat-index/actions/runs/53094627244) | Python package, SBOM, SHA-256 | `sha256:6329697a0b13a4850b98910fdd2098090c097990a2059fdb08fa87723901a9b4` |
| [Halloween-OSINT-2026](https://github.com/HuffmanMainNode/Halloween-OSINT-2026) | Apache-2.0 OSINT project; independent Python package, SBOM, SHA-256 and clean-wheel smoke-test pipeline passed (#53094430583). |
| [Agent-Gauntlet](https://github.com/HuffmanMainNode/Agent-Gauntlet) | [53094379070](https://github.com/HuffmanMainNode/Agent-Gauntlet/actions/runs/53094379070) | Python package, SBOM, SHA-256 | `sha256:0365c8411f1db5d5124b77bf0d7e60f7a9eaf1bf3b2273ea30358c73dd81c252` |
| [mesh-archivist-engine](https://github.com/HuffmanMainNode/mesh-archivist-engine) | [53094382641](https://github.com/HuffmanMainNode/mesh-archivist-engine/actions/runs/53094382641) | Python package, SBOM, SHA-256 | `sha256:bba0104b9a94923593a65e5d174378c0054dc0d5e030d3dc68fc24d754cf4cc9` |
| [OpenWorkSpace](https://github.com/HuffmanMainNode/OpenWorkSpace) | [53094385880](https://github.com/HuffmanMainNode/OpenWorkSpace/actions/runs/53094385880) | Python package, SBOM, SHA-256 | `sha256:a13b136aa21c090eadd9432a4925d11ed203bcb4fe5cdc1457eec8e0f6768534` |
| [Cui-Bono-Audit-Tool](https://github.com/HuffmanMainNode/Cui-Bono-Audit-Tool) | MIT-licensed local audit scanners, policy checks and evidence verification; code/documentation-only source bundle built (#53094448299), excluding legacy exploit/vault datasets pending provenance review. Linux/Windows security regression CI passed (#53087188029); legacy modules remain prototypes. |
| [Project_Lazarus_OSINT](https://github.com/HuffmanMainNode/Project_Lazarus_OSINT) | MIT-licensed experimental local public-disclosure research tool. Linux/Windows Python 3.10–3.13 matrix passed (#53087359749); code/documentation-only source bundle built (#53094451503), excluding database and current-record datasets pending provenance review. Publication authorization remains human-gated. |
| [Protocol-Helios](https://github.com/HuffmanMainNode/Protocol-Helios) | MIT-licensed offline public repository catalog and validator. Linux/Windows Python 3.11–3.13 matrix passed (#53087506914); scoped code/documentation bundle built (#53094454376), excluding report/data collections. Upstream status is not automatically confirmed. |
| [cas-xdp-supervisor](https://github.com/HuffmanMainNode/cas-xdp-supervisor) | MIT-licensed read-only Python supervisor prototype; source/documentation bundle built (#53094458255). No host enforcement or cross-component runtime is claimed. |
| [posix-containment-kit](https://github.com/HuffmanMainNode/posix-containment-kit) | MIT-licensed POSIX-scoped containment prototype; source/documentation bundle built (#53094461889). Not a hardened security boundary. |
| [xdp-ingress-primitives](https://github.com/HuffmanMainNode/xdp-ingress-primitives) | MIT-licensed Linux XDP ingress primitive and Python rule tooling; source/documentation bundle built (#53094465332). Kernel enforcement claims require separate verification. |
| [canary-labyrinth-httpd](https://github.com/HuffmanMainNode/canary-labyrinth-httpd) | MIT-licensed local HTTP canary prototype with minimized event output; source/documentation bundle built (#53094473931). Not a production HTTP service. |
| [Curated-Modern-OSINT-Tools](https://github.com/HuffmanMainNode/Curated-Modern-OSINT-Tools) | MIT-licensed catalog and submodule manifest; catalog-only archive built (#53094709242). External tool submodules are not vendored and retain their own licenses; this is not a universal bundle of those tools. |
| [repo-mesh-blueprint](https://github.com/HuffmanMainNode/repo-mesh-blueprint) | Apache-2.0 mesh node contract and schema templates; source/documentation bundle built (#53094698037). Detailed runtime integration remains open. |
| [Huffman-Cryptographic-Readiness-Kit](https://github.com/HuffmanMainNode/Huffman-Cryptographic-Readiness-Kit) | [53094852286](https://github.com/HuffmanMainNode/Huffman-Cryptographic-Readiness-Kit/actions/runs/53094852286) | Python package, SBOM, SHA-256 (GitHub archive API source fetch for SHA-256 Git repository) | `sha256:af15f0204f3f6ba55adcdc60fac8cfafb6e4e76657e79dac94f99db6e35f7279` |
| [Multi-Agent-Swarm-Guardrails](https://github.com/HuffmanMainNode/Multi-Agent-Swarm-Guardrails) | [53094874342](https://github.com/HuffmanMainNode/Multi-Agent-Swarm-Guardrails/actions/runs/53094874342) | Python package, SBOM, SHA-256 | `sha256:e1085e5461675e1c80af65d69720d800f0488d1c902fc2ad2238ab68f949e7b2` |
Base Camp's Linux/Windows Rusty binary packages were built and verified on exact commit `6b0a5a81c4dd56b00ca17a73a326d4f25c319514` (#53093741920). Huffman Protocol retains its experimental v0.1.0 prerelease; its current release asset is a ZIP containing the Python distributions and checksum manifest. No new permanent releases have been published in this pass.

## Licensing audit — 2027-01-01

MIT root licenses have been committed to OPEN-RESEARCH-GRID, REVERSE-ENGINEERING-TARGETS, REVERSE-ENGINEER-EVERYTHING, OPEN-DISTRIBUTED-AGENT-FABRIC, Huffman-Reverse-Intelligence, ZERG-TASK-CONTRACTS, ZERG-HIVE-CORE, ZERG-RESOURCE-GOVERNOR, ZERG-OBSERVATORY, ZERG-SAFE-WORKSPACES, ZERG-WORKER-KIT, ZERG-AGENT-CONTINUITY-CENTER, ZERG-CODING-ECOSYSTEM, ZERG-STUDIO, ZERG-CODING-STANDARD, ZERG-CODING-MASTER, ZERG-FEEDBACK-ENGINE, GateSmashers, GATECRASHERS-ORIGIN, HuffmanMainNode, Happy-Halloween-2026, Halloween-2026OSINT, Coming-Soon-Project-AVI, Huffman-Public-Archive-Topology, HuffmanMainNode-Initiative, and XQC-ZERG-CODING-PROFILE. MIT package metadata was added to Python packages where applicable.

Existing Apache-2.0, MIT and GPL-3.0 licenses were preserved. The OIF repositories declare Apache-2.0 in their LICENSE files and Python package metadata; the multi-agent guardrails, cryptographic readiness kit, agent gauntlet, mesh archivist, Base Camp and Huffman Protocol retain their existing Apache-2.0 terms. OpenWorkSpace is Apache-2.0; bit-chat-Jibberlink declares public-domain terms in LICENSE.md. Other audited Apache-2.0 and MIT projects retain their existing terms. Empty repositories have no release package or license requirement until original content is added.

This establishes repository-level license declarations for these original projects, not a completed third-party provenance audit. Dependencies, copied code, examples, data, and upstream components must retain their original license obligations and notices. Forks must not be blanket-relicensed.
