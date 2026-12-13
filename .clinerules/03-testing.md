# Testing Rules

## Principles

- Tests must be deterministic and isolated: no network access, no reliance on
  wall-clock timing or execution order, no shared mutable state.
- Mock external HTTP services (the whisper.cpp inference endpoint) at the
  transport/client boundary.
- Unit tests must not require a GPU, Home Assistant, or a live Whisper server.
- Do not access production infrastructure during tests.

## Coverage expectations

- Test successful requests as well as failure paths: HTTP errors, malformed or
  missing JSON responses, connection failures, and unexpected Wyoming events.
- Audio fixtures in `tests/` are 16 kHz 16-bit mono; reuse them where possible.

## Tooling

- Test stack (pinned in `requirements_dev.txt`): pytest, pytest-asyncio,
  pytest-cov. Run via `.venv/bin/python -m pytest tests`; configure pytest
  options in `pyproject.toml` (`[tool.pytest.ini_options]`), not new ini files.

## Integrity

- Never weaken, skip, or delete tests merely to make them pass. If a test fails
  because of a real behavior change, investigate and fix the cause, or surface
  the issue.
