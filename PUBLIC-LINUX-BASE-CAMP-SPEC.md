# HUFFMAN LINUX BASE CAMP — Public Workstation Specification

**Status:** Active implementation specification. The public repository now contains an early installer and Rusty configuration CLI; it is not yet a complete workstation release.  
**Target:** Independent, local-first Linux engineering and security workstation for beginners through advanced practitioners.

## Mission

Deliver a complete, reproducible development environment that a user can install and operate on their own Linux machine. Each installation is independent. It does not join a central swarm, expose local work to HuffmanMainNode, or require a paid hosted agent service.

The workstation should make professional open-source development, defensive security, authorized security research, public-source OSINT, testing, release engineering, and technical communication accessible to individual developers.

## Non-negotiable operating principles

1. **Local ownership:** projects, credentials, logs, databases, and configuration remain on the user's machine by default.
2. **No hidden connectivity:** no telemetry, remote shell, remote task execution, background upload, or automatic social posting.
3. **No shared swarm requirement:** each workstation is a standalone node. Optional integrations are user-configured and separately permissioned.
4. **Transparent agents:** any AI or automation adapter must disclose its provider, permissions, data flow, cost, and model identity. No fake human profiles or fabricated staff.
5. **Least privilege:** no routine `sudo` use; no root-running agents; separate project workspaces; explicit approval for privileged changes.
6. **Reproducibility:** pinned tool versions where practical, signed/checksummed releases, SBOM, provenance, and documented upgrade/rollback.
7. **Evidence over claims:** every capability has a test, verification method, and limitations statement.
8. **Open-source integrity:** each component's license and redistribution terms are reviewed before bundling. Public GitHub visibility is not a license.
9. **Beginner-safe defaults:** guided setup, explanations, safe presets, and reversible changes; expert mode exposes configuration without weakening defaults.
10. **Linux-first:** initial supported target is Ubuntu/Debian LTS. Fedora and Arch support follow only after CI and install tests exist.

## User experience

### Rookie path
- one-command bootstrap after downloading and verifying the release;
- interactive setup wizard with dry-run preview;
- beginner, developer, security-research, and full-workstation profiles;
- plain-language explanations for each tool and permission;
- guided first project, Git/GitHub setup, test run, and safe OSINT exercise;
- clear warnings before network scans, privileged actions, or data collection.

### Expert path
- modular CLI and configuration files;
- reproducible package manifests and version locks;
- optional containers/VMs for isolated labs;
- task runner, test orchestration, artifact manifests, SBOM and release checks;
- direct terminal access to every installed tool;
- replaceable adapters and no mandatory proprietary cloud service.

## Proposed architecture

```
huffman-basecamp/
  bootstrap/          verified installer, distro detection, preflight
  profiles/           rookie, developer, security, full
  manifests/          tool catalog, versions, licenses, source URLs
  modules/
    dev/              Git, compilers, languages, build systems, editors
    platform/         containers, virtualization, IaC, CI helpers
    security/         defensive audit, hardening, secret scanning, SBOM
    osint/            public-source collection and evidence organization
    reverse/          authorized file triage, static analysis integrations
    data/             SQLite, parsing, notebooks, visualization
    communications/   user-controlled GitHub, Discord, Telegram, X adapters
    docs/             docs, diagrams, API and knowledge tooling
  policy/             permissions, network, privacy, scope and safety
  workspace/          local project templates (not user data)
  tests/              installer, module, security and upgrade tests
  docs/               rookie guide, expert handbook, threat model
```

## Tool families

The initial catalog is a reviewed manifest, not a promise that every package is bundled or installed by default.

| Area | Candidate capabilities |
|---|---|
| Core development | Git, GitHub CLI, Python, Rust, Go, C/C++, Node.js, Java, build tools |
| Editors and terminals | terminal profiles, Neovim, VS Code-compatible options, tmux |
| Containers and infrastructure | Podman/Docker compatibility, Compose, Ansible, Terraform/OpenTofu |
| Quality and supply chain | pytest, Ruff, formatting/linting, Semgrep, Gitleaks, Trivy, Syft/Grype, SBOM and checksum tools |
| Defensive security | system inventory, configuration auditing, firewall tooling, TLS inspection, log analysis, vulnerability validation in owned/authorized environments |
| Reverse engineering | file identification, hashes, Ghidra integration where user installs it, radare2/Cutter, strings/metadata triage, YARA rule workflows |
| OSINT | search/source bookmarks, DNS and certificate transparency lookups, public registry research, URL/domain/IP enrichment from lawful public sources, evidence notes and provenance |
| Data and research | jq, yq, SQLite, CSV/JSON tooling, Jupyter, graph and timeline analysis |
| Documentation | Markdown, diagrams, API clients, docs generation, release-note templates |
| Communication | optional GitHub issue/PR workflows; Discord/Telegram bot development; human-approved outbound social publishing |

Tool inclusion requires license review, source provenance, maintenance review, vulnerability posture, install method, version strategy, and test coverage. No proprietary tools are silently bundled.

## OSINT and cyber safety model

- Default to passive public-source research.
- Active probing is disabled by default and requires a clearly defined authorized scope.
- No credential theft, phishing, malware deployment, persistence, evasion, destructive actions, or unauthorized access workflows.
- No collection or publication of private personal data; minimize retention and preserve source context.
- Store evidence locally with timestamps, source URLs, hashes where appropriate, and analyst notes.
- Provide a scope file for authorized testing: owner, assets, allowed methods, prohibited methods, dates, and stop conditions.
- Include defensive playbooks for patching, exposure review, incident triage, and secure configuration.

## Security design

