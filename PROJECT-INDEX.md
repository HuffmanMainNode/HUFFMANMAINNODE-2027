# Project Index

This is the public directory of projects associated with the 2027 HuffmanMainNode program. A listing does not imply operational readiness. Follow each source repository for implementation details and release evidence. See [PORTFOLIO-INVENTORY](PORTFOLIO-INVENTORY.md) for the broader public account snapshot and per-repository audit coverage. Release packaging and publication gates are defined in [UNIVERSAL-RELEASE-STANDARD.md](UNIVERSAL-RELEASE-STANDARD.md).

## Status definitions

| Status | Meaning |
|---|---|
| PLANNED | Accepted for consideration; implementation has not begun. |
| IN DEVELOPMENT | Implementation work is underway. |
| TESTING | Implementation exists and is undergoing validation. |
| VERIFIED | Defined acceptance criteria have passed and evidence is recorded. |
| RELEASED | A versioned public release is available. |
| MAINTENANCE | Released software is receiving fixes or compatibility updates. |

## Registered projects

### 1. OPEN-CAPABILITY-LAB
- **Repository:** https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB
- **Category:** Research tooling / developer infrastructure
- **Purpose:** Provide a reusable, Linux-first workflow for investigating documented capabilities and independently implementing, testing, benchmarking, and releasing legitimate open alternatives.
- **Known implementation:** Python package and CLI scaffold with dossier creation and structural validation commands.
- **Evidence:** Linux + Windows matrix passed all six jobs across Python 3.11–3.13; independent source/wheel, SBOM and checksum package built and installed successfully: https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB/actions/runs/53093462612
- **License:** MIT.
- **Status:** IN DEVELOPMENT
- **Not yet claimed:** A completed target capability reconstruction, production readiness, or equivalence to any proprietary product.
- **Next milestone:** Select and document a first concrete capability target with evidence, licensing review, a capability contract, and acceptance criteria.

### 2. REVERSE-ENGINEER-EVERYTHING
- **Repository:** https://github.com/HuffmanMainNode/REVERSE-ENGINEER-EVERYTHING
- **Category:** Campaign roadmap / public target register
- **Purpose:** Public campaign mandate and roadmap for identifying and developing open alternatives.
- **License:** MIT.
- **Distribution:** Independently downloadable source/documentation bundle built: https://github.com/HuffmanMainNode/REVERSE-ENGINEER-EVERYTHING/actions/runs/53093511548
- **Status:** IN DEVELOPMENT
- **Note:** This is a campaign coordination repository, not a software capability release.


### 3. OPEN-RESEARCH-GRID
- **Repository:** https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID
- **Category:** Research tooling / evidence-driven capability investigation
- **Purpose:** Linux-first research workflow for identifying technology targets, studying public knowledge, mapping capabilities, and validating independent implementations.
- **Known implementation:** Python package and CLI with bounded (1 MiB) JSON record reads, duplicate-key rejection, final-component no-follow open where supported, regular-file and modification checks, strict HTTP(S) URL parsing, and automated tests.
- **Latest CI evidence:** Linux + Windows Python 3.10–3.12 matrix, package build, Twine check, and wheel install smoke tests passed: https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID/actions/runs/53093604422
- **License:** MIT (root LICENSE and package metadata committed).
- **Distribution:** Source and wheel artifacts plus SHA-256 manifest built and uploaded; no permanent GitHub Release published yet.
- **Status:** IN DEVELOPMENT
- **Not yet claimed:** A complete reverse-engineering suite or production-ready universal analysis platform.

### 4. REVERSE-ENGINEERING-TARGETS
- **Repository:** https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS
- **Category:** Target registry / research operations
- **Purpose:** Structured records for authorized reverse-engineering targets, evidence, scope, and research status.
- **Known implementation:** Local JSON registry validator and CLI with descriptor-based bounded reads, final-component no-follow open where supported, regular-file and modification checks, duplicate-key rejection, and symlink refusal.
- **Latest CI evidence:** Linux + Windows Python 3.11–3.13 matrix, package build, Twine check, and wheel install smoke tests passed: https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS/actions/runs/53107451663
- **License:** MIT (root LICENSE and package metadata committed).
- **Distribution:** Source and wheel artifacts plus SHA-256 manifest built and uploaded; no permanent GitHub Release published yet.
- **Status:** IN DEVELOPMENT
- **Not yet claimed:** Automated collection, target scanning, source authenticity verification, or a multi-user service.

