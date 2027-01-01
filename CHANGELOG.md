# Changelog

Material changes to the public portfolio are recorded here. Project-specific implementation changes belong in each project's own changelog or release notes.

## 2026-12-31 — Initial portfolio structure

- Established the public HUFFMANMAINNODE-2027 portfolio repository.
- Published mission, roadmap, project index, engineering standard, release policy, research pipeline, contribution guidance, community principles, transparency policy, security policy, and project record template.
- Registered OPEN-CAPABILITY-LAB and REVERSE-ENGINEER-EVERYTHING with evidence-based status descriptions.
- Explicitly separated repository publication from operational verification and release readiness.

## 2026-12-31 — Research and reverse-engineering portfolio expansion

- Registered OPEN-RESEARCH-GRID and REVERSE-ENGINEERING-TARGETS with current implementation boundaries and observed CI evidence.
- Registered OPEN-DISTRIBUTED-AGENT-FABRIC as architecture documentation only; no runtime is claimed.
- Registered Huffman Reverse Intelligence (HRI) as a pre-alpha design project; its public documentation PR includes the Evidence-Guided Iterative Reconstruction (EGIR) research specification.
- Recorded the HRI documentation workflow as passing while keeping the project status at design-only.
- Explicitly avoided claims of Ghidra equivalence, engine implementation, or benchmark superiority.

## 2026-12-31 — Cross-platform validation baseline

- Expanded OPEN-CAPABILITY-LAB CI to Linux and Windows across Python 3.11–3.13; all six jobs passed.
- Expanded REVERSE-ENGINEERING-TARGETS CI to Linux and Windows across Python 3.11–3.13; all six jobs passed.
- Expanded HRI documentation checks to Linux and Windows; both jobs passed on the public documentation branch.
- Confirmed OPEN-RESEARCH-GRID already runs Linux and Windows across Python 3.10–3.12; its latest observed matrix passed.
- These checks validate only the code and documentation paths exercised by those workflows; no completed capability reconstruction or HRI analysis engine is claimed.


## 2026-12-31 — Registry hardening and evidence refresh

- Updated the public project index with current OPEN-RESEARCH-GRID and REVERSE-ENGINEERING-TARGETS implementation boundaries and exact Linux/Windows CI evidence.
- Updated ZERG Task Contracts, Hive Core, and Resource Governor evidence links to the newer six-job Linux/Windows Python 3.11–3.13 matrix runs.
- OPEN-RESEARCH-GRID added bounded JSON reads, duplicate-key rejection, final-component no-follow opening where supported, record modification checks, and stricter HTTP(S) URL validation; run #53084336662 passed all six Linux/Windows Python 3.10–3.12 jobs.
- REVERSE-ENGINEERING-TARGETS added duplicate-key rejection and bounded JSON reads; run #53084292196 passed all six Linux/Windows Python 3.11–3.13 jobs.
- Refreshed the public campaign README and target register to match those verified changes.
- HRI private PE32/PE32+ metadata work remains under development and has not been promoted to public capability status or release claims. The public HRI repository remains a pre-alpha design/documentation project until a public implementation is independently published and verified.
- No new versioned releases were published by this update.


## 2026-12-31 — Target registry descriptor hardening

