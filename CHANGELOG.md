# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.6.5] - 2026-12-07

### Fixed

- Patterns: tighten the Luhn payment-card rule (`a47`) to major network IIN ranges in contiguous or standard `4-4-4-4` / `4-6-5` / `4-6-4` groupings with `handling: value_only` and a non-alphanumeric/non-dot left anchor, eliminating false positives on `ls -la` columns, date strings, Go pseudo-versions, floating-point decimals, and space-separated integers while preserving real payment-card detection (`#30`).

## [0.6.4] - 2026-11-13

### Fixed

- Tokenizer (Go): the prefilter probe and the `data_block_line` scan ran the unanchored rule regex at every candidate offset, so each miss scanned the rest of the body. On tool-output-heavy bodies (about 2,700 `:` for the Asana rule `a39`) a 220 KB request took 100-300 s of CPU and hit the gateway timeout; with an anchored probe it takes under 50 ms. The Python tokenizer was not affected (`#24`).

## [0.6.3] - 2026-11-13

### Added

- Patterns: new stand-in-only `checksum: luhn|iban` rule modifier that drops a match unless the checksum holds; tier A gains payment card number (Luhn) and IBAN (ISO 13616 mod-97) rules (appended as `a47`, `a48`). Python and Go loaders both support it (`#16`).
- Tokenizer: skip base64 image payloads so they are neither scanned nor rewritten: `data:image/*;base64,` data URIs and Anthropic `image` source blocks (`#23`).

### Fixed

- Patterns: the Meta/WhatsApp `EAA` token rule now sets `key_boundary`, so base64 image data containing `EAA` is no longer rewritten (`#22`).
- Turns: `ExtractStrings` visits object keys in a deterministic order (flaky test) (`#19`).

## [0.6.2] - 2026-11-09

### Added

- Patterns: tokenize Asana personal access tokens (`<ver>/<user gid>/<token gid>:<32 hex>`) in tier A (`#14`).
- Patterns: tokenize ElevenLabs API keys, Twilio key SIDs, Notion integration tokens (`ntn_`), Grafana service account and cloud tokens, k3s/RKE2 join tokens, and Meta/WhatsApp access tokens in tier A (`#15`).

## [0.6.1] - 2026-11-08

### Fixed

- extproc: send empty gRPC response headers immediately on stream start to prevent agentgateway client initialization timeouts on large requests (`#12`).
- ci/e2e: provide `uv` with `--no-project --with pyyaml` in `scripts/twin.sh` to ensure full and green E2E test runs (`#13`).

## [0.6.0] - 2026-11-06

### Changed

- Complete rewrite from Python to Go for high performance and low memory footprint.
- Single static binary in a distroless container (`gcr.io/distroless/static:nonroot`).
- Simplified architecture: single-process concurrency with goroutines instead of multi-process worker pool (`STANDIN_TOKENIZE_WORKERS` and `STANDIN_TOKENIZE_OFFLOAD_BYTES` removed).
- Built-in gRPC health check service, Prometheus metrics on `:9102`, and graceful drain handling.
- Streaming response fail-open restoration (`Abandon()`) for robustness under unexpected errors.

## [0.5.0] - 2026-11-06

### Added

- Tier B rule 6: kubeadm bootstrap tokens in kubeconfigs/join configs
  (`token: abcdef.0123456789abcdef`).
- Tier B rule 7: kubeconfig auth-provider (OIDC) client secrets
  (`client-secret` and `idp-certificate-authority-data`).
- Renovate bot configuration with automerge enabled for non-major updates.

### Changed

- Renamed PyPI package to `agent-stand-in` for publication.
- `scripts/twin.sh`: retry container image pulls up to 3 times to withstand
  transient registry timeouts in CI.

## [0.4.1] - 2026-10-30

### Fixed

- `STANDIN_COUNT_NEW`: a body whose tokenize raised (passed through,
  `outcome="error"`) skipped the new-turn count. It is now counted once,
  inline and in the worker pool; a count that fails on such a body is
  `standin_errors_total{phase="count_new"}` as before.

## [0.4.0] - 2026-10-29

### Added

- `STANDIN_COUNT_NEW` (default `false`): count Tier A-D matches in the newest
  turn of each request only (Anthropic Messages, OpenAI Chat, Responses with
  and without `previous_response_id`), as `standin_new_matches_total`,
  `standin_turn_scope_total` and `standin.new_a`..`new_d` metadata. Bodies
  are never changed by the count; it has a 2 s budget and failures count as
  `standin_errors_total{phase="count_new"}`.
- Tier C (7 contextual `key=value` rules) and Tier D (generic `password=`)
  in `patterns.yaml`, count-only, copied from the gateway audit rules.

### Changed

- `load_raw()` returns all four tiers; `load_rules()` still returns A and B.
- The tokenizer is built before the worker pool so a bad pattern fails fast.

## [0.3.0] - 2026-10-29

