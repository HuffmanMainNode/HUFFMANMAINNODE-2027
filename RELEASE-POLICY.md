# Release Policy

A public repository is not automatically a release. A release is a versioned, reviewable delivery of a defined capability.

## Required release record

Each software release should identify:
1. Project name and semantic version where applicable.
2. Source commit or tag.
3. Supported platforms, runtimes, and dependencies.
4. Core capabilities included.
5. Installation and operation instructions.
6. Tests and validation performed, with links or reproducible commands.
7. Security review performed and relevant threat-model coverage.
8. Known limitations and unresolved issues.
9. Artifact names and integrity information where appropriate.
10. License and third-party notices.

## Release gate

Before publishing:
- Confirm the documented core workflow works from a clean environment.
- Run the complete relevant test suite.
- Review dependency and license changes.
- Inspect generated artifacts and verify their names and contents.
- Confirm release notes match the actual version.
- Confirm no secrets, private data, or unauthorized material are included.
- Review outstanding defects and do not knowingly release with unresolved critical or high-severity issues.
- Record the evidence and the exact scope of verification.

## Status discipline

Use VERIFIED only when defined acceptance criteria have passed. Use RELEASED only after a versioned public release exists. Do not use “production-ready,” “enterprise-grade,” “secure,” or “drop-in replacement” without evidence and a precise scope.

## Corrections

If a release is defective, publish a clear advisory, fix or withdraw the affected artifact as appropriate, and preserve an accurate record. Never hide failed checks or rewrite history to imply that a failed release was clean.
