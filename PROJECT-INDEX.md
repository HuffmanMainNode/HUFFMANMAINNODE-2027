# Project Index

This is the public directory of projects associated with the 2027 HuffmanMainNode program. A listing does not imply operational readiness. Follow each source repository for implementation details and release evidence.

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
- **Known implementation:** Python package and CLI with registry validation and automated tests.
- **Latest CI evidence:** Linux + Windows Python 3.10–3.12 matrix passed: https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID/actions/runs/53063090335
- **Status:** IN DEVELOPMENT
- **Not yet claimed:** A complete reverse-engineering suite or production-ready universal analysis platform.

### 4. REVERSE-ENGINEERING-TARGETS
- **Repository:** https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS
- **Category:** Target registry / research operations
- **Purpose:** Structured records for authorized reverse-engineering targets, evidence, scope, and research status.
- **Known implementation:** Local JSON registry validator and CLI with unit tests.
- **Latest CI evidence:** Linux + Windows matrix passed all six jobs across Python 3.11–3.13: https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS/actions/runs/53074876498
- **Status:** IN DEVELOPMENT
- **Not yet claimed:** Automated collection, target scanning, source authenticity verification, or a multi-user service.

### 5. OPEN-DISTRIBUTED-AGENT-FABRIC
- **Repository:** https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC
- **Category:** Distributed systems / agent infrastructure
- **Purpose:** Architecture for independently operated nodes and policy-controlled distributed task execution.
- **Known implementation:** Public architecture, protocol, threat-model, post-quantum strategy, roadmap, and ecosystem review documentation.
- **Status:** IN DEVELOPMENT — documentation and architecture only; no operational runtime or node-to-node execution is released.
- **Not yet claimed:** A functioning decentralized swarm, production security, or post-quantum implementation.

### 6. HUFFMAN REVERSE INTELLIGENCE (HRI)
- **Repository:** https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence
- **Category:** Reverse-engineering workbench / binary analysis
- **Purpose:** Local-first, evidence-driven analysis workbench for authorized software, binary, firmware, protocol, and technical-artifact research.
- **Known implementation:** Public pre-alpha design documentation and the Evidence-Guided Iterative Reconstruction (EGIR) research specification are in open PR #1.
- **Validation:** Linux + Windows documentation checks passed both jobs: https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence/actions/runs/53074884261
- **Status:** IN DEVELOPMENT — design only; no public analysis engine is implemented or released.
- **Not yet claimed:** Ghidra equivalence, decompilation support, architecture coverage, or benchmark superiority.

## Registration rule

New projects are added only with a real repository URL, a concise description of the problem and function, an honest status, and links to available evidence. Planned work must be labelled planned. A repository with no working implementation must not be described as an operational system.

Use [PROJECT-RECORD-TEMPLATE](PROJECT-RECORD-TEMPLATE.md) for new entries.
