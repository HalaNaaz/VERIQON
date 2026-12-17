# Hackathon MVP Implementation Plan

## 0. Tool readiness
- Verify Tirion can edit a small repository file.
- Verify Omega can complete a real model request.
- Configure SonarQube Cloud analysis.
- Inspect Docker sandbox behavior; do not assume Windows isolation works.
- Add the selected open-source license before public release.

## 1. Vertical slice
- Select one safe, local, deterministic vulnerability fixture.
- Define vulnerable and patched expected behavior.
- Implement input validation and artifact hashing.
- Implement one deterministic verification check.
- Implement persisted job state and report generation.
- Add API/UI after the backend flow works.

## 2. Omega orchestration
- Bounded workflow: intake -> plan -> approved check -> evidence validation -> report.
- Agents cannot invent shell commands or bypass policy.
- Add checkpointing and idempotent resume.
- Use multiple models only for independent review, not as a substitute for evidence.

## 3. Validation and event evidence
- Unit/integration tests for the supported workflow.
- Security tests for input handling and trust boundaries.
- SonarQube Cloud analysis and required quality gate.
- Genuine six-hour unattended run with timestamped logs.
- Genuine process-kill/restart recovery test.
- Demo video (maximum three minutes) and feedback submission.

## Scope rule
Do not start broad repository scanning, broad language support, auto-patching, or SaaS billing until the single vertical slice works.
