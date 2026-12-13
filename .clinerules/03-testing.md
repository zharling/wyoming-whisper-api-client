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

- Future test stack: pytest and pytest-asyncio, run via
  `.venv/bin/python -m pytest tests`. Do not install or configure them until
  instructed.

## Integrity

- Never weaken, skip, or delete tests merely to make them pass. If a test fails
  because of a real behavior change, investigate and fix the cause, or surface
  the issue.
