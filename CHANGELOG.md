# Changelog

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

Known limits: no network client, batching timer, or retry loop;
scalar attribute values only; cumulative metrics only; IDs from a
seeded PRNG (seed from OS entropy in production), not a CSPRNG.