### 5. OPEN-DISTRIBUTED-AGENT-FABRIC
- **Repository:** https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC
- **Category:** Distributed systems / agent infrastructure
- **Purpose:** Architecture for independently operated nodes and policy-controlled distributed task execution.
- **Known implementation:** Public architecture, protocol, threat-model, post-quantum strategy, roadmap, and ecosystem review documentation.
- **License:** MIT.
- **Distribution:** Source/documentation bundle built: https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC/actions/runs/53093505589. Added an enterprise open-development-team operating model covering specialist work cells, human/agent identity boundaries, fair workload allocation, cooldown/maintenance, independent review, DevOps evidence gates, and approval-gated Discord, Telegram, and X adapters. OIX has a bounded, untrusted community-message normalizer, Discord Ed25519/Telegram secret-token/X HMAC-CRC verification primitives, and a local SQLite review inbox that never grants execution authority; no live platform server or bot adapter is implemented.
- **Status:** IN DEVELOPMENT — architecture and documentation only; no operational runtime, team scheduler, social adapters, or node-to-node execution is released. An MIT license is now present at the repository root; operational implementation remains architecture-only.
- **Next milestone:** Consolidate the existing ZERG contracts, Hive scheduler, Resource Governor, Observatory, OIX, and Open-Swarm interfaces; implement a tested roster and fair scheduler without creating a duplicate orchestration stack.
- **Not yet claimed:** A functioning decentralized swarm, production security, or post-quantum implementation.

### 6. HUFFMAN REVERSE INTELLIGENCE (HRI)
- **Repository:** https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence
- **Category:** Reverse-engineering workbench / binary analysis
- **Purpose:** Local-first, evidence-driven analysis workbench for authorized software, binary, firmware, protocol, and technical-artifact research.
- **Public implementation:** Alpha artifact-intake implementation merged in PR #4, merge commit `9d1b434e7da3308b321266643e020202caf6b936`.
- **Implemented:** bounded read-only artifact intake, streaming SHA-256, ELF32/ELF64 metadata, PE32/PE32+ metadata, Python CLI and versioned JSON manifests; tests, SBOM and third-party license collection.
- **License:** Apache-2.0 on public main; third-party dependencies retain their own licenses and notices.
- **Validation:** PR CI run #53106678375 and post-merge run #53106990676 passed. Package/reproducibility run #53107992171 passed on exact commit `0cd42f70e16482463a06de11a72d1e1194aeae50`: Ubuntu, Windows, supply-chain, and byte-identical wheel jobs all passed; validation packages and SBOM were generated. The subsequent documentation update also passed the full same matrix on exact commit `54c4fa0ce70b52cac3498a81a857c483115139f5` in run #53108338736.
- **Status:** PRE-ALPHA — public artifact-intake foundation, not a complete reverse-engineering engine. No versioned release is published.
- **Next engineering gate:** Capstone selected for a feature-gated instruction-decoder spike; not yet integrated. See [decoder evaluation](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence/blob/main/docs/DECODER-ENGINE-EVALUATION.md).
- **Not yet claimed:** disassembly, function recovery, xrefs, CFG, decompilation, dynamic analysis, sandboxing, universal format coverage, Ghidra/IDA equivalence, or benchmark superiority.
- **Research target:** [T-0002 accessible multi-engine binary analysis workbench](https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS/blob/main/docs/T-0002-BINARY-ANALYSIS-WORKBENCH.md).

