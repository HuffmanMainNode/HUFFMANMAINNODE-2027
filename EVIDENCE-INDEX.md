# 01.01A Evidence Index

**Baseline:** 01.01A  
**Evidence refresh:** 2027-01-01  
**Rule:** A workflow result applies only to the exact commit shown. Documentation/source-bundle checks do not prove runtime capability.

## Primary pathway

| Repository | Exact main commit | Evidence |
|---|---|---|
| [HUFFMANMAINNODE-2027](https://github.com/HuffmanMainNode/HUFFMANMAINNODE-2027) | `7ee0e37fdce47a50d5d0519e3023b198ebcebeae` | Documentation/index repository; no CI workflow claimed |
| [HUFFMAN-LINUX-BASE-CAMP](https://github.com/HuffmanMainNode/HUFFMAN-LINUX-BASE-CAMP) | `cde8a6f6f6d3d1d1c6de52b1e8d43bd3bdd77e4d` | [Rust/installer/manifest checks](https://github.com/HuffmanMainNode/HUFFMAN-LINUX-BASE-CAMP/actions/runs/53200454048); [Linux/Windows artifact build](https://github.com/HuffmanMainNode/HUFFMAN-LINUX-BASE-CAMP/actions/runs/53200454079) — passed |
| [OPEN-RESEARCH-GRID](https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID) | `c92a9bd25ba3c445a05ed31f57f32dde5f32561c` | [CI](https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID/actions/runs/53093604422) — passed |
| [OPEN-CAPABILITY-LAB](https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB) | `2e5cec785e0b4779ac4f560eaa2606aed7e9c0ab` | [Tests](https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB/actions/runs/53093462516); [independent package build](https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB/actions/runs/53093462612) — passed |
| [OPEN-DISTRIBUTED-AGENT-FABRIC](https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC) | `7534274288cc16d5d286c792c25a3bf7a6f58f74` | [Source/documentation bundle](https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC/actions/runs/53093505589) — passed; no live distributed runtime claimed |
| [REVERSE-ENGINEERING-TARGETS](https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS) | `d736c3ce3ce2b83f03bdb712659085f526a79648` | [CI](https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS/actions/runs/53107451663) — passed |
| [REVERSE-ENGINEER-EVERYTHING](https://github.com/HuffmanMainNode/REVERSE-ENGINEER-EVERYTHING) | `14f03b7f854c3677801691eb83f3d5909f06d45d` | [Source/documentation bundle](https://github.com/HuffmanMainNode/REVERSE-ENGINEER-EVERYTHING/actions/runs/53198260182) — passed |
| [Huffman Reverse Intelligence](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence) | `cf7f35c01247d5c81fe217db1075587de7cec1dd` | Main code commit `73422848cfbcf6546e0ec8e5c9708d008df56e13` passed post-merge run #53203702477 (Linux/Windows, supply-chain, wheel reproducibility); source/docs #53203702421 passed. PR #7 release workflow build passed #53203501915/#53203501968; PR #8 docs clarified tag-only provenance. PRE-ALPHA; no permanent release |
| [OPEN-SOURCE-COMMUNITY](https://github.com/HuffmanMainNode/OPEN-SOURCE-COMMUNITY) | `07c9810e2c67ffddca26dafcf0c161a8bbd9d8c8` | [Linux/Windows schema and registry validation](https://github.com/HuffmanMainNode/OPEN-SOURCE-COMMUNITY/actions/runs/53201222920) — passed |

## Adjacent independent initiatives

| Initiative | Exact main commit | Evidence and boundary |
|---|---|---|
| [GateSmashers](https://github.com/HuffmanMainNode/GateSmashers) | `93304f27f488c167c3f9631fa2d9dfd6fb7e121f` | [Documentation validation](https://github.com/HuffmanMainNode/GateSmashers/actions/runs/53114948748); [source/documentation bundle](https://github.com/HuffmanMainNode/GateSmashers/actions/runs/53114948775) — passed. Generation 01 remains 8 preliminary candidates, 0 admitted builds, 5 unassigned slots. |
| [HuffmanMainNode-Initiative](https://github.com/HuffmanMainNode/HuffmanMainNode-Initiative) | `97469fa7eabb304591f5f330105dc099004229b0` | [Documentation validation](https://github.com/HuffmanMainNode/HuffmanMainNode-Initiative/actions/runs/53114944523); [source/documentation bundle](https://github.com/HuffmanMainNode/HuffmanMainNode-Initiative/actions/runs/53114944497) — passed. Token deployment and financial status are unverified. |

## Integration changes verified on main

- Base Camp PR #2 merged after exact-head Linux/Windows installer lifecycle tests and artifact builds passed. Main post-merge CI is green.
- HCO PR #25, #26 and #27 merged. Main commit `e56ba53275d97170ff7b43bba25119dde07a14e0` passed [Python 3.11/3.12/3.13 Linux/Windows tests](https://github.com/HuffmanMainNode/Huffman-Cyber-Observatory/actions/runs/53200493577) and [reproducible-build verification](https://github.com/HuffmanMainNode/Huffman-Cyber-Observatory/actions/runs/53200493492). The release workflow uses immutable action SHAs and confines OIDC/attestation writes to a tag-only job.
- HCO wheel 0.46.2 is on main; the superseded Dependabot PR #24 was closed with its security/changelog context preserved.
- Community data-pack validation is implemented and passing on Linux/Windows.

## Remaining release gates

- GOV-0001 — MIT LICENSE files are present in six ZERG repositories; verify owner intent, source provenance, dependency compatibility and third-party notices before redistribution.
- REL-0001 — HRI bounded PRE-ALPHA release checklist, clean install/rollback and signed provenance.
- CLIMB-0001 — full active-repository inventory and paginated account-wide open-PR audit.
- Review all target registry and adjacent initiative records before any promotion to 01.01B.

No campaign-wide stable release or HRI permanent release is claimed. A green CI result validates only the checks actually run on the exact commit.


## ZERG component suite and OIX

| Repository | Exact main commit | Evidence | Boundary |
|---|---|---|---|
| [ZERG-HIVE-CORE](https://github.com/HuffmanMainNode/ZERG-HIVE-CORE) | `7aa63ef4b9d595332875ca7ddf56704fecf2db1f` | [Scheduler tests](https://github.com/HuffmanMainNode/ZERG-HIVE-CORE/actions/runs/53096141860); [package build](https://github.com/HuffmanMainNode/ZERG-HIVE-CORE/actions/runs/53096141899) — passed | Scheduler component; do not infer full distributed runtime |
| [ZERG-SAFE-WORKSPACES](https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES) | `ed656303ce999e7f1051a496c845226e2d0ebeb3` | [Workspace tests](https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES/actions/runs/53095488894); [package build](https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES/actions/runs/53095488872) — passed | Workspace isolation component; verify security boundary claims independently |
| [ZERG-WORKER-KIT](https://github.com/HuffmanMainNode/ZERG-WORKER-KIT) | `8e173e8b11f270b69119194ebaa9514705c318d0` | [Source/docs bundle](https://github.com/HuffmanMainNode/ZERG-WORKER-KIT/actions/runs/53093493330); [schema validation](https://github.com/HuffmanMainNode/ZERG-WORKER-KIT/actions/runs/53093493343) — passed | Worker contracts/schema, not proof of production worker runtime |
| [ZERG-TASK-CONTRACTS](https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS) | `4f7b9e65fc078321d81f344130ba0f6a9d496b67` | [Contract tests](https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS/actions/runs/53096146388); [package build](https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS/actions/runs/53096146418) — passed | Contract library |
| [ZERG-RESOURCE-GOVERNOR](https://github.com/HuffmanMainNode/ZERG-RESOURCE-GOVERNOR) | `ab9e6d906545065218270c5ac0214c84055a9e4e` | [Governor tests](https://github.com/HuffmanMainNode/ZERG-RESOURCE-GOVERNOR/actions/runs/53093479331); [package build](https://github.com/HuffmanMainNode/ZERG-RESOURCE-GOVERNOR/actions/runs/53093479298) — passed | Resource-governance component |
| [ZERG-CODING-ECOSYSTEM](https://github.com/HuffmanMainNode/ZERG-CODING-ECOSYSTEM) | `35b3a65f12b6ee2fc60a33c60a0fa3d5c409d5b0` | [Source/documentation bundle](https://github.com/HuffmanMainNode/ZERG-CODING-ECOSYSTEM/actions/runs/53093992892) — passed | Documentation/schema index; no live scheduler runtime claimed |
| [Open-Intelligence-Exchange](https://github.com/HuffmanMainNode/Open-Intelligence-Exchange) | `3cf63c969d7914d6dae2f7d7a7b45d7c34b1f43e` | [OIX CI](https://github.com/HuffmanMainNode/Open-Intelligence-Exchange/actions/runs/53093655433); [package build](https://github.com/HuffmanMainNode/Open-Intelligence-Exchange/actions/runs/53093655423) — passed | Shared interoperability contract |

A refreshed root-file check confirms the six ZERG/agent-fabric repositories above have MIT LICENSE files with the same content blob SHA `47efc493c9ad22ebbdcd344e90a7f1ccb5009998`. This records declared license-file presence only. Source provenance, copied/generated code, dependency compatibility and third-party notices remain under GOV-0001 review.


## HRI release workflow post-merge evidence

- Release workflow hardening PR #7 merged at `73422848cfbcf6546e0ec8e5c9708d008df56e13`. Exact PR-head run [#53203501915](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence/actions/runs/53203501915) passed Ubuntu/Windows, supply-chain and wheel reproducibility. Release package run [#53203501968](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence/actions/runs/53203501968) passed Linux/Windows package builds and skipped tag-only attestation/draft-release on PR validation.
- Post-merge main run [#53203702477](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence/actions/runs/53203702477) passed Ubuntu/Windows, supply-chain and wheel reproducibility. Source/documentation bundle [#53203702421](https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence/actions/runs/53203702421) passed.
- HRI PR #8 merged docs at `cf7f35c01247d5c81fe217db1075587de7cec1dd`.
- HRI remains PRE-ALPHA; no versioned release or tag exists. Clean-host installation, artifact/checksum/SBOM/license inspection and first tag-only provenance attestation remain open release gates.
