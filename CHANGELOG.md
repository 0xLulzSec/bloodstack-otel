# Changelog

## Unreleased

- Real OTLP transport + batching/retry (`transport.blood`):
  `OtlpExporter.send` POSTs OTLP/JSON over HTTP/1.1 to a loopback
  collector only (https fails closed with zero attempts — no TLS
  implementation, never a plaintext downgrade; hand-built requests
  not matching the exporter's exact endpoint are refused).
  `RetryPolicy` bounded exponential backoff (clamped at use),
  retryable 429/502/503/504 + transport failures, `Retry-After`
  honoured to a 60s cap, redirects never followed.
  `BatchExporter` flushes traces/logs in bounded batches acking
  exactly the covered prefix, queues pre-built requests FIFO in a
  bounded queue, and stops at the first failure with everything
  unacked preserved; scheduling stays caller-owned
  (`should_flush`), no background thread. Proven against a
  scripted local mock collector in tests.
- Array-valued attributes: `attr_str_array` / `attr_int_array` /
  `attr_float_array` / `attr_bool_array` (+ `Span.set_*_array`,
  typed getters), exported as OTLP `arrayValue`, capped at 128
  elements / 4 KiB, sanitised element-wise; malformed hand-built
  encodings and sensitive/non-allowlisted keys redact wholesale.
- Delta temporality: `DeltaState` peek/commit with
  `otlp_metrics_delta_json` / `metrics_delta_request` /
  `BatchExporter.flush_metrics_delta` (temporality 1, unchanged
  points omitted, resets at full value + counted, histogram
  min/max omitted, backwards clock fails closed). Cumulative
  export unchanged.
- `OtlpExporter` / `OtlpRequest`: minimal honest exporter that
  serializes one ready-to-send OTLP/HTTP JSON request per signal
  (url + headers + body, peek semantics, no draining) from the
  existing payload builders. Construction fails closed on an
  invalid collector base or API key and every use re-validates, so
  a hand-built/mutated exporter cannot smuggle an http-to-remote
  or (with `new_public`) metadata/private base. No transport is
  performed or claimed: the caller POSTs and acks after success.

## [0.1.1] - 2027-01-01

### Changed

- Workspace toolchain pin moved from Blood 0.0.28 to Blood 0.0.29; package patch version bumped for the 0.0.29 retest. SHA256SUMS regenerated (workflow file excluded; it is landed separately).

## [0.1.0] - 2026-12-31

- Differential-review hardening round 5 (logging/injection):
  reserved `log_json` keys now strip every non-alphanumeric
  (slash variants such as `severity/number`, `/body`, `trace/id`
  reached `log_json` before, carrying forged values whenever a
  caller allowlist prefix/exact entry matched them) and include
  canonical aliases other pipelines map onto the same fields
  (`level`, `msg`, `message`, `timestamp`, `severityText`,
  `timeUnixNano`, `flags`, `attributes`, `resource`, `scope`);
  JSON string escaping `\u`-escapes `<`, `>`, `&`, DEL, and
  U+2028/U+2029 so log bodies cannot break out of HTML/inline-
  script embeddings (`</script>`) or split one-line records in
  JS pipelines; the credential scan and sensitive-key check now
  cover `client_assertion`, `connection_string`, `database_url`,
  `redis_url`, `mongodb_uri`, `totp`, `mfa_code`,
  `recovery_code`, `backup_code`, `license_key`, `ssh_key`,
  `service_account_key`, and bare `dsn`/`jwt` keys; bare
  GitLab/npm/Hugging Face/Shopify/PyPI/DigitalOcean/Square token
  shapes (`glpat-`, `npm_`, `hf_`, `shpat_`, …) are redacted;
  small-form punctuation (`﹦`, `﹕`, …) folds to ASCII so it
  cannot hide a credential separator. Breaking: `level`/`msg`/
  `message`/`timestamp`-style attributes no longer appear in
  `log_json` (OTLP attributes unaffected); JSON payloads escape
  `<>&` (collectors decode identical text); the newly-sensitive
  keys can no longer be allowlisted.

- Audit fixes: `sanitize_text` PEM-head scan no longer slices
  at a fixed 64-byte offset that can fall inside a multibyte
  character (runtime trap); baggage allowlist dedup is
  exact-spelling (allowing `tenant` no longer swallows a
  later explicit `Tenant` allow) and forwarded entries dedup
  last-wins case-insensitively before the exact allowlist
  match, matching parse/format/get; CI workflow pinned
  (checkout by SHA, installer by SHA-256, `ubuntu-24.04`);
  `SHA256SUMS` regenerated over the full tree and no longer
  lists `.github/workflows/ci.yml`, which the snapshot push
  path cannot update, so the sums verify on the pushed tree.

- Differential-review hardening round 4 (residual surfaces):
  pure-letter path tokens are redacted (mixed-case-transition,
  consonant-heavy, and long all-uppercase segments such as
  `/u/AbCdEfGhIjKlMn`, `/s/xkqzpwvbnmrt`, `/files/QWERTYUIOPASDF`;
  CamelCase words and ordinary slugs survive); exemplars refuse
  patterned IDs (repeated/period/sequential hex, at ingest and
  export, plus non-finite exemplar values), so flipping
  `remote=false` on a parsed forged context mints no exemplar;
  baggage/property keys with `%XX` escapes are refused and
  property values are percent-encoded, closing downstream-decoder
  comma/semicolon/CRLF injection; `traceparent` rejects
  whitespace/control anywhere and empty fields, header names are
  no longer trimmed, identical comma-combined duplicates are
  accepted while conflicting ones still reject, and split
  `tracestate` headers combine before validation; out-of-range
  log severities are never clamped (`severity_name` →
  `UNSPECIFIED`, OTLP export skips, `log_json` returns `""`),
  `parse_severity` accepts leading zeros, reserved `log_json`
  keys include separator variants, and a mutated `min_severity`
  is clamped at use; metric limits are clamped at use (direct
  field assignment past the setter bounds no longer reopens
  cardinality explosion) and a caller-supplied
  `otel.metric.overflow` attribute is dropped at ingest instead
  of spoofing the reserved overflow series; resource identity
  (`service.name`/`service.version`/`telemetry.sdk.*`) cannot be
  overwritten via `with_attr` or duplicate hand-built attributes
  at export (first string wins, counted), and an empty service
  name becomes `unknown_service`. Breaking: long all-uppercase
  and random-looking pure-letter path segments now redact;
  patterned-ID contexts no longer become exemplars; baggage keys
  containing `%XX` are dropped; property values are
  percent-encoded; header names with padding no longer match;
  invalid-severity records vanish from export/`log_json` instead
  of clamping; user-supplied `otel.metric.overflow` attributes
  are dropped; `with_attr` can no longer override resource
  identity (set it in `Resource.new`).

- Differential-review hardening round 3 (residual surfaces):
  free-text credential scan recognises non-English keywords
  (`kata sandi`/`katasandi`, `passwort`, `mot de passe`,
  `contraseña`, `senha`, `wachtwoord`, `пароль`, `密码`,
  `パスワード`, `비밀번호`, Arabic/Hebrew/Persian forms, …),
  accented spellings (`pässword`, `tóken`, combining diacritics)
  matched without rewriting exported text, and `pin=`; short
  opaque path codes after non-action segments (`/u/Ab3xY9q`,
  `/s/x7k9p2q8`, `/files/a1b2c3d4`) are redacted while trailing-
  number slugs and version segments survive; export
  `droppedAttributesCount` is signal-aware and honest for
  hand-built spans (200 attrs → 72, was 0) with event/link budget
  truncation counted once (was double-counted); exemplars refuse
  remote/propagated contexts, a future-dated exemplar cannot lock
  the slot, and same-trace rewrites obey the 1s replace interval;
  `Tracer.finish`/`requeue` re-check hand-built spans against the
  keyed sampling bucket (flags alone no longer beat a cap below
  1000), refuse duplicate buffering of the same span, clamp
  end ≥ start, and export drops self-parent references. Breaking:
  remote contexts no longer become exemplars (pass the local child
  span's context); exemplar same-trace refresh within 1s no longer
  updates; finishing the same span twice now returns false.

- Differential-review hardening round 2 (residual surfaces):
  opaque credentials carried as path segments
  (`/password/reset/<token>`, `/users/<uuid>`, long digit IDs),
  innocuous query parameters (`?code=`/`&state=`/`?sig=`), and
  standalone opaque tokens (padded base64, long hex/mixed runs,
  card-length digits) are redacted from free text; concatenated-
  lowercase credential keys (`useremail`, `sessioncookie`,
  `apisecret`, dictionary-segmented so `tokenizer`/`author` stay
  clean) and assignments (`userpassword=`, `clientsecret=`,
  `email=`, `phone=`) are recognised; baggage/property/attribute
  keys dedup case-insensitively last-wins (forwarding allowlist
  stays exact-match); the sampling bucket is keyed with the
  tracer's ID-generator key so trace IDs cannot be ground into the
  sampled bucket, and a sampled flag is capped for local parents
  too (hand-built `remote=false` contexts gain nothing); metric
  cardinality gains a global instrument cap across signal types, a
  global point budget (`Meter.with_total_point_limit`, default
  20000), and non-allowlisted metric attributes are dropped instead
  of minting series per junk key name; exemplars are one per point
  and replaced at most once per second, spans carry a cumulative
  event+link attribute budget (2048) at ingest and export, and
  export payloads cap spans/records/points/links examined; free
  text is encoding-normalised before scanning (percent/entity/`\u`
  escapes incl. double encoding, fullwidth, zero-width/bidi/ANSI/
  control stripping, homoglyph folding inside ASCII words) and
  `parse_severity` accepts numeric 1–24 after the same
  normalisation. Breaking: `Meter` gains a `max_total_points`
  field (hand-built literals must add it); attribute/baggage keys
  differing only in case now collapse last-wins; exported free text
  is the normalised form; non-allowlisted metric attributes no
  longer appear as `[REDACTED]` placeholders on points; two tracer
  instances with different keys may disagree on the remote-parent
  sampling cap for the same trace.

- Differential-review hardening (redaction / baggage / ID bypasses):
  free-text scan now catches compound keys (`my_password=`,
  `session_id=`, `passwordHash=`), JSON-quoted keys, tab separators,
  `%3D` separators, token-only URL userinfo, `ghp_`/`sk_live_`/`AKIA`
  token shapes and PEM private-key blocks; sensitive-key detection
  covers camelCase, dotted/dashed and percent-encoded spellings;
  built-in allowlists lost their `otel.`/`exception.` prefix
  wildcards; unknown-kind hand-built `Attr`s are sanitised as
  strings; baggage values/properties and tracestate are
  credential-scanned before forwarding; invalid span/link/exemplar
  IDs are refused at finish/requeue/export and `traceparent()`
  renders empty for an invalid context; the recording rate limit
  cannot be reset by a backwards timestamp; patterned
  `from_entropy_bytes` input (repeated period, arithmetic sequence,
  low distinct-byte count) is refused. Breaking: `otel.*` /
  `exception.*` custom attribute values now redact until explicitly
  allowlisted, and an exact allowlist entry ending in `.` no longer
  acts as a prefix.

- Attribute redaction is now an allowlist per signal
  (trace/metric/log/resource) instead of a denylist: non-allowlisted
  keys are redacted at ingest and export, custom keys opt in via
  `allow_attr_key`/`allow_attr_prefix` per instance, and sensitive
  keys can never be allowlisted. Breaking: custom attribute values
  that previously passed now redact until allowlisted; the
  signal-agnostic `attr_json`/`attrs_json` keep only the common
  allowlist (`attr_json_for`/`attrs_json_for` take a signal).
- ID generator is ChaCha20 (was xorshift64*, whose state was
  recoverable from output). `Tracer.from_os_entropy` /
  `IdGenerator.from_os_entropy` draw a 256-bit key from OS entropy
  via caller-provided `std.sys.Random`, fail-closed;
  `from_entropy_bytes` accepts ≥32 caller-supplied bytes.
  `new_checked` now refuses weak (<2^32) seeds, not just zero.
  Breaking: `IdGenerator.state` is gone (key/nonce/counter/buffer +
  `entropy_bits`); seeded IDs differ from previous versions.
- `format_baggage_counted` returns the header plus an honest dropped
  count (invalid/sensitive/duplicate/over-cap); `format_baggage`
  now deduplicates last-wins like `parse_baggage`.

## 0.1.0

First release of bloodstack-otel: OpenTelemetry-style traces, metrics,
and structured logs in pure Blood Lang (requires Blood 0.0.28+), with
OTLP/JSON payload builders and W3C Trace Context + Baggage propagation.
No I/O, no dependencies: explicit timestamps, caller-seeded IDs,
caller-owned transport.

Security hardening included in this version:

- Redaction of sensitive attribute keys and credential patterns
  (Bearer/Basic, key=value secrets, JWTs, URL userinfo, e-mail) at
  every ingest point and at export.
- Baggage: RFC 7230 token keys, sensitive keys dropped and never
  forwarded, explicit per-key allowlist for downstream injection,
  64-entry / 8192-byte caps, validated properties.
- Bounded buffers and cardinality: finished-span cap, per-instrument
  point cap with `otel.metric.overflow` aggregation, instrument cap,
  honest dropped counts on spans/events/links/logs/resources.
- Remote-parent sampling cap and per-second recording rate limit, so
  a forged sampled flag cannot force unbounded recording.
- Collector guards: https anywhere, http only to loopback, no
  userinfo/query/fragment, CRLF-proof API-key headers, two-phase
  peek/ack export so a failed POST loses nothing.
- Strict tracestate grammar, conflicting duplicate traceparent
  rejection, severity/status/name/unit/bounds/quantile validation,
  and `sdk_self_metrics_json` self-observability counters.

Known limits at 0.1.0: no network client, batching timer, or retry
loop; scalar attribute values only; cumulative metrics only; IDs
from a seeded PRNG (superseded by ChaCha20 + OS entropy, above).
