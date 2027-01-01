# Project Index

This is the public directory of projects associated with the 2027 HuffmanMainNode program. A listing does not imply operational readiness. Follow each source repository for implementation details and release evidence. See [PORTFOLIO-INVENTORY](PORTFOLIO-INVENTORY.md) for the broader public account snapshot and per-repository audit coverage.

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
- **Evidence:** Linux + Windows matrix passed all six jobs across Python 3.11–3.13: https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB/actions/runs/53074872251
- **Status:** IN DEVELOPMENT
- **Not yet claimed:** A completed target capability reconstruction, production readiness, or equivalence to any proprietary product.
- **Next milestone:** Select and document a first concrete capability target with evidence, licensing review, a capability contract, and acceptance criteria.

### 2. REVERSE-ENGINEER-EVERYTHING
- **Repository:** https://github.com/HuffmanMainNode/REVERSE-ENGINEER-EVERYTHING
- **Category:** Campaign roadmap / public target register
- **Purpose:** Public campaign mandate and roadmap for identifying and developing open alternatives.
- **Status:** IN DEVELOPMENT
- **Note:** This is a campaign coordination repository, not a software capability release.


### 3. OPEN-RESEARCH-GRID
- **Repository:** https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID
- **Category:** Research tooling / evidence-driven capability investigation
- **Purpose:** Linux-first research workflow for identifying technology targets, studying public knowledge, mapping capabilities, and validating independent implementations.
- **Known implementation:** Python package and CLI with bounded (1 MiB) JSON record reads, duplicate-key rejection, final-component no-follow open where supported, regular-file and modification checks, strict HTTP(S) URL parsing, and automated tests.
- **Latest CI evidence:** Linux + Windows Python 3.10–3.12 matrix, package build, Twine check, and wheel install smoke tests passed: https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID/actions/runs/53092775185
- **License:** MIT (root LICENSE and package metadata committed).
- **Distribution:** Source and wheel artifacts plus SHA-256 manifest built and uploaded; no permanent GitHub Release published yet.
- **Status:** IN DEVELOPMENT
- **Not yet claimed:** A complete reverse-engineering suite or production-ready universal analysis platform.

### 4. REVERSE-ENGINEERING-TARGETS
- **Repository:** https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS
- **Category:** Target registry / research operations
- **Purpose:** Structured records for authorized reverse-engineering targets, evidence, scope, and research status.
- **Known implementation:** Local JSON registry validator and CLI with descriptor-based bounded reads, final-component no-follow open where supported, regular-file and modification checks, duplicate-key rejection, and symlink refusal.
- **Latest CI evidence:** Linux + Windows Python 3.11–3.13 matrix, package build, Twine check, and wheel install smoke tests passed: https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS/actions/runs/53092778789
- **License:** MIT (root LICENSE and package metadata committed).
- **Distribution:** Source and wheel artifacts plus SHA-256 manifest built and uploaded; no permanent GitHub Release published yet.
- **Status:** IN DEVELOPMENT
- **Not yet claimed:** Automated collection, target scanning, source authenticity verification, or a multi-user service.

### 5. OPEN-DISTRIBUTED-AGENT-FABRIC
- **Repository:** https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC
- **Category:** Distributed systems / agent infrastructure
- **Purpose:** Architecture for independently operated nodes and policy-controlled distributed task execution.
- **Known implementation:** Public architecture, protocol, threat-model, post-quantum strategy, roadmap, and ecosystem review documentation. Added an enterprise open-development-team operating model covering specialist work cells, human/agent identity boundaries, fair workload allocation, cooldown/maintenance, independent review, DevOps evidence gates, and approval-gated Discord, Telegram, and X adapters. OIX has a bounded, untrusted community-message normalizer, Discord Ed25519/Telegram secret-token/X HMAC-CRC verification primitives, and a local SQLite review inbox that never grants execution authority; no live platform server or bot adapter is implemented.
- **Status:** IN DEVELOPMENT — architecture and documentation only; no operational runtime, team scheduler, social adapters, or node-to-node execution is released. An MIT license is now present at the repository root; operational implementation remains architecture-only.
- **Next milestone:** Consolidate the existing ZERG contracts, Hive scheduler, Resource Governor, Observatory, OIX, and Open-Swarm interfaces; implement a tested roster and fair scheduler without creating a duplicate orchestration stack.
- **Not yet claimed:** A functioning decentralized swarm, production security, or post-quantum implementation.

