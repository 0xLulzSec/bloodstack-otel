# bloodstack-otel

OpenTelemetry-style observability in **pure Blood Lang** — traces/spans,
metrics, and structured logs with OTLP/JSON export payload builders and
W3C context propagation. Part of
[Bloodstack](https://github.com/0xLulzSec/bloodstack), the application
layer for Blood Lang.

No FFI, no dependencies, no I/O: time is explicit (unix nanoseconds
supplied by the caller), trace/span IDs come from a seeded generator the
caller seeds from real entropy, and the caller POSTs the JSON payloads
built here to its collector. Every behaviour is therefore deterministic
and testable without clock, random, or network capabilities.

**Seed warning:** the ID generator is xorshift64*, not a CSPRNG. Seed
each process with at least 64 bits of OS entropy
(`Tracer.new_checked` refuses a zero seed); a fixed seed such as `42`
in examples/tests is for demos only — replicas sharing a seed mint
colliding, predictable trace IDs.

## Install

```bash
blood pkg add github:0xLulzSec/bloodstack-otel@v0.1.0 --name bloodstack_otel
```

Or vendor the package and add it as a path dependency in `package.blood`.

## Traces

```blood
let tracer = bloodstack_otel.Tracer.new("checkout", "1.2.0", seed, 1000)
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
- Typed attributes (`set_str/int/float/bool`), events, links,
  `record_error` (exception event + error status), status codes
  `status_unset/ok/error` (OK is final, per the OTel API spec).
- Attribute/event/link limits (128 each) with dropped counters that are
  exported as `droppedAttributesCount` etc.
- Parent-based sampling: local children follow the parent's sampled
  flag; root sampling is a deterministic ratio (`sampler_permille`,
  0–1000) over the full trace ID. A **remote** parent's sampled flag
  is additionally capped by `remote_parent_permille` (default: the
  same ratio), so an attacker sending `traceparent: …-01` cannot
  force 100% recording; raise it with `with_remote_parent_permille`
  only for trusted upstreams. Recording is rate-limited per second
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
  set's key); cumulative temporality. Cardinality is capped per
  instrument (default 2000 points, `Meter.with_limits`): excess
  recordings aggregate into an `otel.metric.overflow=true` point
  instead of exploding backend series. Instrument count is capped
  too, names/units are validated, negative histogram values and
  sums that would overflow to Infinity are rejected, and
  `prune_stale(now_ns, ttl_ns)` drops dead series. Histograms track
  count/sum/min/max and bucket counts, with `mean()` and an
  interpolated `histogram_quantile` (None outside q∈[0,1]).
- Sampled span contexts passed to `add_ctx` / `record_histogram_ctx`
  become exemplars in the export.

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
keys (`body`, `severity`, `trace_id`, …) cannot forge `log_json`
fields.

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
carry extra fields). Conflicting duplicate `traceparent` headers
reject the context; multiple `baggage` headers combine. `tracestate`
is grammar-validated (including duplicate-key rejection) and dropped
if malformed. Baggage keys must be RFC 7230 tokens (no CRLF/comma
header injection), sensitive keys (`session`, `token`, `cookie`, …)
are dropped on parse and can never be set or forwarded, properties
are re-validated, and the header is capped at 64 entries / 8192
bytes. **Extracted baggage is not forwarded by default**: allowlist
each key explicitly —

```blood
let propagated = bloodstack_otel.extract_all(inbound_headers)
let _ = bloodstack_otel.propagated_allow_baggage(mut propagated, "tenant")
let outbound = bloodstack_otel.inject_all(propagated)  // baggage rides only with a valid span
```

## Exporting to a collector

```blood
let url = bloodstack_otel.otlp_endpoint("https://collector.example.com:4318", "traces")
let headers = bloodstack_otel.otlp_headers_for("https://collector.example.com:4318", api_key)
// POST payload to url with those headers using your HTTP client
```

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
attribute values (`stringValue`/`intValue`/`doubleValue`/`boolValue`).

## Security defaults

Every ingest point (span/log/metric/resource attributes, error
messages, log bodies) and the export boundary sanitise: sensitive
keys (`authorization`, `cookie`, `password`, `token`, `api_key`,
`user.email`, `db.statement`, …) are redacted wholesale, and free
text is scanned for Bearer/Basic credentials, `key=value` secrets,
JWTs, URL userinfo and e-mail addresses. Attribute keys/values and
text are length-capped with honest dropped counts. This is a
denylist, not a proof — still prefer route templates over raw URLs
and keep PII out of attributes. `Tracer`/`Meter`/`Logger` are not
internally synchronised: use one owner per instance or an external
lock.

## Scope and limits

This is the signal model + payload layer, not an SDK with background
exporters: there is no network client, batching timer, or retry loop —
the caller owns transport and scheduling. Attribute values are scalar
(string/int/double/bool); array-valued attributes are not supported yet.
Metrics are cumulative only (no delta temporality or views). IDs come
from a seeded PRNG (see seed warning above), not a CSPRNG.

## Development

```bash
blood check
blood test --release    # 33 tests
cd examples && blood run     # demo: headers + traces/metrics/logs payloads
```

Requires Blood 0.0.28+. Blood is pre-alpha; APIs may change with the language.

## License

MIT. Part of [Bloodstack](https://github.com/0xLulzSec/bloodstack) — one
language, one binary, every layer.
