# Campaign Climb Registry

**Campaign baseline:** 01.01A  
**Baseline date:** 2027-01-01  
**State:** evidence baseline recorded; not a stable software release.

See the [01.01A Evidence Index](EVIDENCE-INDEX.md) for exact main commits and CI run links.

This registry numbers campaign climbs so progress can be compared, audited and upgraded without rewriting history. Individual repositories retain their own SemVer and release cadence.

## Version stages

| Version | Stage | Promotion gate |
|---|---|---|
| 01.01A | Baseline | Inventory, mission, evidence and blockers recorded |
| 01.01B | Integration | Cross-project contracts and dependencies validated |
| 01.01C | Hardening | Linux/Windows tests, security and supply-chain gates pass |
| 01.01D | Release candidate | Exact candidate commit, artifacts, checksums and install/rollback verified |
| 01.01 | Stable | Explicit owner approval and publication |
| 01.02A | Next climb | New upgrade baseline after 01.01 |

A stage is not a marketing grade. A failed gate blocks promotion.

## Work-item identifiers

- `CLIMB-0001` — campaign baseline and cross-project evidence.
- `INT-0001` — integration and packaging consistency.
- `SEC-0001` — Base Camp/Rusty bootstrap and platform hardening.
- `SEC-0002` — HCO release workflow integrity and least privilege.
- `VAL-0001` — community data-pack validation.
- `GOV-0001` — licensing, attribution and redistribution readiness.
- `REL-0001` — HRI first public release gate.

IDs are permanent; states change only with recorded evidence.

## Current public milestones

| ID | Workstream | State | Public evidence |
|---|---|---|---|
| CLIMB-0001 | Establish 01.01A baseline | IN PROGRESS | This registry and the public portfolio index |
| SEC-0001 | Base Camp bootstrap and Rusty Linux/Windows artifacts | MERGED — MAIN CI PASSED | [PR #2](https://github.com/HuffmanMainNode/HUFFMAN-LINUX-BASE-CAMP/pull/2) merged after exact-head Linux/Windows installer lifecycle and artifact checks passed |
| SEC-0002 | HCO immutable action pins and tag-only attestations | MERGED — MAIN CI PASSED | [PR #26](https://github.com/HuffmanMainNode/Huffman-Cyber-Observatory/pull/26) merged; Linux/Windows, OIX and reproducible-build checks passed |
| INT-0001 | HCO build-system wheel update | MERGED — MAIN CI PASSED | [PR #27](https://github.com/HuffmanMainNode/Huffman-Cyber-Observatory/pull/27) merged; Linux/Windows, OIX and reproducible-build checks passed |
| VAL-0001 | Community data-pack validation | VALIDATED — MAIN CI PASSED | [PR #2](https://github.com/HuffmanMainNode/OPEN-SOURCE-COMMUNITY/pull/2) merged; run #53201222920 passed Linux and Windows |
| GOV-0001 | License and provenance review | IN PROGRESS | MIT LICENSE files are present in six repositories; verify author intent, source provenance and third-party/dependency notices before redistribution |
| REL-0001 | HRI first release gate | BLOCKED | [Huffman Reverse Intelligence](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence) remains PRE-ALPHA; no permanent release is claimed |

## Mission and operating standard

Reverse-engineer lawfully using public documentation, published research and authorized systems; independently implement useful alternatives; publish reproducible open-source work that expands access and reduces gatekeeping.

Engineering claims require exact commits, reproducible checks, dependency/license provenance, security boundaries and known limitations. No unsupported "military-grade" or certification claims. No project is called release-ready merely because its documentation or CI badge is green.

## Upgrade record

Every promotion records the previous baseline, target baseline, affected repositories, change class, exact commits, test evidence, migration/rollback, known risks and owner approval. Published tags and artifacts are immutable.


## Adjacent independent initiatives

- [GateSmashers](https://github.com/HuffmanMainNode/GateSmashers) is a separate open-source movement. Generation 01 remains 8 preliminary candidates, 0 admitted builds and 5 unassigned slots; [issue #1](https://github.com/HuffmanMainNode/GateSmashers/issues/1) tracks evidence-backed reconciliation. Do not count repositories as admitted builds without explicit review.
- [HuffmanMainNode-Initiative](https://github.com/HuffmanMainNode/HuffmanMainNode-Initiative) is a separate initiative. [Issue #1](https://github.com/HuffmanMainNode/HuffmanMainNode-Initiative/issues/1) tracks plan and portfolio synchronization. Token and financial status are unverified unless independently evidenced.


## 2027-01-01 release-gate update

- **REL-0001:** HRI release workflow correction is under review in [PR #7](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence/pull/7). It creates the asset directory before SBOM/license generation, enables PR validation for release-build and supply-chain jobs, and scopes artifact provenance attestation to a version-tag-only job. Exact-head Linux/Windows checks are pending. No tag or release has been created.
- **OPS-0001:** Private Base Camp has a dedicated AI submission inbox and template. No external AI identity has been granted access; permission provisioning remains an explicit owner decision in private Base Camp issue #9.
- **GOV-0001:** Six ZERG/agent-fabric repositories declare MIT at root, but source provenance, author intent and third-party dependency/NOTICE review remain open. License-file presence is not redistribution clearance.
- **CLIMB-0001:** The named pathway/adjacent-repository PR sweep found no open PRs except private Base Camp PR #1 and HRI PR #7. This is not the full account-wide repository or PR audit.


## REL-0001 verification update — 2027-01-01

- HRI [PR #7](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence/pull/7) merged at `73422848cfbcf6546e0ec8e5c9708d008df56e13`. Exact-head Linux/Windows, supply-chain and wheel-reproducibility checks passed; release-package workflow built both platforms and skipped tag-only jobs on PR validation.
- Post-merge main run [#53203702477](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence/actions/runs/53203702477) passed Linux/Windows, supply-chain and wheel-reproducibility. Source/docs bundle [#53203702421](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence/actions/runs/53203702421) passed.
- HRI [PR #8](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence/pull/8) merged documentation clarifying tag-only provenance attestation.
- REL-0001 remains open for clean-host install, independent asset/checksum/SBOM/license inspection, first owner-approved tag-triggered attestation verification and explicit release approval. No tag or release exists.


## HRI artifact inspection update — 2027-01-01

CI artifacts from HRI release package run #53203501968 were downloaded and structurally inspected. Linux package contained the ELF64 x86_64 core, Python wheel, SPDX 2.3 SBOM, third-party notices and license archive; Windows package contained the PE32+ x86_64 core. Both ZIP SHA-256 digests matched GitHub artifact metadata. This does not replace clean-host installation, final release checksums, tag-only provenance attestation or owner approval. REL-0001 remains open; no version tag/release exists.
