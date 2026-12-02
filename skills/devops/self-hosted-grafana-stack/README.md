# self-hosted-grafana-stack

Boots Grafana, Tempo, Loki, Prometheus, Pyroscope and the OpenTelemetry Collector as plain binaries on macOS or Linux, with no Docker. It carries the version pins, config templates and fixes for the breaking changes each component has shipped recently.

## Example prompts

- "Set up a local observability stack for my project on this M-series Mac without Docker: Grafana, Tempo, Loki, Prometheus, Pyroscope, all fed by one OTel Collector."
- "Tempo 3.1 dies on first write with `permission denied: /var/tempo` even though I set `storage.trace.local.path`. Fix my launcher."
- "The Collector logs look clean but no metrics reach Prometheus. Work out what is missing."

## Example output

```text
Binaries under ~/.myproject/obs/bin (Tempo v3.1.0, Pyroscope v2.3.1, Loki 3.x,
otelcol-contrib from GitHub releases; Grafana and Prometheus from Homebrew).
State under ~/.myproject/obs/<component>/.

Boot order: Tempo -> Loki -> Prometheus -> Pyroscope -> OTel Collector -> Grafana

Flags that matter:
  tempo       -live-store.wal.path=... -live-store.shutdown_marker_dir=...
              -block-builder.wal.path=... (keeps it out of /var/tempo)
  prometheus  --web.enable-remote-write-receiver --storage.tsdb.retention.time=15d
  pyroscope   -architecture.storage=v1 -write-path=ingester
  grafana     --homepath /opt/homebrew/opt/grafana/share/grafana, http_port = 3030

$ scripts/health-check.sh
waiting 20s for stack warm-up...
OK   Tempo        http://localhost:3200/ready
OK   Loki         http://localhost:3100/ready
OK   Prometheus   http://localhost:9090/-/ready
OK   Pyroscope    http://localhost:4040/ready
OK   OTelcol      http://localhost:13133/
OK   Grafana      http://localhost:3030/api/health

$ scripts/otlp-smoketest.sh
trace push: HTTP 200
log push:   HTTP 200
OK: Collector accepted trace + log on http://localhost:4318
```

*Illustrative sample, not a recorded run.*
