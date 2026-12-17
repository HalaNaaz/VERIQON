# Threat Model

## Assets
Submitted source/artifacts, credentials, verification reports/evidence, job state/audit logs, host machine.

## Threat sources
Malicious or malformed code; prompt injection in source/comments/README/test output/model output; compromised dependencies/tools; secret disclosure; runaway agent loops; unsafe shell commands; scanner/model false positives and false negatives.

## Required controls
- Treat submitted content and tool output as untrusted data.
- No arbitrary shell execution based on model output.
- Allowlist tools/commands; require human approval for new execution capabilities.
- Never run untrusted samples on the host.
- Disable network by default in verification workers.
- Enforce file, CPU, memory, process, and wall-clock limits.
- Review/pin dependencies where practical.
- Redact secrets; hash artifacts; preserve provenance.
- Report uncertainty and limitations.

## Abuse cases
Oversized archives/decompression bombs; archive path traversal; prompt injection in source/output; attempts to read host files or environment variables; outbound network attempts; worker crash; duplicate job delivery after restart.
