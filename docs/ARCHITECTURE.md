# Initial Architecture

## Proposed components
- UI: Next.js + TypeScript.
- API: Python + FastAPI.
- Persistence: PostgreSQL for job metadata/state; bounded artifact storage for evidence.
- Orchestration: Omega-hosted agent workflow.
- Coding: Tirion.
- Quality gate: SonarQube Cloud.
- Verification worker: policy-controlled isolated execution environment.

## Trust boundaries
1. Browser to API.
2. API to database/artifact storage.
3. Orchestrator to verification worker.
4. Worker to untrusted submitted code.
5. Agent/model output to deterministic validators.

## Core rule
LLMs may propose tests or explain evidence. Recorded deterministic checks determine verification status. Model output alone is never proof.

## Job lifecycle
`RECEIVED -> VALIDATING -> QUEUED -> RUNNING -> EVALUATING -> COMPLETED`
Failure states: `REJECTED`, `FAILED`, `INCONCLUSIVE`, `CANCELLED`.

Persist state transitions. After restart, resume from the last committed step and avoid repeating completed side effects.

## Isolation gate
Do not execute samples until the team has demonstrated an active container/VM boundary, restricted filesystem, network disabled by default, enforced CPU/memory/process/time limits, and cleanup/reset after execution. If any property cannot be verified, keep execution-based checks disabled and use safe static checks/fixtures.
