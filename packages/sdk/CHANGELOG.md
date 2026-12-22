# @autoposting.ai/sdk

## 0.5.6

### Patch Changes

- Add the description, homepage and source repository to the published package.

## 0.5.5

### Patch Changes

- Expose cancel-schedule in the CLI-hosted MCP server using the existing SDK unschedule method, with strict input validation and unchanged Facebook recovery outcomes.

## 0.5.4

### Patch Changes

- 96a7813: Use normal CLI credential precedence when starting MCP, including saved login profiles and explicit API keys. Report missing login without corrupting MCP protocol output.

## 0.5.3

## 0.5.2

### Patch Changes

- b47efd5: Add Facebook Pages beta support with explicit Page selection, six publishing formats, per-Page outcomes, browser connection handoff, and failed-only retry and future recovery scheduling. Preserve Published and Unknown destinations during recovery and support Facebook authoring through the CLI-hosted MCP tools.

  Facebook availability requires a compatible deployed backend and beta access. Personal profiles and Groups are excluded. Unknown outcomes require reconciliation before any new publication.

## 0.5.0

### Minor Changes

- eaa9659: Connect CSV-listed social accounts from coding agents with durable workspace imports, resumable brand preparation, provider approval links, verified connection status and explicit vanity-account confirmation through CLI, SDK and MCP.

## 0.4.1

### Patch Changes

- Require and forward the knowledge-base description already required by the production API. The CLI exposes --description and stdio MCP advertises it, so KB creation succeeds through both transports. SDK creation parameters and examples now include description.

## 0.4.0

## 0.3.6

### Patch Changes

- 0d4ce70: Fix AI clipping and post media over the CLI, SDK and local MCP server: `clips import` sends the brand, `clips render` sends the current edit revision, new `clips draft` turns a rendered clip into a draft post, and `create-post` / `update-post` MCP tools accept media URLs.

## 0.3.5

### Patch Changes

- clips upload: stream local video files to a clip via multipart presigned upload
  - **SDK** — `clips.upload()` drives the full backend flow: init → presigned part URLs → direct `PUT` to storage → complete, with best-effort multipart abort on failure. Reads are chunked (5 GB-safe), part size auto-clamps (5 MB min / 10k-part max), and the presigned `PUT` never carries the API bearer token.
  - **CLI** — `ap clips upload <file> [--brand <id>] [--name <name>]` uploads a local video as a clip. The brand auto-resolves when the workspace has exactly one; with zero or many it asks for `--brand <id>`. `--name` overrides the clip title (defaults to the filename).

  Requires the backend `POST /clips/upload/init` fix (org-scoped clips no longer require a userId) shipped in autoposting-front-back, now live on production.

## 0.3.4

## 0.3.3

### Patch Changes

- posts create: media attachments + platform-specific options, and a per-account selector
  - `posts create` now uploads media and attaches it: `--media <files...>`, `--platform-media <p=path...>`, `--alt-text <text...>`, plus `--platform-text <p=text...>` and per-platform option flags (`--yt-*`, `--ig-*`, `--threads-*`). Unsupported file extensions are rejected before any upload.
  - Per-account targeting when a brand has multiple connected accounts of the same platform: `--account <p=handle|id...>` (handles are case-insensitive, leading `@` optional). With 2+ accounts and no flag, an interactive picker runs on a real TTY; non-interactive contexts fail fast with the list of valid accounts.
  - `posts schedule <id> --cancel` unschedules a post (returns it to draft). `--at` is now optional; provide exactly one of `--at` or `--cancel`.

## 0.3.2

### Patch Changes