- REVERSE-ENGINEERING-TARGETS added descriptor-based bounded file reads, final-component no-follow open where supported, regular-file checks, modification metadata checks, and duplicate-key rejection.
- Exact-head Linux/Windows Python 3.11–3.13 matrix passed all six jobs: [run #53084911647](https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS/actions/runs/53084911647).
- Updated the project index, public campaign README, target register, and roadmap with the verified commit and evidence.
- The implementation does not claim complete protection against all parent-path or filesystem races.


## 2026-12-31 — HDI cross-platform validation

- Added HUFFMAN DEFENSIVE INTELLIGENCE to the public project index and portfolio overview.
- Expanded HDI CI to Linux and Windows across Python 3.11–3.13 with pinned GitHub Actions.
- Exact-head run [#53085502108](https://github.com/HuffmanMainNode/Huffman-Defensive-Intelligence/actions/runs/53085502108) passed all six jobs.
- Public status remains IN DEVELOPMENT: HDI provides local evidence adapters and durable local journal primitives, not WAN transport, distributed consensus, or automatic peer trust.


## 2026-12-31 — HCO cross-platform and reproducible-build verification

- Expanded HCO CI to pinned Linux and Windows runners across Python 3.11–3.13, including tests, lint, Bandit, pip-audit, wheel/sdist build, and clean install smoke tests.
- Fixed a Windows path-validation defect: POSIX-rooted manifest paths are now rejected consistently on Windows.
- Exact-head test matrix passed all six jobs on HCO commit `f8796fe4355e8f1d7bd59e95eb72569a14b87c69`: [run #53085888709](https://github.com/HuffmanMainNode/Huffman-Cyber-Observatory/actions/runs/53085888709).
- Independent reproducible builds and verification passed on the same head: [run #53085888677](https://github.com/HuffmanMainNode/Huffman-Cyber-Observatory/actions/runs/53085888677).
- HCO remains IN DEVELOPMENT and has no published versioned GitHub release. Passing CI and reproducible packaging do not constitute an independent security audit.


## 2026-12-31 — Public repository inventory and audit coverage

- Added [PORTFOLIO-INVENTORY.md](PORTFOLIO-INVENTORY.md), recording the public repository snapshot and distinguishing code-audited, partially audited, inventory-only, documentation-only, and release-blocked projects.
- Linked the inventory from the public README and project index.
- The inventory explicitly separates public repositories from operational readiness, distinguishes local prototypes from distributed systems, and flags fork-labelled/imported projects for separate provenance and license review.
- Repositories not yet source-audited remain explicitly listed as pending; this is not represented as a completed account-wide code audit.


## 2026-12-31 — Huffman Protocol cross-platform verification

- Expanded Huffman Protocol CI to Linux and Windows across Python 3.11–3.13, including the optional A2A adapter job on both operating systems.
- Fixed Windows line-ending conversion of a byte-addressed evidence fixture by marking that artifact `-text` in `.gitattributes`; the verifier remains byte-exact.
- Exact-head run [#53086739793](https://github.com/HuffmanMainNode/Huffman-Protocol/actions/runs/53086739793) passed all eight jobs.
- Registered Huffman Protocol in the project index and public portfolio overview.
- Existing v0.1.0 prerelease remains a single ZIP asset and is not promoted by this CI update.


## 2026-12-31 — OIX cross-platform validation

- Expanded Open Intelligence Exchange CI to Linux and Windows across Python 3.11–3.13.
- Fixed a Windows SQLite file-handle lifecycle issue in the discovery store and added a connection-closure regression test.
- Fixed Ruff import ordering after the first regression run caught it.
- Exact-head run [#53086388871](https://github.com/HuffmanMainNode/Open-Intelligence-Exchange/actions/runs/53086388871) passed all six jobs.
- Public portfolio index and README now record OIX's actual scope: experimental transport and multi-node harness remain loopback-scoped, with no WAN federation or automatic trust claim.


## 2026-12-31 — Open Development Team Operating System

- Added the enterprise open-development-team operating model to OPEN-DISTRIBUTED-AGENT-FABRIC.
- Defined specialist work cells for architecture, product triage, engineering, DevOps, security, cryptography, QA, independent review, documentation, community, release/supply chain, and reliability/agent care.
- Specified explicit human/agent/service identities, capability-aware fair scheduling, concurrency budgets, cooldown and maintenance states, durable handoffs, independent review, and evidence-gated delivery.
- Defined Discord and Telegram community adapters and an approval-gated X publishing adapter. Social messages are untrusted inputs and cannot bypass the internal policy/approval plane.
- Updated the project index and public portfolio README with accurate status boundaries.
- The ODAF repository remains architecture/documentation only. No enterprise team runtime, scheduler extension, or social adapter has been implemented. No OSI-approved license is selected yet; open-source redistribution remains blocked pending license selection and third-party notice review.


## 2026-12-31 — CUI BONO license and CI alignment

- Corrected CUI BONO package metadata to match the existing MIT LICENSE and clarified the terms boundary for trademarks and third-party assets.
- Expanded security regression checks to Linux and Windows.
- Exact-head run [#53087188029](https://github.com/HuffmanMainNode/Cui-Bono-Audit-Tool/actions/runs/53087188029) passed both OS jobs.
- Capability boundaries remain unchanged: no sandbox, no universal security certification, and legacy phase modules remain prototypes.


## 2026-12-31 — Capability-aware team dispatch foundation

- ZERG-TASK-CONTRACTS Task Contract 0.2.0 gained an optional unique required_capabilities list. Schema commit a31406f2755d4f83094865c42e5fbdba21cea0df passed all six Linux/Windows Python 3.11–3.13 jobs in run #53087238980.
- ZERG-HIVE-CORE now checks every required capability against the worker's registered capability set before issuing a lease.
- ZERG-HIVE-CORE adds hourly queue aging to reduce starvation of long-waiting lower-priority tasks.
- Hive exact-head Linux/Windows Python 3.11–3.13 verification is pending at run #53087373595; do not mark these scheduler changes verified until all six jobs pass.
- Capability labels are operator-provided matching metadata, not proof of competence or authorization.


## 2026-12-31 — Project Lazarus cross-platform CI

- Expanded Project Lazarus OSINT CI to Linux and Windows across Python 3.10–3.13.
- Exact-head run [#53087359749](https://github.com/HuffmanMainNode/Project_Lazarus_OSINT/actions/runs/53087359749) passed all eight jobs, including the read-only SQLite metadata audit.
- Database provenance, accuracy, privacy, and publication authorization remain separate human-review gates; aggregate metadata and passing tests do not validate individual records.


## 2026-12-31 — Protocol Helios cross-platform validation

- Expanded the offline catalog validator workflow to Linux and Windows across Python 3.11–3.13.
- Removed the unnecessary pip cache setting because the dependency-free repository has no requirements file or pyproject.toml.
- Exact-head run [#53087506914](https://github.com/HuffmanMainNode/Protocol-Helios/actions/runs/53087506914) passed all six jobs.
- Catalog validation remains offline; it does not confirm that upstream repositories are currently available or authentic.


### ZERG-HIVE-CORE exact-head verification correction

- Capability-aware worker dispatch and hourly queue aging passed all six Linux/Windows Python 3.11–3.13 jobs on exact-head run #53087479931: https://github.com/HuffmanMainNode/ZERG-HIVE-CORE/actions/runs/53087479931
- Subsequent worker lifecycle, cooldown, roster, and CLI changes are separate work and remain pending exact-head CI. Earlier failures were investigated; the cooldown claim path was corrected to return no task rather than raising for a temporarily ineligible worker.


### ZERG-HIVE-CORE worker lifecycle and roster verified

- Added auditable worker lifecycle states for cooldown, maintenance, quarantine, offline, draining, and retirement. State changes require an operator reason and cannot be applied while active leases remain.
- Added worker roster reporting for declared capabilities, active leases, concurrency limits, and available slots.
- Added CLI commands for worker lifecycle state and roster visibility.
- Exact-head Linux/Windows Python 3.11–3.13 matrix passed all six jobs: https://github.com/HuffmanMainNode/ZERG-HIVE-CORE/actions/runs/53087674813
- Cooldown remains operator-controlled; automated workload-based cooldown policy and independent worker competence verification are future work.


### ZERG-HIVE-CORE worker liveness verification

- Added worker heartbeat timestamps, schema migration for existing Hive databases, and HEALTHY/STALE/UNKNOWN liveness reporting.
- Added a worker-heartbeat CLI command; Hive does not run a background heartbeat daemon.
- Exact-head Linux/Windows Python 3.11–3.13 matrix passed all six jobs: https://github.com/HuffmanMainNode/ZERG-HIVE-CORE/actions/runs/53087886455
- Added a non-mutating doctor diagnostics report for worker health, task states, capacity, stale workers, expired tasks, and review backlog. Its exact-head CI is still running; no verification claim yet.


### ZERG-HIVE-CORE team lifecycle, diagnostics, and identity — verified

- Added explicit human, agent, and service principal types to worker registration and the public worker-registration schema. This is disclosure metadata, not authentication.
- Added bounded timed cooldowns (1–86,400 seconds), manual cooldown, maintenance/quarantine/offline/draining/retired states, and auditable state transitions. Timed cooldown resumes eligibility on a subsequent claim attempt after expiry.
- Added worker heartbeat timestamps, existing-database migration, HEALTHY/STALE/UNKNOWN liveness, worker roster capacity reporting, and the non-mutating doctor diagnostics report.
- Exact-head Linux/Windows Python 3.11–3.13 matrix passed all six jobs: https://github.com/HuffmanMainNode/ZERG-HIVE-CORE/actions/runs/53088203429
- The runtime remains a local SQLite scheduler. It does not authenticate distributed human identities, certify worker competence, or automatically infer wellness from workload.


## 2026-12-31 — Community intake normalization foundation

- Open-Intelligence-Exchange added a bounded normalization contract for Discord, Telegram, and X message metadata.
- Normalized records are fixed as UNTRUSTED, PENDING_REVIEW, and execution_authorized=false.
- The normalizer bounds message size, attachment metadata, IDs, timestamps, and filenames. It does not authenticate webhooks, connect to platforms, download attachments, execute commands, or publish messages.
- OIX adapter boundary: https://github.com/HuffmanMainNode/Open-Intelligence-Exchange/blob/main/docs/COMMUNITY-CHANNEL-ADAPTERS.md
- ODAF operating model now links this shared OIX intake foundation while keeping live social integrations explicitly unimplemented.
- OIX exact-head Linux/Windows Python 3.11–3.13 CI remains pending at run #53088447681.


### Community webhook authentication primitives — in verification

- Added Discord HTTP interaction Ed25519 verification over timestamp + raw body, including a configurable freshness window and body bound.
- Added Telegram webhook secret-token constant-time comparison.
- Added X webhook HMAC-SHA256 verification over raw body, OAuth2-first/legacy fallback, and signed CRC challenge validation before generating a response token.
- Added tests for valid signatures, tampering, stale timestamps, invalid secrets, invalid CRC tokens, and credential precedence.
- Updated OIX adapter documentation with official platform requirements and cost constraints. X API is pay-per-use; manual human-approved publishing remains the no-API-cost fallback.
- Exact-head OIX Linux/Windows Python 3.11–3.13 CI is pending at run #53088872528. Do not mark these helpers verified until all six jobs pass.
- Live HTTP server, replay/deduplication persistence, platform SDK integrations, moderation queue, and outbound publisher remain unimplemented.


### Durable community review inbox — in verification

- Added SQLiteCommunityInbox with idempotent platform/message intake, conflict detection when a platform reuses an ID for changed content, and durable PENDING_REVIEW / APPROVED / REJECTED states.
- Every stored record remains UNTRUSTED and execution_authorized=false, even after an APPROVED moderation decision. Approval does not execute work or grant tool permissions.
- Added actor/reason decision records, bounded pending listing, SQLite transactions, and POSIX database-file permissions.
- Exact-head OIX Linux/Windows Python 3.11–3.13 CI is pending; live webhook servers, authenticated moderator identity, platform SDK adapters, and outbound publishing remain unimplemented.


## 2026-12-31 — Public repository inventory refresh

- Updated ZERG-HIVE-CORE audit status with verified capability matching, queue aging, explicit principal disclosure, timed/manual cooldown, worker health/roster, and doctor diagnostics.
- Updated ZERG-SAFE-WORKSPACES with its actual Docker policy, patch audit scope, CI evidence, and explicit absence of live Docker/adversarial escape testing.
- Updated ZERG-WORKER-KIT with capability-evidence schema and seven-test CI evidence; no evidence store or cryptographic reviewer identity is claimed.
- Updated OIX with community intake/webhook/review inbox work in progress and exact-head CI pending; no live platform server or SDK adapter is claimed.
- Updated ODAF architecture-only status and unresolved OSI license selection.
- Inventory commit: f331958879437f1bf9188f62bec935653b010c94.


## 2026-12-31 — Safe Workspaces orphan container cleanup

- Fixed a container lifecycle gap: execution previously could discard the Docker container ID when the resource supervisor returned without a timeout report.
- Execution now always verifies and removes a recorded container after supervisor exit. If Docker state or absence cannot be confirmed, the workspace remains ACTIVE for recovery.
- Added tests for supervisor crash/missing report and concurrent container removal.
- Exact-head Linux/Windows Python 3.11–3.13 matrix passed all six jobs: https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES/actions/runs/53089984163
- Live Docker daemon execution and adversarial escape tests remain unverified.


## 2026-12-31 — Core stack license audit

- Root-file review found no LICENSE/COPYING in OPEN-DISTRIBUTED-AGENT-FABRIC, ZERG-HIVE-CORE, ZERG-SAFE-WORKSPACES, ZERG-WORKER-KIT, ZERG-TASK-CONTRACTS, or ZERG-RESOURCE-GOVERNOR.
- Open-Intelligence-Exchange has a root MIT LICENSE.
- Public visibility is not a reuse license. The no-license repositories are not redistribution-ready until an OSI-approved license is selected, committed, and third-party notices are reviewed.
- Upstream forks and third-party code must retain their own license obligations; no blanket relicensing.


## 2027-01-01 — Public portfolio index reconciliation

- Corrected the master README project table so the Reverse Engineering Targets registry is represented alongside the other current pathway projects.
- Added explicit links to the earlier HuffmanMainNode Initiative and GateSmashers programs, preserving their separate purposes and status boundaries.
- Linked the HRI pre-alpha workbench and clarified that the Project Index remains the authoritative directory for the wider portfolio.
- This is a documentation synchronization update; it does not claim new runtime implementation or a completed account-wide repository audit.