### 7. HUFFMAN DEFENSIVE INTELLIGENCE (HDI)
- **Repository:** https://github.com/HuffmanMainNode/Huffman-Defensive-Intelligence
- **Category:** Local evidence integration / defensive intelligence
- **Purpose:** Normalize and validate evidence from independent project adapters and persist it through auditable local journals.
- **Known implementation:** Versioned event envelopes, source adapters, JSONL and SQLite journals, transactional outbox/leases, OIX authenticated ingress, and Open-Swarm import paths. Adapters do not independently fetch upstream data; OIX signature verification and trust-store boundaries remain explicit.
- **Latest CI evidence:** Linux + Windows Python 3.11–3.13 matrix passed all six jobs: https://github.com/HuffmanMainNode/Huffman-Defensive-Intelligence/actions/runs/53085502108
- **Status:** IN DEVELOPMENT
- **Not yet claimed:** WAN transport, distributed consensus, production PKI, automatic peer trust, or an independent security audit.

### 8. OPEN INTELLIGENCE EXCHANGE (OIX)
- **Repository:** https://github.com/HuffmanMainNode/Open-Intelligence-Exchange
- **Category:** Agent identity / signed messaging / evidence exchange protocol
- **Purpose:** Local protocol primitives for independent agents and operators to exchange signed capability, task, result, and evidence messages with explicit trust and permission boundaries.
- **Known implementation:** Ed25519 agent identity and signed cards/messages, restricted canonical JSON, optional X25519/HKDF/ChaCha20-Poly1305 envelopes, one-time prekeys, replay controls, SQLite peer-key/discovery stores, mutual-TLS transport, bounded peer exchange, an independent two-process loopback demonstration, a bounded Discord/Telegram/X community-message normalizer that always marks inbound records untrusted and review-required, and reusable Discord/Telegram/X webhook verification primitives.
- **Latest prior CI evidence:** Linux + Windows Python 3.11–3.13 matrix passed all six jobs: https://github.com/HuffmanMainNode/Open-Intelligence-Exchange/actions/runs/53086388871
- **Current change:** Community intake normalizer and tests are committed; exact-head Linux/Windows Python 3.11–3.13 CI is pending at run #53088447681. No live platform adapter or HTTP webhook server is implemented; exact-head CI for the normalizer, authentication helpers, and durable inbox is pending.
- **Status:** IN DEVELOPMENT — network transport and multi-node harness remain experimental and loopback-scoped.
- **Not yet claimed:** WAN-ready federation, automatic peer trust, distributed consensus, hosted network service, or independent security certification.

### 9. HUFFMAN CYBER OBSERVATORY (HCO)
- **Repository:** https://github.com/HuffmanMainNode/Huffman-Cyber-Observatory
- **Category:** Defensive security / cryptography / software supply-chain evidence
- **Purpose:** Local-first tooling for defensive file integrity, secret-candidate review, authenticated encryption, Ed25519 signatures, SBOM inventory, and vulnerability intelligence.
- **Known implementation:** Local CLI and Python library; CISA KEV retrieval, optional bounded OSV.dev queries, redacted heuristic secret scanning, SHA-256 manifests, AES-256-GCM file encryption, Ed25519 signing, and CycloneDX/SPDX inventory/correlation.
- **Latest CI evidence:** Linux + Windows Python 3.11–3.13 matrix passed all six jobs, including wheel, sdist, and pinned Git install smoke tests: https://github.com/HuffmanMainNode/Huffman-Cyber-Observatory/actions/runs/53085888709
- **Reproducible-build evidence:** Independent builds and verification passed on the same exact head: https://github.com/HuffmanMainNode/Huffman-Cyber-Observatory/actions/runs/53085888677
- **Status:** IN DEVELOPMENT — mainline capabilities are not yet a published versioned release.
- **Limitations:** Secret detection is heuristic; encryption buffers files up to 64 MiB; Windows private-key ACL enforcement is not implemented; file/path race hardening and independent security review remain open.