- 759f9ee: Bug-squash batch (v0.3.2):
  - **Reject a past `--at`** on `posts create`/`schedule`/`update` before any request — a past schedule time would publish immediately. (#32)
  - **SDK retries transient failures** (network/timeout/5xx) for idempotent requests (GET/PUT/DELETE) with exponential backoff + jitter; POST/PATCH are never retried, to avoid duplicate side effects. `maxRetries`/`retryBaseMs` are configurable. (#38)
  - **`posts delete` warns** when a delete fails after retries, so a still-scheduled post isn't silently orphaned. (#38)
  - **`workspaces list` under API-key auth** now fails fast with actionable guidance (`/orgs` is session-only) instead of a bare "Unauthorized". (#39)
  - **`brands auth-status`** reads the real backend fields: the USERNAME column maps `platformUsername` (was always blank), token status is classified from `expiresAt`/`refreshError` (an expired/refresh-failed token no longer reads "ok"), and a new EXPIRES column shows the expiry. (#33, #34)
  - **`whoami` resolves the server-side identity** (org + auth type) via `GET /auth/profile`, instead of only confirming the key is accepted. (#36)
  - **Spinner shows ✖ on failure**, not a false ✔ — command catch paths now mark the spinner failed. (#37)

## 0.3.1

### Patch Changes

- a6cecee: Fix broken endpoint paths, unwrap the API response envelope, harden the HTTP client and auth flows, and validate command inputs.

  **SDK response envelope (systemic fix):**
  - The backend wraps every success as `{ success: true, data: <payload> }`; the SDK now unwraps it in `client.request()` and returns the inner payload (void deletes → `{}`; non-enveloped bodies pass through). Previously the raw envelope leaked out, so every resource return type was wrong at runtime.
  - All resource return types and CLI/MCP consumers realigned to the real data shapes: bare arrays, `Paginated{ items, total, limit, offset }`, `{ results }`, `{ clips, pagination }` — replacing the fictional `{ data, page, hasMore }` shape.
  - `ideas enrich` now takes `--title/--hook/--angle/--platforms` (the backend enriches an idea object across 1–5 platforms; there is no enrich-by-id route).

  **SDK endpoint corrections** (now match the unversioned backend routes):
  - `workspaces.switch` → `PUT /orgs/active`
  - `ideas.generate` → `POST /ideas/generate-topic`
  - `clips.importUrl` → `POST /clips/import-url`
  - `posts.*` no longer send a bogus `/v1` prefix

  **SDK client hardening:**
  - Base URL resolves with `||` so an empty `NEXT_PUBLIC_API_URL` still falls through to `/api-proxy`; honors `AUTOPOSTING_BASE_URL`.
  - Per-request timeout via `AbortController` with a guaranteed cleanup; fetch failures surface as typed `TIMEOUT` / `NETWORK_ERROR` errors instead of raw rejections.
  - `Retry-After` parsed as either seconds or an HTTP date.
  - Always sends `x-source: sdk`; omits `content-type` for `FormData` uploads so the boundary is set correctly.

  **CLI hardening:**
  - `whoami` now validates the key against the server and reports validity. It degrades to "unverified" (exit 0) when the server is unreachable and only exits non-zero when the key is rejected.
  - Exit codes attached to errors are honored consistently across every command.
  - Credential store: respects `XDG_CONFIG_HOME`, writes atomically (temp + rename) with `0600` permissions, and recovers from a corrupt credentials file.
  - Device-code login: request timeouts and guarded JSON parsing with clear errors.
  - `posts`: validates platforms, status, positive integers, and ISO `--at` timestamps; adds a `--thread` flag for multi-tweet threads.
  - `doctor` reports the honest "credentials configured" (local presence) rather than overclaiming "authenticated".

## 0.3.0

### Minor Changes

- Harden the v0.3 CLI and MCP release path with stricter platform validation, correct package metadata, packed package smoke checks, and audit/typecheck release gates.

## 0.2.0

### Minor Changes

- Initial release of Autoposting CLI and SDK.

  SDK: TypeScript client for the Autoposting.ai API with resources for posts, brands, agents, KB, ideas, clips, carousels, webhooks, billing, usage, and workspaces.

  CLI: 61 commands across 13 domains, device code login, shell completions, MCP server with 51 tools, and doctor/whoami/open/update utilities.
