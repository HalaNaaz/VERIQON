# VERIQON
**Engineering Trust Through Evidence.**

VERIQON independently checks whether a reported code vulnerability is reproducible and whether a proposed patch actually fixes it.

> Current status: documentation scaffold only. No product feature is implemented yet.

## Hackathon MVP
1. Accept a bounded code sample, a security hypothesis, and optionally a patched version.
2. Validate inputs and hash the submitted artifacts.
3. Run an approved, deterministic check inside a demonstrated isolation boundary.
4. Compare original and patched outcomes using the same check.
5. Run selected regression tests.
6. Produce a report with evidence, timestamps, tool versions, and limitations.

Result states: `CONFIRMED`, `NOT_REPRODUCED`, `PATCH_VERIFIED`, `PATCH_NOT_VERIFIED`, `INCONCLUSIVE`. A clean scan is not proof that code is secure.

## Required event tools
- Tirion for coding.
- Omega for the autonomous agent workflow.
- SonarQube Cloud for quality/security analysis and the required quality gate.

Genuine unattended-run and crash/recovery evidence belongs under `runs/`. Never fabricate logs.

## Development principles
- Evidence before claims.
- Authorized, bounded testing only.
- Never execute untrusted code directly on the host.
- Fail closed if isolation cannot be verified.
- Keep secrets out of source control.
- Never weaken the SonarQube quality gate.

## Repository map
- `AGENTS.md` — instructions for coding agents.
- `docs/` — product, architecture, threat model, and implementation plan.
- `runs/` — genuine timestamped execution evidence.
- `backend/` and `frontend/` — implementation directories (not implemented yet).