- Installer verifies release signatures/checksums before execution.
- Installer never pipes an unverified remote script directly into a privileged shell.
- Package managers remain the preferred source for system packages.
- No default root daemon or listening network service.
- Secrets use OS-native credential stores when available; never place tokens in repo files or shell history.
- Per-project workspaces and explicit permission boundaries.
- Optional isolated labs use supported containers/VMs; documentation must state that containers are not equivalent to a hardened VM boundary.
- Network access is visible and opt-in by module.
- Dependency inventory, SBOM, vulnerability scans, license checks, and reproducible build evidence are release gates.
- Update process supports preview, backup, rollback, and verification.
- Threat model covers malicious packages, compromised upstreams, poisoned repositories, prompt injection in retrieved content, unsafe scripts, credential leakage, and local privilege escalation.

## Communications and integrations

GitHub, Discord, Telegram, and X are optional adapters, not control planes. Credentials are stored locally through supported secret stores. Each adapter has narrow permissions, rate limits, audit logs, and a disable switch. Incoming messages are untrusted data and cannot directly execute shell commands, merge code, publish releases, or approve privileged actions. Outbound X posts and public announcements require human confirmation.

## Privacy and independence

- No mandatory account, central API, or subscription.
- No central telemetry endpoint.
- No remote access to a user's workstation.
- No automatic sharing of projects or findings.
- Optional third-party AI providers are off until configured; show what context leaves the machine before sending it.
- Optional sync/backup is user-selected and outside the default runtime.

## Release gates

A public release is blocked until all applicable gates pass:

1. Clean install on supported Ubuntu/Debian versions.
2. Fresh-user and upgrade-path tests.
3. Offline/bootstrap failure behavior and checksum/signature verification.
4. Linux CI for supported distro matrix; Windows is not a target for the Linux workstation itself.
5. Static analysis, unit/integration tests, shell lint, dependency and license audit.
6. SBOM and release manifest generation.
7. No secrets in repository or artifacts.
8. Least-privilege and network-egress tests.
9. Uninstall and rollback tests.
10. Beginner documentation and expert reference reviewed.
11. Every bundled component has a recorded license and source.
12. Known limitations and security review status published.

## Delivery phases

- **P0 — Repository foundation:** license, threat model, architecture, contribution policy, manifest schema, CI skeleton.
- **P1 — Bootstrap:** distro detection, preflight, dry-run, signed manifest verification, safe install/uninstall.
- **P2 — Core workstation:** Git, language toolchains, terminal/editor, test/build utilities.
- **P3 — DevOps and quality:** containers, CI helpers, secret scanning, SBOM, vulnerability and license reports.
- **P4 — Security and OSINT:** passive-first modules, evidence notebooks, authorized-scope guardrails.
- **P5 — Reverse engineering and research:** safe artifact triage, integrations, reproducible analysis workspaces.
- **P6 — Communications:** user-controlled platform adapters with approval gates.
- **P7 — Distribution:** signed releases, checksums, SBOM, reproducibility and rollback evidence.

## Initial scope exclusions

No proprietary commercial software redistribution, no central multi-user swarm, no remote command-and-control, no autonomous social posting, no claim of certification, and no “military-grade/state-level” security label. Security maturity will be stated by tested controls and independent review.

## Public HuffmanMainNode source integrations

The workstation may offer curated links and optional adapters to public repositories only:
- https://github.com/HuffmanMainNode/HUFFMANMAINNODE-2027
- https://github.com/HuffmanMainNode/REVERSE-ENGINEER-EVERYTHING
- https://github.com/HuffmanMainNode/OPEN-RESEARCH-GRID
- https://github.com/HuffmanMainNode/REVERSE-ENGINEERING-TARGETS
- https://github.com/HuffmanMainNode/OPEN-DISTRIBUTED-AGENT-FABRIC
- https://github.com/HuffmanMainNode/ZERG-HIVE-CORE
- https://github.com/HuffmanMainNode/ZERG-TASK-CONTRACTS
- https://github.com/HuffmanMainNode/ZERG-RESOURCE-GOVERNOR
- https://github.com/HuffmanMainNode/ZERG-OBSERVATORY
- https://github.com/HuffmanMainNode/Huffman-Reverse-Intelligence

Private repositories, private issue data, and private credentials must never be embedded or fetched by the public installer.

## Implementation status — 2027-01-01

The public repository is [HUFFMAN-LINUX-BASE-CAMP](https://github.com/HuffmanMainNode/HUFFMAN-LINUX-BASE-CAMP).

**Implemented:** Ubuntu/Debian apt installer with five explicit profiles and dry-run; curated tool-catalog and public-ecosystem JSON manifests; Apache-2.0 license; Linux CI; Rusty CLI commands to create and inspect agent identity, swarm composition, and task-contract templates. The initial Rusty CLI and installer checks passed on commit `40686aec` (Actions run [53091450158](https://github.com/HuffmanMainNode/HUFFMAN-LINUX-BASE-CAMP/actions/runs/53091450158)).

**Not implemented yet:** strict TOML schema validation, task execution, a live AI model adapter, agent scheduler, sandboxed workers, live inter-agent communication, provider-independent model runtime, capability broker, secure update/rollback, signed release artifacts, SBOM/provenance pipeline, Fedora/Arch support, and independent security audit. Template inspection is a basic text check, not a security boundary.

## Current truth

This is an active build specification, not a released workstation. The current installer is an initial package bootstrap, not a complete hardened distribution. Rusty is a configuration scaffold, not an operational AI swarm. No security certification or military/state-level assurance is claimed. Implementation status must be tracked per module with exact commit and test evidence.