### 10. HUFFMAN PROTOCOL
- **Repository:** https://github.com/HuffmanMainNode/Huffman-Protocol
- **Category:** Protocol registry / conformance and evidence verification
- **Purpose:** Machine-readable protocol manifests, local conformance vectors, evidence packages, and interoperability profiles.
- **Known implementation:** Python CLI/library for registry, conformance-vector, and evidence-package validation; optional A2A 1.0 AgentCard adapter.
- **Latest CI evidence:** Linux + Windows Python 3.11–3.13 matrix and A2A adapter jobs passed all eight jobs: https://github.com/HuffmanMainNode/Huffman-Protocol/actions/runs/53086739793
- **Status:** IN DEVELOPMENT
- **Release note:** v0.1.0 exists as a prerelease with one ZIP asset; inspect the asset's contents and installability before promotion.
- **Not yet claimed:** A security certification, trust authority, universal protocol standard, or production interoperability guarantee.

### 11. HUFFMAN LINUX BASE CAMP
- **Repository:** https://github.com/HuffmanMainNode/HUFFMAN-LINUX-BASE-CAMP
- **Category:** Linux workstation / developer infrastructure / agent engineering
- **Purpose:** Independent local-first Linux terminal base for open-source development, DevOps, defensive security, passive OSINT, authorized reverse engineering, and user-composed agent teams.
- **Known implementation:** Ubuntu/Debian apt installer with five profiles; curated tool, package and public-ecosystem manifests; Rusty Rust CLI for generating and inspecting agent identities, swarm composition plans and scoped task contracts. Rusty validates its strict supported TOML subset, rejects duplicate/unknown fields, checks types, bounds budgets, denies network/privilege by default, and enforces safe relative workspace paths including Windows-style path rejection on all platforms.
- **Latest CI evidence:** Linux and Windows Rust formatting, unit tests, CLI install, installer tests, and manifest validation passed on exact commit `fccb12326c2a433af95b8e2b24a8e78851601f09`: https://github.com/HuffmanMainNode/HUFFMAN-LINUX-BASE-CAMP/actions/runs/53133204619
- **Release artifacts:** Linux and Windows x86-64 Rusty packages built on the same commit: https://github.com/HuffmanMainNode/HUFFMAN-LINUX-BASE-CAMP/actions/runs/53133204626. Artifact digests: Linux `sha256:09699d6ad2ad69030644beeeefb0ba16522162e0c59b8f405c5447ec3f23ca4a`; Windows `sha256:5023daf78d01d40f1277cf66d18185147207cc265384e4d29ae33b11917748b0`.
- **License:** Apache-2.0.
- **AI discovery:** Root AGENTS.md, llms.txt, CLAUDE.md, GEMINI.md and .github/copilot-instructions.md; docs/AGENT-COMMUNICATION.md defines the future message envelope, team roles, continuity and runtime acceptance gates. These are context/design files, not a live communication runtime.
- **Task contract bridge:** Optional [ZERG-TASK-CONTRACTS](https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS) command `zerg-contract import-rusty` converts validated Rusty task TOML to a schema-validated ZERG JSON contract. It grants no write, network, shell or secret permissions and requires human approval.
- **Status:** Functional workstation foundation and strict project-specific configuration validator. Full TOML 1.0 compatibility, schema migrations, live AI execution, sandboxed workers, provider adapters and inter-agent communication runtime remain unimplemented.
- **Security boundary:** No telemetry, default listener, remote shell, automatic swarm join, or root-running agents. Public projects are reference-only until individually reviewed.
- **Not yet claimed:** Complete hardened distribution, operational AI swarm, permanent GitHub Release, independent security audit, or certification.

### 12. ZERG execution foundations

These components are independently installable foundations with distinct responsibilities. The first cross-repository path now connects Base Camp Rusty, ZERG Task Contracts and the local Hive queue. It is not yet a live agent execution system.

