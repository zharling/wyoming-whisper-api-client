# Development Rules

## Scope and approach

- This is a behavior-preserving fork: do not change application behavior or
  Wyoming protocol compatibility unless the assignment explicitly requires it.
- Prefer small, focused changes. No unrelated refactoring.
- Preserve existing CLI compatibility (`--api`, `--uri`, `--model`,
  `--log-dir`, `--debug`, `--log-format`, `--version`).
- Only modify files within the assignment scope. Never touch application
  source, existing tests, scripts, Dockerfiles, workflows, or license files
  unless the assignment says so.

## Environment

- Use the existing `.venv/bin/python` interpreter. Do not create new
  environments.
- Development tooling is pinned in `requirements_dev.txt` (ruff, mypy, pytest,
  pytest-asyncio, pytest-cov) and configured centrally in `pyproject.toml`
  (tool sections only). Do not install or upgrade dependencies unless the
  assignment says so.
- Dev Python on macOS is 3.14.10; production is 3.14.4 — keep code compatible
  with both.
- Active toolchain: Ruff (lint + format + import sorting), mypy, pytest,
  pytest-asyncio, pytest-cov — all pinned in `requirements_dev.txt` and
  configured in `pyproject.toml` (tool sections only).

## Code standards

- Use type annotations for all new application code.
- Follow existing code conventions: module docstrings, `_LOGGER =
  logging.getLogger(__name__)`, asyncio patterns used in `handler.py`.
- Keep `VERSION` / `__init__.py` as the single source of truth for the version.
- Preserve both upstream MIT license files and attribution.

## Verification

Before finishing any change, run:

```sh
.venv/bin/python -m pip check
.venv/bin/wyoming-whisper-api-client --version
.venv/bin/python -m ruff check wyoming_whisper_api_client tests
.venv/bin/python -m ruff format --check wyoming_whisper_api_client tests
.venv/bin/python -m mypy wyoming_whisper_api_client tests
.venv/bin/python -m pytest tests
git diff --check
git status --short
```

Never commit or push unless explicitly asked.

## Stopping conditions

- Do not repeatedly execute successful verification commands.
- If a check fails, attempt one targeted correction before
  rerunning the affected check.
- If the correction fails, stop and report the blocker.
- Do not expand the assignment scope without approval.
- Report changed files, verification results, and outstanding issues.