### 6. HUFFMAN REVERSE INTELLIGENCE (HRI)
- **Repository:** https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence
- **Category:** Reverse-engineering workbench / binary analysis
- **Purpose:** Local-first, evidence-driven analysis workbench for authorized software, binary, firmware, protocol, and technical-artifact research.
- **Known implementation:** Public pre-alpha design documentation and the Evidence-Guided Iterative Reconstruction (EGIR) research specification are in open PR #1.
- **License:** MIT (root LICENSE committed).
- **Validation:** Linux + Windows documentation checks passed both jobs: https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence/actions/runs/53075936567
- **Status:** IN DEVELOPMENT — design only; no public analysis engine is implemented or released.
- **Not yet claimed:** Ghidra equivalence, decompilation support, architecture coverage, or benchmark superiority.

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
- **Latest CI evidence:** Linux and Windows Rust formatting, unit tests, CLI install, installer tests, and manifest validation passed on exact commit `698c2c610dea792898920d8f03166cd972b943a6`: https://github.com/HuffmanMainNode/HUFFMAN-LINUX-BASE-CAMP/actions/runs/53095350471
- **Release artifacts:** Linux and Windows x86-64 Rusty packages built on the same commit: https://github.com/HuffmanMainNode/HUFFMAN-LINUX-BASE-CAMP/actions/runs/53095350462. Artifact digests: Linux `sha256:2498ec2e72dfbfe203bdfcab8308dd7addea27d8482f1279418bfd4ab5693111`; Windows `sha256:19ca0e9cccf582fa4a7b8c3de230349601fe8acc919bd988ae301b26b33a4b02`.
- **License:** Apache-2.0.
- **AI discovery:** Root AGENTS.md, llms.txt, CLAUDE.md, GEMINI.md and .github/copilot-instructions.md; docs/AGENT-COMMUNICATION.md defines the future message envelope, team roles, continuity and runtime acceptance gates. These are context/design files, not a live communication runtime.
- **Task contract bridge:** Optional [ZERG-TASK-CONTRACTS](https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS) command `zerg-contract import-rusty` converts validated Rusty task TOML to a schema-validated ZERG JSON contract. It grants no write, network, shell or secret permissions and requires human approval.
- **Status:** Functional workstation foundation and strict project-specific configuration validator. Full TOML 1.0 compatibility, schema migrations, live AI execution, sandboxed workers, provider adapters and inter-agent communication runtime remain unimplemented.
- **Security boundary:** No telemetry, default listener, remote shell, automatic swarm join, or root-running agents. Public projects are reference-only until individually reviewed.
- **Not yet claimed:** Complete hardened distribution, operational AI swarm, permanent GitHub Release, independent security audit, or certification.

### 12. ZERG execution foundations

The following repositories are reusable infrastructure components. Their current local capabilities are real, but they are not yet a federated distributed swarm. The CI links below refer to the latest recorded full Linux/Windows matrix runs for the listed commits.

#### ZERG-TASK-CONTRACTS
- **Repository:** https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS
- **Known implementation:** Versioned JSON Schema validation for task contracts and verification receipts; deterministic write-path conflict analysis; CLI and tests. Task Contract 0.2.0 now accepts optional unique required-capability identifiers for worker matching.
- **Evidence:** The schema change passed all six Linux/Windows Python 3.11–3.13 jobs on commit a31406f2755d4f83094865c42e5fbdba21cea0df: https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS/actions/runs/53087238980
- **Limit:** Capability labels are dispatch metadata, not proof of competence or authorization.
- **Status:** IN DEVELOPMENT
- **Limit:** Contract validation and conflict analysis do not themselves enforce sandbox, filesystem, or network isolation.