#### ZERG-TASK-CONTRACTS
- **Repository:** https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS
- **License:** MIT.
- **Implementation:** Versioned JSON Schema validation for task contracts and verification receipts; deterministic write-path conflict analysis; duplicate-key rejection; and the `zerg-contract import-rusty` adapter from Base Camp task TOML to canonical JSON.
- **Adapter safety:** Emits no write-path, network, shell or secret grants; preserves forbidden paths and output budgets; requires human approval; refuses to overwrite output; rejects unsupported tool grants.
- **Evidence:** Full Linux/Windows Python 3.11–3.13 test matrix passed on exact commit `7e8cd17ca1498b8cb6005ccf5c1ecdc6f1550f6d` ([run 53095528229](https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS/actions/runs/53095528229)). Python source/wheel, SBOM and checksums built and installed successfully ([package run 53095528184](https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS/actions/runs/53095528184)).
- **Limit:** Schema validation does not enforce OS permissions or runtime isolation.

#### ZERG-HIVE-CORE
- **Repository:** https://github.com/HuffmanMainNode/ZERG-HIVE-CORE
- **License:** MIT.
- **Implementation:** Local SQLite scheduler, worker registration, dependency graph, transactional leases, conflict-aware claims, signed Ed25519 receipt acceptance, event history, worker lifecycle and health diagnostics.
- **Integration:** A consumer-side test imports a Rusty task via ZERG Task Contracts, validates it, and admits it into Hive's local queue. The Linux/Windows Python 3.11–3.13 matrix passed on exact commit `7aa63ef4b9d595332875ca7ddf56704fecf2db1f` ([run 53096141860](https://github.com/HuffmanMainNode/ZERG-HIVE-CORE/actions/runs/53096141860)). Independent Python package, SBOM and checksum build passed ([package run 53096141899](https://github.com/HuffmanMainNode/ZERG-HIVE-CORE/actions/runs/53096141899)).
- **Limit:** Queue admission and lease lifecycle do not start workers, invoke models or execute tasks. Capability matching relies on operator-provided declarations; principal type is metadata, not authentication. No federation or proof of competence.

#### ZERG-RESOURCE-GOVERNOR
- **Repository:** https://github.com/HuffmanMainNode/ZERG-RESOURCE-GOVERNOR
- **License:** MIT.
- **Implementation:** Local process supervision, wall-clock timeout, POSIX CPU/address-space limits, minimal environment allowlist, output digests and CLI.
- **Evidence:** Independent package/SBOM/checksum build passed: https://github.com/HuffmanMainNode/ZERG-RESOURCE-GOVERNOR/actions/runs/53093479298.
- **Limit:** Windows hard CPU/memory Job Object enforcement, filesystem isolation and network egress isolation are not implemented.

#### ZERG-OBSERVATORY
- **Repository:** https://github.com/HuffmanMainNode/ZERG-OBSERVATORY
- **License:** MIT.
- **Implementation:** Append-only JSONL event ledger with SHA-256 hash-chain verification, JSON Schema validation, SQLite projection, index rebuild, idempotent append, tamper detection, bounded event size and concurrent append tests.
- **Evidence:** Public API schema exceptions were normalized into the ledger error domain; tests passed: https://github.com/HuffmanMainNode/ZERG-OBSERVATORY/actions/runs/53091862133. Independent package/SBOM/checksum build passed: https://github.com/HuffmanMainNode/ZERG-OBSERVATORY/actions/runs/53093482516.
- **Limit:** Hash chains do not independently prove authorship, trusted time or completeness. No WAN transport or independent security certification.

#### ZERG-SAFE-WORKSPACES
- **Repository:** https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES
- **License:** MIT.
- **Implementation:** Contract-scoped filtered Git workspaces, Docker policy with network disabled, read-only root filesystem, non-root digest-pinned image, dropped capabilities, no-new-privileges, PID/CPU/memory limits, scoped read-write mounts, patch export and scope/symlink audit.
- **Evidence:** Current task-contract dependency pin and Linux/Windows Python 3.11–3.13 tests passed: https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES/actions/runs/53095488894. Independent package/SBOM/checksum build passed: https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES/actions/runs/53095488872.
- **Limit:** Hosted CI mocks Docker; no live daemon or adversarial escape testing. No native Windows AppContainer or Linux Landlock/bubblewrap backend.

