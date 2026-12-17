# Product Requirements

## Goal
Deliver one end-to-end, evidence-backed vulnerability and patch verification workflow for a narrowly supported test case.

## Functional requirements
- FR-01: Accept a sample, vulnerability hypothesis, and optional patched sample.
- FR-02: Validate file types, size limits, and metadata.
- FR-03: Calculate SHA-256 hashes for submitted artifacts.
- FR-04: Create a uniquely identified verification job with explicit states.
- FR-05: Run only allowlisted checks through a reviewed isolation mechanism.
- FR-06: Preserve raw check output separately from normalized findings.
- FR-07: Compare original and patched outcomes using the same check.
- FR-08: Run selected regression tests after patch verification.
- FR-09: Generate a report with hashes, method, tool versions, timestamps, evidence, outcomes, and limitations.
- FR-10: Expose job status and report through a minimal API/UI.

## Non-functional requirements
- Fail closed if isolation cannot be verified.
- Never expose secrets in logs/reports.
- Persist job state so interrupted work can resume.
- Make repeated execution idempotent where practical.
- Make evidence tamper-evident using hashes and append-only run records.
- Audit security-sensitive actions.

## Acceptance criteria
- One documented supported test case completes end-to-end.
- Original and patched samples use the same verification procedure.
- Reports distinguish verified, not reproduced, not verified, and inconclusive.
- Tests cover invalid inputs, execution failure, interrupted jobs, and report integrity.
- No untrusted code is executed on the host.

## Deferred
Broad language coverage, arbitrary repository scanning, exploit generation, automatic patch authoring, and SaaS billing.