#### ZERG-HIVE-CORE
- **Repository:** https://github.com/HuffmanMainNode/ZERG-HIVE-CORE
- **Known implementation:** Local SQLite scheduler, worker registration, dependency graph, transactional leases, conflict-aware claims, signed Ed25519 receipt acceptance, event history, CLI and tests. New work adds required-capability matching for Task Contract 0.2.0 and hourly queue aging to reduce starvation of long-waiting lower-priority tasks. Both changes passed the six-job Linux/Windows Python 3.11–3.13 matrix: https://github.com/HuffmanMainNode/ZERG-HIVE-CORE/actions/runs/53087479931.
- **Status:** IN DEVELOPMENT
- **Limit:** Capability matching relies on operator-provided declarations; cooldown is operator-scheduled rather than automatically derived from workload/health; principal type is not identity authentication; no proof of competence, peer-to-peer transport, or federation. Worker lifecycle states (COOLDOWN, MAINTENANCE, QUARANTINED, OFFLINE, DRAINING, RETIRED), timed cooldowns, reasoned state transitions, worker roster/utilization, and CLI support passed all six Linux/Windows Python 3.11–3.13 jobs: https://github.com/HuffmanMainNode/ZERG-HIVE-CORE/actions/runs/53088203429. Worker heartbeat, database migration, stale-liveness reporting, and non-mutating doctor diagnostics are included in this verified head. Worker registrations explicitly disclose human, agent, or service principal type; this is metadata, not authentication.

#### ZERG-RESOURCE-GOVERNOR
- **Repository:** https://github.com/HuffmanMainNode/ZERG-RESOURCE-GOVERNOR
- **Known implementation:** Local process supervision, wall-clock timeout, POSIX CPU/address-space limits, minimal environment allowlist, output digests, CLI and tests.
- **Evidence:** Linux + Windows Python 3.11–3.13 matrix passed all six jobs: https://github.com/HuffmanMainNode/ZERG-RESOURCE-GOVERNOR/actions/runs/53082738476
- **Status:** IN DEVELOPMENT
- **Limit:** Windows hard CPU/memory Job Object enforcement, filesystem isolation, and network egress isolation are not implemented.

#### ZERG-OBSERVATORY
- **Repository:** https://github.com/HuffmanMainNode/ZERG-OBSERVATORY
- **Known implementation:** Append-only JSONL event ledger with SHA-256 hash-chain verification, JSON Schema validation, SQLite query projection, index rebuild, idempotent append, tamper detection, bounded event size, and concurrent append tests.
- **Latest CI evidence:** A raw jsonschema validation exception was escaping the public append API; it is now normalized to the ledger's LedgerError domain type. The full test suite and CLI entrypoint passed after the fix: https://github.com/HuffmanMainNode/ZERG-OBSERVATORY/actions/runs/53091862133
- **Status:** IN DEVELOPMENT
- **Limit:** The hash chain does not independently prove authorship, trusted time, or completeness. No WAN transport or independent security certification is claimed.

#### ZERG-SAFE-WORKSPACES
- **Repository:** https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES
- **Known implementation:** Clean Git clone, contract-scoped filtered source view, Docker execution policy with network disabled, read-only root filesystem, non-root digest-pinned image, dropped capabilities, no-new-privileges, PID/CPU/memory limits, scoped read-write mounts, patch export, and scope/symlink audit.
- **Evidence:** Linux/Windows Python 3.11–3.13 unit matrix passed: https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES/actions/runs/53089369674
- **Status:** IN DEVELOPMENT
- **Limit:** Hosted CI mocks Docker; no live daemon or adversarial escape testing. No native Windows AppContainer or Linux Landlock/bubblewrap backend. Resource Governor supplies host supervision; platform enforcement limits remain as documented.

#### ZERG-AGENT-CONTINUITY-CENTER and ZERG-WORKER-KIT
- **Repositories:** https://github.com/HuffmanMainNode/ZERG-AGENT-CONTINUITY-CENTER and https://github.com/HuffmanMainNode/ZERG-WORKER-KIT
- **Known implementation:** ZERG-AGENT-CONTINUITY-CENTER contains continuity schemas/examples. ZERG-WORKER-KIT contains declarative skill manifests plus capability-evidence schema states CLAIMED, OBSERVED, VERIFIED, DISPUTED, EXPIRED, and REVOKED; VERIFIED evidence requires independent reviewer and artifact references.
- **Evidence:** Worker capability-evidence schema validation passed seven Linux/Windows Python 3.11–3.13 tests: https://github.com/HuffmanMainNode/ZERG-WORKER-KIT/actions/runs/53088694634
- **Status:** SCHEMA FOUNDATION
- **Limit:** No executable continuity service, capability-evidence store, cryptographic reviewer identity, reviewer authorization service, or Hive scheduling integration.

## Registration rule

New projects are added only with a real repository URL, a concise description of the problem and function, an honest status, and links to available evidence. Planned work must be labelled planned. A repository with no working implementation must not be described as an operational system.

Use [PROJECT-RECORD-TEMPLATE](PROJECT-RECORD-TEMPLATE.md) for new entries.
