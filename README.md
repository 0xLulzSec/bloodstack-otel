# bloodstack-otel

OpenTelemetry-style observability in **pure Blood Lang** — traces/spans,
metrics, and structured logs with OTLP/JSON export payload builders and
W3C context propagation. Part of
[Bloodstack](https://github.com/0xLulzSec/bloodstack), the application
layer for Blood Lang.

No FFI, no dependencies. Time is explicit (unix nanoseconds
supplied by the caller). Payload builders perform no I/O; the
optional transport (`OtlpExporter.send` / `BatchExporter`) POSTs
OTLP/JSON over plain HTTP to a **loopback** collector only and
fails closed for https (no TLS implementation here — see Scope
and limits).

**ID entropy:** trace/span IDs come from a ChaCha20 keystream
generator. Production constructors draw a 256-bit key from OS entropy
through the caller-provided `std.sys.Random` service and fail closed
(`None`, never a predictable fallback) when entropy is unavailable:

```blood
let tracer = provide { std.sys.Random.Live } {
    bloodstack_otel.Tracer.from_os_entropy("checkout", "1.2.0", 1000)
}
```

Your package needs the `.Random` capability; this package stays
`caps: []` because the need is caller-passed. Callers holding their
own entropy bytes can use `Tracer.from_entropy_bytes` (≥32 bytes).
The seeded `Tracer.new` remains deterministic for tests/replays —
its entropy is only the 64-bit seed, so a fixed seed such as `42`
mints predictable, colliding IDs across replicas;
`Tracer.new_checked` refuses zero/weak (<2^32) seeds.

## Install

No release tag exists yet for this package (local development version 0.1.0), so there is no pinned `blood pkg add github:…@vX.Y.Z` install to copy today. Clone the repository next to your project and vendor it as a path dependency in `package.blood`:

```blood
Dep { name: "bloodstack_otel", source: .Path { path: "../bloodstack-otel" }, caps: [] }
```

Path dependencies must be workspace members: put a `workspace.blood`
at the common ancestor of your project and the clone, declaring both
(a bare `../bloodstack-otel` path dependency without it is refused by the
toolchain):

```blood
Workspace {
    members: ["app", "bloodstack-otel"]
    toolchain: "0.0.28"
}
```

That is, `app/` (your project; replace `app` with its directory name)
sits next to `bloodstack-otel/` under that ancestor, and the `Dep` above goes in
`app/package.blood`. If your layout differs, adjust the member names
and the `Dep` path together so both still resolve to workspace members.

## Traces

```blood
let tracer = bloodstack_otel.Tracer.new("checkout", "1.2.0", seed, 1000)  // tests; production: from_os_entropy
let root = tracer.start_root("POST /checkout", bloodstack_otel.kind_server(), now_ns)
root.set_str("http.request.method", "POST")
root.set_int("http.response.status_code", 200)

let child = tracer.start_child(root.context, "db.query", bloodstack_otel.kind_client(), now_ns)
child.set_str("db.system", "postgresql")
let _ = tracer.finish(child, end_ns)
let _ = tracer.finish(root, end_ns)

let payload = tracer.export_json()   // OTLP/JSON for /v1/traces, drains the batch
```

- Span kinds: `kind_internal/server/client/producer/consumer` (OTLP 1–5).
- Typed attributes (`set_str/int/float/bool` plus array forms
  `set_str_array/int_array/float_array/bool_array`, exported as
  OTLP `arrayValue`, capped at 128 elements / 4 KiB encoded,
  sanitised element-wise), events, links,
  `record_error` (exception event + error status), status codes
  `status_unset/ok/error` (OK is final, per the OTel API spec).
- Attribute/event/link limits (128 each) plus a cumulative
  event+link attribute budget (2048 per span, enforced at ingest and
  export) with dropped counters exported as
  `droppedAttributesCount` etc.
- Parent-based sampling: root sampling is a ratio
  (`sampler_permille`, 0–1000) over a **keyed** hash of the trace ID
  (salted with this tracer's ID-generator key), so trace IDs cannot
  be ground offline into the sampled bucket. A sampled flag is never
  trusted outright: a remote parent is capped by
  `remote_parent_permille` (default: the same ratio) and a local
  parent by the larger of the two — a genuine local root sampled by
  this tracer already sits under the cap, so its children inherit,
  while a hand-built context with `remote=false` gains nothing.
  Raise `with_remote_parent_permille` only for trusted upstreams.
  Tradeoff: two tracer instances with different keys may disagree on
  the cap for the same remote trace. Recording is rate-limited per second
  (default 10000, `with_rate_limit`). Non-sampled spans are
  non-recording and are never exported, and the finished-span buffer
  is capped (4096, overflow counted) so a stalled exporter cannot
  grow memory without limit.
- Ending a span is idempotent and clamps end ≥ start.

## Metrics

```blood
let meter = bloodstack_otel.Meter.new("checkout", "1.2.0")
let attrs = Vec.new<bloodstack_otel.Attr>()
attrs.push(bloodstack_otel.attr_str("http.route", "/checkout"))

let _ = meter.add_ctx("http.server.requests", "requests served", "{request}",
                      1.0, attrs, now_ns, root.context)
let _ = meter.record_histogram_ctx("http.server.duration", "request duration", "ms",
                                   bloodstack_otel.default_bounds(), 12.5, attrs, now_ns, root.context)
let _ = meter.record_gauge("process.connections", "open connections", "{connection}",
                           7.0, Vec.new<bloodstack_otel.Attr>(), now_ns)

let payload = bloodstack_otel.otlp_metrics_json(meter)   // /v1/metrics
```

- Monotonic counters (`add`, negative deltas rejected), up-down
  counters (`add_updown`), gauges (`record_gauge`), and explicit-bucket
  histograms (`record_histogram`, OTel default bounds available).
- Points are keyed by attribute set (order-insensitive, duplicates
  last-wins, length-prefixed identity so values cannot forge another
  set's key); cumulative temporality by default, delta temporality
  via `DeltaState` (below). Cardinality is capped per
  instrument (default 2000 points, `Meter.with_limits`): excess
  recordings aggregate into an `otel.metric.overflow=true` point
  instead of exploding backend series. The instrument cap is global
  across counters/gauges/histograms, and a global point budget
  (default 20000, `Meter.with_total_point_limit`) bounds total
  series across instruments; non-allowlisted metric attributes are
  dropped (counted) rather than kept as redacted placeholders, so
  junk key names cannot mint series. Limits are clamped at use as
  well as in the setters, and a caller-supplied
  `otel.metric.overflow` attribute is dropped at ingest — that key
  is reserved for the SDK's own overflow point (which stays
  queryable via `counter_value`). Negative histogram values and
  sums that would overflow to Infinity are rejected, and
  `prune_stale(now_ns, ttl_ns)` drops dead series. Histograms track
  count/sum/min/max and bucket counts, with `mean()` and an
  interpolated `histogram_quantile` (None outside q∈[0,1]).
- Sampled **local** span contexts passed to `add_ctx` /
  `record_histogram_ctx` become exemplars in the export (one per
  point, replaced at most once per second so a forged context
  cannot churn the slot, and a future-dated exemplar cannot lock
  it). A remote/propagated context is never an exemplar — its
  trace ID and sampled flag are caller-of-the-request chosen —
  pass the local child span's context instead. Patterned IDs
  (`aaaa…`, `deadbeefdeadbeef`, sequential hex) are also refused,
  so flipping `remote=false` on a parsed context with a forged
  test-style ID mints no exemplar; a random-looking hand-built
  local context remains caller trust.

## Structured logs

```blood
let logger = bloodstack_otel.Logger.new("checkout", "1.2.0", bloodstack_otel.severity_info())
let _ = logger.info("checkout complete", attrs, now_ns, root.context)
let _ = logger.error("payment failed", attrs, now_ns, root.context)

let payload = logger.export_json()        // OTLP/JSON for /v1/logs, drains
let line = bloodstack_otel.log_json(record)  // one-line JSON for stdout pipelines
```

OTel severity numbers (`severity_trace` 1 … `severity_fatal` 21,
valid range 1–24), minimum-severity filtering, a bounded buffer
where a severe record evicts the least severe buffered one instead
of losing to it, dropped/filtered/invalid counters, and automatic
trace/span correlation from the span context. Reserved attribute
keys (`body`, `severity`, `trace_id`, … — including separator
variants like `severity-number` / `trace.id` / `severity/number`
and canonical aliases `level`/`msg`/`timestamp`/`severityText`)
cannot forge `log_json` fields, even when an allowlist entry
matches them. JSON string escaping also `\u`-escapes `<`, `>`,
`&`, DEL, and U+2028/U+2029, so a log body cannot break out of
an HTML/inline-script embedding or split a one-line record in
JS pipelines. `parse_severity` accepts names and numeric
1–24 (leading zeros allowed), after encoding normalisation
(fullwidth/zero-width spellings parse as the same severity).
Out-of-range severities are never clamped into a forged
TRACE/FATAL: `severity_name` returns `UNSPECIFIED`, OTLP export
skips the record, and `log_json` returns `""`.

## Context propagation

W3C Trace Context and Baggage over plain header pairs:

```blood
// outbound
for h in bloodstack_otel.inject_all(propagated) { send_header(h.name, h.value) }
// inbound (header names matched case-insensitively)
let propagated = bloodstack_otel.extract_all(inbound_headers)
let span = tracer.start_child(propagated.span, "handle", bloodstack_otel.kind_server(), now_ns)
```

`traceparent` parsing is strict (lowercase hex, version ≠ `ff`,
non-zero IDs, version `00` has exactly four fields; future versions may
carry extra fields, but no whitespace/control anywhere in the value
and no empty fields; reserved flag bits are ignored, sampled is the
LSB). Header names match case-insensitively but are not trimmed, so
`traceparent ` with trailing whitespace is a different header.
Conflicting duplicate `traceparent` headers reject the context
(identical duplicates, including comma-combined form, are accepted);
multiple `baggage` headers combine, and `tracestate` split across
headers combines before grammar validation (including duplicate-key
rejection) and is dropped if malformed. Baggage keys must be RFC 7230
tokens with no `%XX` escapes (no CRLF/comma header injection, even
through a downstream percent-decoding parser), sensitive keys
(`session`, `token`, `cookie`, …) are dropped on parse and can never
be set or forwarded, properties are re-validated and percent-encoded,
and the header is capped at 64 entries / 8192 bytes. Baggage keys (and property keys) dedup **case-insensitively**,
last wins, so `tenant`/`TENANT` cannot smuggle two values; the
forwarding allowlist still matches exactly, so a case variant is
never forwarded under another spelling's allowance. Attribute keys
likewise dedup case-insensitively. **Extracted baggage is not forwarded by default**: allowlist
each key explicitly —

```blood
let propagated = bloodstack_otel.extract_all(inbound_headers)
let _ = bloodstack_otel.propagated_allow_baggage(mut propagated, "tenant")
let outbound = bloodstack_otel.inject_all(propagated)  // baggage rides only with a valid span
```

## Exporting to a collector

Serialization (any collector, caller owns transport):

```blood
let exporter = bloodstack_otel.OtlpExporter.new(
    "https://collector.example.com:4318", api_key)  // None: invalid base/key
let request = exporter.traces_request(mut tracer)   // Option<OtlpRequest>
// POST request.body to request.url with request.headers using your
// HTTP client, then tracer.ack(peeked_count) once it succeeds.
// metrics_request(meter) / logs_request(mut logger) likewise.
```

Real transport to a local collector (loopback HTTP only), with
batching and retry:

```blood
let exporter = bloodstack_otel.OtlpExporter.new(
    "http://127.0.0.1:4318", "")  // local OTel Collector
let batch = bloodstack_otel.BatchExporter.new(
    exporter, bloodstack_otel.RetryPolicy.default(),
    64,    // max queued requests
    512,   // max spans/records per batch request
    5000)  // flush interval ms (caller-timer hint)
// On your timer / when batch.should_flush(tracer.pending(), now_ms):
let result = provide { std.sys.Net.Live, std.sys.Clock.Live } {
    batch.flush_traces(mut tracer, now_ms)
}
// result.failed / items_remaining report honestly; unacked spans
// stay buffered. flush_logs / flush_metrics /
// flush_metrics_delta(mut delta_state, meter, now_ns, now_ms)
// likewise; enqueue(req) + flush_queue(now_ms) queue pre-built
// requests FIFO in a bounded queue (full = refused + counted).
```

`OtlpExporter` binds a validated collector base and API key to the
payload builders so endpoint, headers, and body cannot drift
apart, and fails closed (`None`) on an invalid base or key —
including a hand-built or mutated exporter, which is re-validated
on every use. `OtlpExporter.new_public` additionally refuses
private/loopback/metadata collectors for a base URL that is not
fully trusted. Building a request sends nothing and drains
nothing (peek semantics). The lower-level `otlp_endpoint` /
`otlp_headers_for` / `*_json` builders remain available.

`send` / `flush_*` perform a real HTTP/1.1 POST, but **only to a
loopback collector** (`localhost` / `127.0.0.1` / `[::1]`): this
package has no TLS implementation, so an https base fails closed
with zero attempts instead of downgrading to plaintext, and a
hand-built request whose URL is not exactly this exporter's
endpoint is refused (the API key cannot be redirected). Delivery
means a 2xx response; 429/502/503/504 and transport failures
retry with bounded exponential backoff (`RetryPolicy`, clamped at
use, `Retry-After` honoured up to a 60s cap), other statuses —
including redirects, never followed — fail permanently for that
request. Batching is explicit: no background thread is spawned,
the caller schedules `flush_*` (see `should_flush`), each batch
acks exactly the prefix it covered, and a failure stops the flush
with everything unacked still buffered/queued in order.

Delta temporality: keep a `DeltaState`, build
`exporter.metrics_delta_request(state, meter, now_ns)` (or
`otlp_metrics_delta_json(state, meter, now_ns)`), POST it, and
`state.commit(meter, now_ns)` only after success — the next delta
then covers exactly the interval since the last commit
(`aggregationTemporality: 1`, unchanged points omitted, monotonic
resets reported at full value and counted, histogram interval
min/max omitted as underivable, gauges passed through). A
backwards `now_ns` fails closed. `flush_metrics_delta` does the
send+commit ordering for you.

`otlp_endpoint` returns `""` for an invalid base: `https` anywhere,
`http` only to loopback (`localhost`/`127.0.0.1`/`[::1]`), and no
userinfo/query/fragment. An API key containing whitespace or CRLF
fails closed (no headers). Prefer two-phase export —
`tracer.peek_json()` → POST → `tracer.ack(count)` (same for the
logger; `requeue` puts a drained batch back) — because
`export_json()` drains before the POST, so a failed POST loses that
batch. `sdk_self_metrics_json(tracer, logger, meter, now_ns)` exports
the dropped/overflow/rate-limited counters so data loss is itself
observable.

Payloads use the OTLP protobuf-JSON mapping: `resourceSpans` /
`resourceMetrics` / `resourceLogs`, 64-bit integers as strings, typed
attribute values (`stringValue`/`intValue`/`doubleValue`/`boolValue`/
`arrayValue`).

## Security defaults

Attribute redaction is an **allowlist per signal**, not a denylist:
only built-in semantic-convention keys for that signal keep their
values at ingest and again at export; every other key's value is
redacted wholesale (a key allowlisted for one signal, e.g.
`service.name` on resources, is still redacted on spans). Custom
keys are opted in explicitly per instance —
`tracer.allow_attr_key("cache.hit")`, `meter.allow_attr_prefix("app.")`,
`logger.allow_attr_key(...)`, `allow_resource_attr_key(...)` — and
sensitive keys (`authorization`, `cookie`, `password`, `token`,
`api_key`, `user.email`, `db.statement`, …) can never be
allowlisted, exact or by prefix — in any spelling: camelCase
(`clientSecret`), dotted/dashed (`api.key`, `pass-word`), and
percent-encoded (`pass%77ord`), and concatenated-lowercase
(`useremail`, `sessioncookie`, `apisecret` — dictionary-segmented,
so `tokenizer`/`author` stay clean) forms are all recognised, and there
are no prefix wildcards in the built-in lists (`otel.custom` /
`exception.custom` grant nothing). Note the metric consequence:
values of non-allowlisted metric attributes collapse into one series
identity until the key is allowlisted. Free text (log bodies, span
names, error messages) cannot be allowlisted, so it is first
encoding-normalised — percent/entity/`\u` escapes of keyword
characters decoded (including double encoding), fullwidth folded to
ASCII, zero-width/bidi/ANSI/control characters stripped, and
Cyrillic/Greek homoglyphs inside ASCII words folded to Latin (pure
non-Latin text is untouched; the normalised text is what exports) —
then scanned for Bearer/Basic credentials, `key=value` secrets
(including compound and concatenated keys like `session_id`,
`passwordHash`, `userpassword`, JSON-quoted keys, and tab/`%20`
separators, non-English credential keywords — `kata sandi`,
`passwort`, `mot de passe`, `contraseña`, `senha`, `пароль`,
`密码`, `パスワード`, … — and accented spellings like `pässword`,
matched without rewriting the exported text), opaque credentials
as path segments (`/password/reset/<token>`, `/users/<uuid>`, long
digit IDs, short opaque codes after any segment —
`/u/Ab3xY9q`, `/s/x7k9p2q8` — and pure-letter codes
(`/u/AbCdEfGhIjKlMn`, consonant-heavy or long all-uppercase runs),
while slugs with trailing numbers, CamelCase words, and version
segments survive) and
query parameters (`?code=`, `&state=`, `?sig=`), standalone opaque
tokens (long mixed-case runs, long hex, padded base64, card-length
digit runs; a bare 32-hex trace ID or UUID is kept for correlation),
JWTs, well-known token shapes (`ghp_…`, `sk_live_…`, `AKIA…`), PEM
private-key blocks, URL userinfo (with or without a password), and
e-mail addresses; baggage values/properties and tracestate pass the
same scan before forwarding. That scan is a denylist, not a proof —
still prefer route templates over raw URLs. Attribute keys/values and
text are length-capped with honest dropped counts — including
export-time truncation of hand-built spans/events/links/logs/
resources, counted once — and `format_baggage_counted` reports how
many baggage entries were dropped (invalid/sensitive/duplicate/
over-cap). A span's `recording`/`sampled` flags are re-checked
against the keyed sampling bucket at `finish`/`requeue`, and the
same span cannot be buffered twice, so a hand-built span cannot
bypass a sampling cap below 1000. Payload builders cap one payload
at a full buffer (4096 spans/records, the meter's point budget);
batch larger volumes with peek/ack — ingest-side overflow is
counted in `sdk_self_metrics_json`. Resource identity is fixed at
construction: `service.name`/`service.version`/`telemetry.sdk.*`
cannot be overwritten by `with_attr` (any case) or by duplicate
hand-built attributes at export (first string occurrence wins), and
an empty service name becomes `unknown_service`.
`Tracer`/`Meter`/`Logger` are not internally synchronised: use one
owner per instance or an external lock.

## Scope and limits

Signal model + payload layer + explicit batching/retry transport
to a loopback collector. Honest limits: **no TLS** — https
collectors are serialization-only (bring your own TLS client, or
run a local collector that forwards upstream); **no background
thread/timer** — the caller schedules flushes; no metric views;
array attributes are homogeneous (string/int/double/bool elements,
capped) with no nested/kvlist values; delta histogram min/max are
omitted. The seeded ID constructor is deterministic by design
(tests/replays); production IDs need
`from_os_entropy`/`from_entropy_bytes`.

## Development

```bash
blood check
blood test --release    # 79 tests (incl. local mock-collector transport)
cd examples && blood run     # demo: headers + traces/metrics/logs payloads
```

Requires Blood 0.0.29+. Blood is pre-alpha; APIs may change with the language.

## License

MIT. Part of [Bloodstack](https://github.com/0xLulzSec/bloodstack) — one
language, one binary, every layer.
