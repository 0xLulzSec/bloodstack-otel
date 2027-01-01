# Examples

Run the package demo from the repository root:

```bash
cd examples && blood run
```

It starts a root server span with a client child span, records a
counter, histogram, and gauge, emits a correlated log record, and
prints the propagation headers plus the OTLP/JSON payloads
(traces with an array attribute, cumulative + delta metrics, logs)
exactly as they would be POSTed to a collector.
The demo source is `main.blood` in this directory.
