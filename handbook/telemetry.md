# Telemetry

> **Outline, not written yet.** What this page should cover, what our research platform does today, and where to read more. The opinions still have to be written.

## What this should cover

- The three signals: logs, metrics and traces, and which question each one answers
- [Structured logging](https://www.structlog.org/en/stable/why.html): JSON lines with fields you can search, instead of sentences
- Request IDs, so you can follow one request through every service
- [OpenTelemetry](https://opentelemetry.io/docs/what-is-opentelemetry/) as the standard, and the [Collector](https://opentelemetry.io/docs/collector/) that receives, processes and exports your telemetry
- Metrics and dashboards: [Prometheus](https://prometheus.io/docs/introduction/overview/) and [Grafana](https://grafana.com/docs/grafana/latest/)
- Error tracking with [Sentry](https://docs.sentry.io/platforms/python/)
- LLM telemetry: tracing agent runs, and tracking tokens and cost per run
- What not to log: secrets, passwords and personal data

## What our research platform does today

- Structured logging with structlog, with ISO timestamps (`backend/app/augur/config/logging_config.py`)
- The Sentry SDK for FastAPI is a dependency
- Agent runs traced and evaluated with LangSmith and MLflow
- Service logs read through `docker compose logs` (`docs/server-operations.md`)
- No OpenTelemetry, metrics or dashboards yet

## Resources

- [OpenTelemetry for Python](https://opentelemetry.io/docs/languages/python/)
- [structlog documentation](https://www.structlog.org/)
- [Google SRE book: Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)

---

[Back to the levels](../README.md#the-levels)
