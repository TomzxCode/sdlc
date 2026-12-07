# Observability

## Monitoring Pillars

| Pillar | System | Status |
|---|---|---|
| Metrics | None | Not configured; no `/metrics` endpoint and no metrics SDK wired |
| Logging | Go `log/slog` through `go.kenn.io/kit` logging helpers | In use; structured logs to the process output |
| Tracing | None | Not configured; OpenTelemetry packages appear only as indirect dependencies |
| Profiling | None | Not configured; use the Go pprof toolchain during development |

## Instrumentation Libraries

| Library | Pillar | Configuration |
|---|---|---|
| `log/slog` | Logging | Structured records emitted by the daemon, CLI, sync, and server |
| `go.kenn.io/kit` logging helpers | Logging | Shared logger setup and level handling |
| `internal/telemetry` | Product analytics | Anonymous PostHog events; see `telemetry.md`, unrelated to operational monitoring |

## Log Aggregation

AgentsView is a local-first daemon, so logs go to the terminal or the process supervisor that launched it.
There is no bundled log shipping, retention policy, or sampling layer.

## Tracing

No tracing backend or exporter is configured.
Request correlation relies on structured log fields rather than trace propagation.

## Alerting

| Alert | Source | Routing | Severity |
|---|---|---|---|
| — | — | — | No alerting is configured |

## Dashboards

| Dashboard | Location | Purpose |
|---|---|---|
| — | — | No operational dashboards are bundled |

## Health Checks

| Endpoint / command | Purpose |
|---|---|
| `GET /api/ping` | Liveness probe for the daemon and web UI |
| `GET /api/v1/raw-sync/health` | Reports hosted raw-sync health for the configured target |
| `agentsview daemon status` | Reports whether the local daemon is running |
| `agentsview doctor` | Runs sync and archive diagnostics |

## SLO Reference

No service-level objectives are defined; this is a single-user local daemon, and `service-levels.md` is not present.
