# Adversarial hunt
- Install on another platform: the lock file holds the Linux x64 glibc and musl binaries for tsrs and oxlint. Falsified.
- Lock and manifests disagree: npm ci --dry-run succeeds. Falsified.
- Type checker passes everything: a planted type error gives TS2322 and exit 2. Falsified.
- Type-aware lint does nothing: a planted unawaited promise is reported. Falsified.
- Major update of the HTTP adapter breaks the MCP server: the server uses the stdio transport only, and it started and listed 68 tools. Falsified.
- Packed package is broken: both tarballs install and run in the smoke test. Falsified.
- Node 20 install: the lint preset prints an engine warning only; CI does not run lint. Not a bug.
No confirmed bug.