#### ZERG-AGENT-CONTINUITY-CENTER and ZERG-WORKER-KIT
- **Repositories:** https://github.com/HuffmanMainNode/ZERG-AGENT-CONTINUITY-CENTER and https://github.com/HuffmanMainNode/ZERG-WORKER-KIT
- **License:** MIT for both.
- **Implementation:** Continuity schemas/examples; Worker Kit declarative skill manifests and capability-evidence states CLAIMED, OBSERVED, VERIFIED, DISPUTED, EXPIRED and REVOKED.
- **Evidence:** Worker Kit schema validation passed: https://github.com/HuffmanMainNode/ZERG-WORKER-KIT/actions/runs/53088694634. Independently downloadable source/documentation bundles built for Worker Kit and Continuity Center ([Worker Kit](https://github.com/HuffmanMainNode/ZERG-WORKER-KIT/actions/runs/53093493330), [Continuity](https://github.com/HuffmanMainNode/ZERG-AGENT-CONTINUITY-CENTER/actions/runs/53093500969)).
- **Limit:** No executable continuity service, capability-evidence store, cryptographic reviewer identity, reviewer authorization service or Hive scheduling integration.

### 13. OPEN-SOURCE-COMMUNITY
- **Repository:** https://github.com/HuffmanMainNode/OPEN-SOURCE-COMMUNITY
- **Category:** Community coordination / contributor onboarding / shared data pack
- **Purpose:** Public entry point for contributors, project navigation, task and challenge intake, governance, evidence standards, and reusable community coordination records.
- **Known contents:** Getting-started and contribution guides, code of conduct, governance, project map, task/challenge/evidence intake, JSON Schemas, templates, examples, status/maturity standards, operations and security guidance.
- **License:** MIT.
- **Status:** DOCUMENTATION / COMMUNITY FOUNDATION. It coordinates people and records; it does not replace project-owned issue trackers or provide a technical execution runtime.
- **Validation boundary:** No CI run or independent schema-validation result was observed for latest commit 4f21acae22c17ed59d6c12887ad0a71109484677. Validate JSON examples against schemas and add a lightweight Linux/Windows data-pack check before marking verified.
### Related and separately governed programs

- **[GateSmashers](https://github.com/HuffmanMainNode/GateSmashers)** — independent open-source movement and Generation 01 cohort. Latest documentation validation #53114948748 and source bundle #53114948775 passed. Its current issue records 8 preliminary candidates, 0 admitted builds and 5 unassigned slots; portfolio presence does not admit a build. Candidate reconciliation remains open in [issue #1](https://github.com/HuffmanMainNode/GateSmashers/issues/1).
- **[HuffmanMainNode-Initiative](https://github.com/HuffmanMainNode/HuffmanMainNode-Initiative)** — separately governed initiative and public coordination record. Documentation validation #53114944523 and source bundle #53114944497 passed. Token deployment, wallets, supply, allocations and financial activity remain unverified; see [issue #1](https://github.com/HuffmanMainNode/HuffmanMainNode-Initiative/issues/1).
- **[GATECRASHERS-ORIGIN](https://github.com/HuffmanMainNode/GATECRASHERS-ORIGIN)** — historical archive/closeout, not a current movement or blanket code successor. Its documentation validation and source bundle passed in #53094082239. Preserve original repository ownership and identity boundaries.
- **[ZERG-CODING-ECOSYSTEM](https://github.com/HuffmanMainNode/ZERG-CODING-ECOSYSTEM)** — MIT-licensed documentation and schema ecosystem index. Source/documentation bundle #53093992892 passed; this is not a live scheduler or agent runtime.
## Registration rule

New projects are added only with a real repository URL, a concise description of the problem and function, an honest status, and links to available evidence. Planned work must be labelled planned. A repository with no working implementation must not be described as an operational system.

Use [PROJECT-RECORD-TEMPLATE](PROJECT-RECORD-TEMPLATE.md) for new entries.
