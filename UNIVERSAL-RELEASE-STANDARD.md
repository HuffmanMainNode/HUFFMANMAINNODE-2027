# Universal Independent Release Standard

**Applies to:** original HuffmanMainNode public software, schemas, documentation projects and independently maintained components. Forks and imported upstreams retain their own licensing and provenance obligations.

## Release classes

Every repository must declare one release class. Do not package every repository as if it were the same kind of product.

| Class | Deliverable | Required evidence |
|---|---|---|
| Executable software | Platform package, binary or installable wheel | Tests, clean install, CLI/runtime smoke test, dependency checks, SBOM, checksums |
| Python library/CLI | Source distribution and wheel | Linux/Windows supported matrix, full tests, Twine check, clean-wheel install and CLI smoke test |
| Rust CLI | Platform-specific binaries or packages | `cargo fmt --check`, tests, build, installed binary smoke test, checksums |
| Android application | APK/AAB and reproducible-build evidence | Gradle tests/build, two independent build comparisons, checksums and attestations |
| Schema/protocol | Versioned schema and conformance vectors | Positive/negative validation, compatibility tests, examples, checksums |
| Source/documentation project | Tagged source archive and checksums | Link validation, schema/manifest checks where applicable, license and provenance review |
| Catalog with external tools | Catalog-only archive and submodule manifest | Explicitly exclude third-party tool payloads unless their licenses and provenance are verified |
| Data/archive repository | Scoped data package only after rights review | Source provenance, redistribution rights, privacy review, dataset license and removal policy |

## Versioning and tag policy

- Stable release: `vMAJOR.MINOR.PATCH`.
- Pre-release: `vMAJOR.MINOR.PATCH-alpha.N`, `-beta.N`, or `-rc.N`.
- Every tag must point to the exact commit whose tests and package artifacts were verified.
- Never move or overwrite a published release tag.
- Do not publish a stable version while required platform jobs are pending, skipped without explanation or failed.
- Do not promote an Actions artifact from a different commit into a release.

## Required artifact contents

### Python
- `dist/*.tar.gz` source distribution.
- `dist/*.whl` wheel.
- Twine metadata validation.
- Clean environment wheel installation, `pip check`, and CLI smoke test.
- `SBOM.cdx.json` or a documented equivalent.
- `SHA256SUMS` generated after all artifacts are complete.

### Rust
- Platform-specific binary or archive, including Linux and Windows where supported.
- Version output and `--help` smoke test.
- `SHA256SUMS`.
- Build toolchain and target recorded in release notes.

### Source and documentation
- Exact tagged source archive.
- `LICENSE`, `README.md`, security/reporting policy, schemas, examples and relevant docs.
- `SHA256SUMS`.
- External submodules and datasets listed separately with their original license and source.

### Android
- APK/AAB build outputs, checksums and reproducible-build comparison.
- Explicitly state whether packages are signed, unsigned, debug or production.
- Never imply that an unsigned APK is a production-signed application.

## Quality and security gates

1. Verify exact commit and clean source tree.
2. Run full tests on supported operating systems and language versions.
3. Run formatting, lint, type and dependency checks that the project declares.
4. Test the installed package, not only the source checkout.
5. Verify every generated checksum.
6. Generate an SBOM and preserve dependency/license notices.
7. Review secrets, private data, provenance, third-party code and datasets.
8. Review threat model, permissions, network behavior and uninstall/rollback.
9. Confirm documentation accurately distinguishes implemented, planned and unsupported capabilities.
10. Record artifact digests, workflow URLs, commit SHA, toolchain and known limitations.

## Cross-repository compatibility

- Integrate only through versioned schemas and explicit adapters.
- Pin cross-repository dependencies to immutable commits or published versions.
- Update dependent repositories when a schema or adapter changes.
- Add an integration test at the consumer repository, not only a unit test in the provider.
- A successful package build proves distribution mechanics, not that components are interoperable.
- A local task queue is not a worker runtime; a worker manifest is not competence; a container is not a hardened VM.

## Current campaign conventions

- Linux and Windows CI are the default supported platforms; do not add macOS runners unless the maintainer explicitly changes this.
- Prefer reproducible source builds and checksums; add SBOM and attestations for executable packages.
- Keep release artifacts independent and installable; no mandatory central service, telemetry or provider lock-in.
- Use local-first defaults, deny network and secret access unless explicitly scoped, and require human approval for external side effects.
- Source-only repositories must not be described as executable products.
- Forks, third-party tools, external submodules, data collections and archives must retain original licensing and provenance.
- Project-Helios-US-Archive remains blocked from universal packaging pending rights/provenance review. Curated-Modern-OSINT-Tools publishes a catalog-only bundle; it does not bundle its external tools.

## Release record template

For every published version, record:

- Repository and release tag:
- Exact commit SHA:
- Release class:
- Supported OS / architecture / runtime versions:
- Workflow run URLs:
- Artifact names and SHA-256:
- SBOM / attestation links:
- License and provenance review:
- Installation and rollback instructions:
- Known limitations and security boundaries:
- Human release approval:
