# Engineering Standard

This standard applies to projects registered in the HuffmanMainNode portfolio. Requirements are risk-based: controls must match the system's actual function, threat surface, and data sensitivity. Cryptography is required when the system's security properties require it—not as decoration.

## 1. Operational completeness

A project seeking VERIFIED or RELEASED status must provide:
- A working implementation of its stated core capability.
- Supported platform and runtime requirements.
- Installation, configuration, operation, upgrade, and removal instructions as applicable.
- Clear input/output contracts and meaningful error behavior.
- Examples that execute against the released implementation.
- A statement of what the system does not do.

A scaffold, mock, placeholder, design document, or unimplemented interface is not an operational system.

## 2. Architecture and maintainability

- Separate concerns and define module boundaries.
- Prefer explicit, typed interfaces where they improve correctness.
- Keep configuration predictable and validate it at boundaries.
- Avoid unnecessary dependencies and hidden network behavior.
- Document trust boundaries, data flows, and privileged operations.
- Provide migration and compatibility notes for breaking changes.

## 3. Security engineering

- Apply least privilege and secure defaults.
- Validate untrusted input and handle malformed data safely.
- Protect secrets; never commit credentials, private keys, tokens, or production data.
- Review dependency provenance, maintenance, licensing, and known vulnerabilities.
- Define a threat model for systems with meaningful security exposure.
- Add negative tests for authorization, validation, parsing, and failure paths.
- Avoid exposing sensitive diagnostics or internal data in errors and logs.

## 4. Cryptographic engineering

Where cryptography is relevant:
- Use established, reviewed algorithms and protocols.
- Prefer vetted libraries and platform cryptographic providers.
- Use secure randomness from appropriate system sources.
- Protect key material and document generation, storage, rotation, revocation, and destruction.
- Use authenticated encryption when confidentiality and integrity are required.
- Verify signatures and certificates against explicit trust policy.
- Define canonicalization, encoding, algorithm agility, and versioning where applicable.
- Test invalid signatures, tampering, replay, downgrade, malformed inputs, and key lifecycle failures as relevant.
- Document cryptographic assumptions and residual risks.

Do not invent a cipher, hash, signature scheme, key exchange, or protocol. Do not add encryption where it does not solve a real threat. A cryptographic claim must identify the property provided and the conditions under which it holds.

## 5. Data quality and provenance

Projects that handle data must document:
- Schema and field definitions.
- Source, collection method, timestamp, and transformation history where relevant.
- Licensing and permitted use.
- Retention, deletion, and privacy controls.
- Synthetic versus real test data.
- Integrity and validation mechanisms where appropriate.

Do not publish private, confidential, stolen, or unauthorized data.

## 6. Testing and verification

- Unit tests cover core logic and boundary conditions.
- Integration tests exercise meaningful component interactions.
- Negative tests cover expected failure modes.
- Security tests address identified threats.
- Reproducible fixtures and test instructions are included.
- CI runs on declared supported platforms and versions.
- Benchmarks disclose hardware, workload, methodology, and baseline.
- A passing CI workflow is evidence of those checks only; it is not a blanket security or quality certification.

Linux is the primary development and CI target. Windows support is added when justified and tested. macOS CI is not part of the default platform matrix.

## 7. Release quality

- No knowingly unresolved critical or high-severity defect at release.
- No suppressed or misleading checks to manufacture green status.
- Versioned source and artifacts.
- Release notes describe actual changes and breaking changes.
- Checksums or signatures are supplied when appropriate.
- Known limitations and supported environments are explicit.
- Installation and basic operation are validated from a clean environment.

## 8. Review and correction

Claims must be traceable to evidence. When a defect or inaccurate claim is found, correct it, rerun relevant checks, and update the public record. Never claim zero failures or perfect security without a defensible and bounded verification basis.
