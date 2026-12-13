# Security and Privacy Rules

## Runtime posture

- The service must remain local and offline-capable at runtime after startup.
- Do not introduce cloud dependencies, phone-home behavior, or telemetry.

## Secrets and data

- Never expose secrets, credentials, internal addresses, or personal
  information in committed files (docs, tests, fixtures, config).
- Do not access production servers or services from development or tests.
- Never log raw audio or transcripts by default in future implementations.
  Transcript text logging added later must be opt-in and documented.

## Input handling

- Treat incoming audio, Wyoming protocol events, and whisper.cpp backend
  responses as untrusted input: validate before use, handle malformed data
  gracefully, and never let backend errors crash the handler or leak stack
  traces to clients.

## Networking and resources

- Future HTTP requests must have bounded timeouts (the current handler uses a
  120 s timeout on the inference POST — keep or tighten, never remove).
- Future audio buffering must have configurable size limits to prevent
  unbounded memory growth from a misbehaving or malicious client.