### Added

- Tier B rule 5: API-key request headers (`x-api-key`, `x-plex-token`,
  `x-nsone-key`, `x-gitlab-token`, `private-token`, `x-vault-token`), value
  only, 16+ chars. Hex values are not rejected: the header name is the signal.

## [0.2.0] - 2026-10-28

### Added

- Request body cap: bodies over `STANDIN_MAX_BODY_BYTES` (32 MiB default)
  pass through unredacted, counted as `outcome="oversize"`.
- Worker-pool tokenizing: bodies of `STANDIN_TOKENIZE_OFFLOAD_BYTES` or more
  are scanned in a spawned worker process (`STANDIN_TOKENIZE_WORKERS`).
- Drain-before-stop on SIGTERM (`STANDIN_DRAIN_SECONDS`): gRPC health goes
  `NOT_SERVING` via the standard grpc health servicer while new streams are
  still accepted, then GOAWAY and `STANDIN_SHUTDOWN_GRACE`.
- gRPC keepalive options matching agentgateway's ping behaviour, and
  `STANDIN_MAX_CONCURRENT_STREAMS` cap on concurrent gRPC calls.
- `STANDIN_ALLOW_DEFAULT_SALT`; enforce without `STANDIN_SALT` now fails fast
  (exit 2).
- Metrics: `standin_active_streams`, `standin_cache_hits_total`, new
  `outcome="oversize"`, new phases `tokenize_pool` and `response_abandon`.
- Structured JSON restorer for non-streamed `application/json` responses:
  buffered to end of stream, restored per string with correct escaping.
- Ten new Tier A rules (AWS STS, Stripe webhook secrets, Slack app-level,
  HashiCorp Vault, GitLab runner/CI, npm legacy `_authToken`, Databricks,
  DigitalOcean, Supabase, PlanetScale) and `oat01` in the Anthropic rule
  (39 Tier A rules total).
- Derived prefilters: literal prefixes are extracted from each pattern
  automatically; explicit `required`/`lead` only needed when a pattern does
  not start with literal text (`required: []` disables).
- Pattern modifiers: `reject` (regexes fullmatched against the would-be
  value), `key_boundary`, and `(?P<value>...)` support for `value_only`.
- CI: pyright, coverage, Python 3.13 matrix, pinned actions, SBOM/provenance
  on image builds, PyPI trusted publishing, dependabot, multi-stage
  digest-pinned image, e2e twin job.
- `scripts/twin.sh` docker support via `CONTAINER_RUNTIME`.

### Changed

- Empty `STANDIN_SALT` now means the built-in default salt (same as unset);
  enforce refuses it.
- Invalid settings (bad integer, float, boolean, or mode) exit with code 2 at
  startup.
- Kubernetes example uses grpc readiness/liveness probes (no preStop hook),
  768Mi memory request, and `terminationGracePeriodSeconds: 640`
  (10 drain + 600 grace + 30 slack).

### Fixed

- Tool-call `arguments` in non-streamed JSON responses get placeholder values
  escaped the right number of times (JSON inside a JSON string), instead of
  one level short.

## [0.1.0] - 2026-10-25

First standalone release, extracted from the private homelab repository where
it ran in front of GitHub Copilot via agentgateway v1.6.0 (shadow, then
enforce).

### Added

- Envoy ext_proc `ExternalProcessor` (grpc.aio) for agentgateway, with
  `fullDuplexStreamed` request and response legs.
- Request tokenizer: Tier A (29 vendor-prefixed token patterns) and Tier B
  (5 key-material patterns) from `patterns.yaml`, matched per decoded JSON
  string literal; value-only replacement for key=value rules, PEM blocks as
  one span, base64 lines only inside PEM or under `data:` keys.
- Deterministic placeholders `<<secret-` + 12 hex + `>>` (salted BLAKE2b),
  stable across turns so upstream prompt caches keep hitting.
- Response restorers: SSE-aware (OpenAI chat completions, Anthropic messages,
  OpenAI Responses delta channels, including tool-call arguments) and a
  byte-level restorer for plain JSON, holding at most 22 bytes.
- `shadow` and `enforce` modes, per-request counts as ext_proc dynamic
  metadata (`standin`), Prometheus metrics (`standin_*`, counts only), gRPC
  health, graceful SIGTERM drain.
- Container image (non-root, read-only root filesystem), Kubernetes and
  agentgateway examples, `scripts/twin.sh` local end-to-end test.

### Changed (relative to the in-tree version)

- Renamed from the in-tree names: Python package (now `standin`),
  environment variables (now `STANDIN_*`), metric names (now `standin_*`) and
  the ext_proc dynamic-metadata key (now `standin`). The placeholder format is
  unchanged.
- The built-in default salt changed, so placeholders produced without
  `STANDIN_SALT` differ from the in-tree version. Placeholders produced with an
  explicit salt are unchanged.
