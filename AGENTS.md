# AGENTS.md

Instructions for AI agents working on this repository.

## Project overview

Wyoming speech-to-text adapter for a locally hosted whisper.cpp HTTP inference
server. It speaks the [Wyoming protocol](https://github.com/rhasspy/wyoming)
so Home Assistant (and other Wyoming clients) can use it as an STT backend.
Future deployment target: Docker Compose on Ubuntu with an AMD RX 6700 XT
(Vulkan). Development happens on macOS with the repository-local `.venv`.

## Architecture

- `wyoming_whisper_api_client/__main__.py` — CLI entry point (argparse):
  `--api`, `--uri`, `--model`, `--log-dir`, `--debug`, `--log-format`,
  `--version`. Builds the Wyoming `Info` and starts the `AsyncServer`.
- `wyoming_whisper_api_client/handler.py` — `WhisperAPIEventHandler`
  (wyoming `AsyncEventHandler`). Buffers `AudioChunk` events, converts audio
  to 16 kHz / 16-bit / mono on `AudioStop`, wraps it as WAV, POSTs it to the
  whisper.cpp `/inference` endpoint with `httpx`, and emits a `Transcript`
  event. Optionally saves request audio when `--log-dir` is set.
- `wyoming_whisper_api_client/const.py` — static `WHISPER_LANGUAGES` list.
- `wyoming_whisper_api_client/__init__.py` / `VERSION` — package version
  (single source of truth for both the CLI `--version` and setup.py).
- `script/` — venv-based helper scripts: `setup`, `run`, `test`, `lint`,
  `format`, `package`.
- `tests/` — test fixtures directory.
- `Dockerfile`, `run.sh`, `.github/workflows/docker-publish.yml` — packaging.

## Development workflow

- Use the existing interpreter: `.venv/bin/python`. Do not create a new
  environment or install/upgrade dependencies without being asked.
- Run the app locally:
  `.venv/bin/python -m wyoming_whisper_api_client --api <url> --uri tcp://127.0.0.1:7891 --debug`
  (or `./script/run ...`, which uses the same `.venv`).
- Make small, focused changes. No unrelated refactoring.
- Preserve existing Wyoming protocol and CLI compatibility; this is a
  behavior-preserving fork.

## Coding standards

- Python with type annotations for all new application code.
- Follow existing code style. Tooling (pinned in `requirements_dev.txt`,
  configured in `pyproject.toml` tool sections only): Ruff for linting,
  formatting, and import sorting (`ruff check`, `ruff format`); mypy for type
  checking; pytest + pytest-asyncio (+ pytest-cov) for tests.
- Legacy `setup.cfg`, `.isort.cfg`, and `mypy.ini` remain in the repo but are
  no longer part of the active toolchain.
- Never change application behavior as a side effect of refactoring.
- Preserve both upstream MIT license files (`LICENSE`, `LICENSE.md`) and
  attribution in `setup.py` and README.

## Verification commands

```sh
.venv/bin/python -m pip check                        # dependency consistency
.venv/bin/wyoming-whisper-api-client --version        # entry point works
.venv/bin/python -m ruff check wyoming_whisper_api_client tests
.venv/bin/python -m ruff format --check wyoming_whisper_api_client tests
.venv/bin/python -m mypy wyoming_whisper_api_client tests
.venv/bin/python -m pytest tests
git diff --check                                       # whitespace errors
git status --short                                   # review changed files
```

Unit tests: `.venv/bin/python -m pytest tests` (exit code 5 = no test modules
collected is acceptable until tests exist) — must stay deterministic and
offline (mock HTTP; no GPU, no live server).

## Security notes

- The service must stay local and offline-capable at runtime; no cloud
  dependencies or telemetry.
- Treat incoming audio, protocol events, and backend responses as untrusted.
- Never commit secrets, credentials, internal addresses, or personal info.
- Future HTTP calls need bounded timeouts; audio buffering needs size limits.
- Never log raw audio or transcripts by default.
