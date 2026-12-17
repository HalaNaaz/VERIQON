# Run Evidence

Store genuine evidence under `runs/<run-id>/`.

Each run should include:
- `run.json`: run ID, UTC start/end, purpose, tool/model versions, configuration summary (no secrets), final status.
- `events.jsonl`: timestamped state transitions/actions.
- Relevant redacted output or report artifacts.

Never fabricate, backdate, or stage evidence. Never commit credentials or private data.
