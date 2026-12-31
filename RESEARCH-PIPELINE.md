# Research Pipeline

This document defines how a capability moves from an idea to a validated open implementation.

## 1. Nomination

A target proposal must describe:
- The user problem.
- The capability or workflow being investigated.
- Who benefits from an open implementation.
- Publicly observable evidence and permitted access paths.
- Known licensing, privacy, safety, and legal concerns.
- A plausible scope that can be independently validated.

## 2. Evidence collection

Permitted sources include public documentation, published research, standards, public interfaces, permitted APIs, authorized test environments, and appropriately licensed materials.

Record source URLs, publication or access dates, relevant versions, observations, and uncertainty. Distinguish observed behavior from interpretation. Do not use leaked or stolen source, confidential information, private data, credentials, or unauthorized access.

## 3. Capability specification

Define observable inputs, outputs, behavior, error cases, performance expectations, compatibility requirements, and acceptance criteria. Avoid vague claims such as “same as the original.” Specify exactly what is being reproduced and what is intentionally out of scope.

## 4. Feasibility and risk review

Evaluate technical feasibility, licensing, privacy, safety, security, maintenance burden, and whether an independent implementation is justified. A proposal may be rejected, deferred, or narrowed.

## 5. Implementation

Build an independent implementation from the permitted specification and evidence. Keep provenance clear. Do not copy protected code or confidential implementation details. Prefer a small complete capability over a broad nonfunctional surface.

## 6. Validation

Test normal behavior, boundary conditions, malformed inputs, failure paths, security assumptions, and relevant interoperability. Benchmarks must use disclosed workloads and baselines. Independent review is encouraged.

## 7. Publication

Publish source, documentation, license, reproducible setup, tests, limitations, and release evidence. Update the portfolio index and changelog.

## 8. Maintenance or closure

Track issues and compatibility. If the project is no longer viable, archive it with an explanation rather than leaving misleading claims in place.

## Research dossier

Use the dossier format and tooling in [OPEN-CAPABILITY-LAB](https://github.com/HuffmanMainNode/OPEN-CAPABILITY-LAB) where appropriate. The dossier validator checks document structure; it does not independently verify the truth, quality, legality, or completeness of its contents.
