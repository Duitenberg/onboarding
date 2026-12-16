# Telemetry

Telemetry is everything your application tells you about itself while it runs. On your laptop you do not need it: you see the output, you run the debugger. Once your code runs on a server, in a container, or as a job at 3 in the morning, telemetry is the only way you know what it is doing.

When I decide whether an app is really "live", I look at a few things: people use it, their data is safe and up to date, and I can see how it is doing. That last part means three questions I want to answer at any moment:

- **Status:** is it up, and is it working for users right now?
- **Resources:** how much CPU, memory, database and storage is it using, and is that growing?
- **Cost:** what does it cost to run, and what is driving that cost?

If you cannot answer those without logging into the server, you are flying blind.

## Logs, metrics and traces

There are three kinds of signals, and each answers a different question:

| Signal | What it is | Question it answers |
|---|---|---|
| Logs | One line per event, with details | What happened in this specific request? |
| Metrics | Numbers over time: counts, durations, sizes | How is the system doing overall, and is it getting worse? |
| Traces | The path of one request through every function and service, with timings | Where did this request spend its time, and where did it fail? |

You do not need all three on day one. Start with good logs, add metrics when you run something for real, and add traces when you have more than one service.

## Structured logging

I already said in [Writing Python](writing-python.md#a-few-smaller-things) that logging is required. The next step is structured logging: every log line is an event name plus fields, rendered as JSON, instead of a sentence.

```python
# no: readable for you, useless to search
logger.info(f"Loaded {len(quotes)} quotes for {ticker} in {elapsed:.2f}s")

# yes: every field can be filtered, counted and graphed
log.info("quotes_loaded", ticker=ticker, rows=len(quotes), duration_ms=elapsed_ms)
```

With the second one, "show me every load for AAPL that took longer than a second" is a query. With the first one, it is a regex and a prayer.

I use [structlog](https://www.structlog.org/) for this. What our research platform's logging setup does, and what I would copy into any project:

- **One configuration per process**, set up once at startup.
- **The same format for everything**: your own loggers and the standard `logging` loggers of third-party libraries, so the output is one consistent stream.
- **Log to stdout.** Do not write log files yourself. The container platform collects stdout, and that is where every tool expects it ([twelve-factor](https://12factor.net/logs)).
- **JSON in production, readable lines locally**, switched with an environment variable.

### Context, so you can follow one request

A log line about a failed database write is not very useful if you cannot tell which request caused it. Bind context once, at the start of a request or job, and every log line after it carries those fields:

```python
import uuid

import structlog

structlog.contextvars.bind_contextvars(request_id=str(uuid.uuid4()), ticker=ticker)
```

Now every line from that request has the same `request_id`, and finding everything that happened in one failed request is a single filter.

### What not to log

Never log secrets, passwords, tokens or full request bodies with personal data. Logs end up in more places than your database does, and they are rarely protected as well. Log the ID of a user, not their email address.

## Metrics

For any service, I start with three numbers per endpoint: how many requests, how many of them failed, and how long they took. That alone tells you most of what you need to know. Then the resources underneath: CPU, memory, database size and the number of database connections.

Something I learned the hard way: before building a metrics pipeline, check what your platform already measures. Cloud providers already record CPU, memory, requests and restarts per container, and database size per database. Often you need a reader that pulls those numbers on a schedule, not a collector running inside your app. That is a lot less code to own.

When you do collect your own metrics, [Prometheus](https://prometheus.io/docs/introduction/overview/) for storing them and [Grafana](https://grafana.com/docs/grafana/latest/) for dashboards are the common open-source choice.

## Traces and OpenTelemetry

[OpenTelemetry](https://opentelemetry.io/docs/what-is-opentelemetry/) (OTel) is the open standard for all three signals. You instrument your code once with the OTel SDK, and you can send the data to any backend without changing your code again. Many libraries, like FastAPI, SQLAlchemy and httpx, already have instrumentation you can switch on.

A trace is built from spans. A span is one unit of work with a start, an end and attributes:

```python
from opentelemetry import trace

tracer = trace.get_tracer(__name__)


def run_momentum_report(ticker: str, output_path: Path) -> None:
    """Build and save the momentum report for one ticker."""
    with tracer.start_as_current_span("run_momentum_report", attributes={"ticker": ticker}):
        prices = fetch_daily_prices(ticker)
        ...
```

The [OTel Collector](https://opentelemetry.io/docs/collector/) sits between your apps and your backends. Your app sends everything to the collector; the collector filters, enriches and forwards it to wherever it needs to go. That keeps the decision of where telemetry goes out of your application code.

## Alerts

Telemetry nobody looks at is just storage costs. Alerts are how telemetry reaches you.

- **Alert on what users feel**, like errors, slow responses, a full disk or a job that did not run. Not on every warning in the log.
- **Route alerts through one place.** All alert rules point at one group of receivers, so changing who gets paged is one edit, not ten.
- **Never send alerts to one personal mailbox.** Alerts that go to one person stop when that person is on holiday.
- **Every alert should have an action.** If an alert fires and the answer is "ignore it", delete the alert.

## LLM and agent telemetry

For anything that calls a model, log at least the model, the tokens in and out, the cost and the duration of every call, tagged with what the call was for. Agents make this more important, not less: one run can make dozens of model calls and tool calls, and without tracing you only see the final answer and the bill.

Tools like [LangSmith](https://docs.smith.langchain.com/) and [MLflow](https://mlflow.org/docs/latest/) trace agent runs step by step. OpenTelemetry is also becoming the standard here: Claude Code and its [Agent SDK can export OTel data](https://code.claude.com/docs/en/agent-sdk/observability), so agent runs end up next to the rest of your telemetry.

## Our research platform

- Structured logging with structlog, JSON or readable output, for our own code and third-party libraries alike (`backend/app/augur/config/logging_config.py`)
- Sentry for errors and tracing, switched on when a DSN is configured
- Agent runs traced and evaluated with LangSmith and MLflow
- Service logs read through `docker compose logs` on the server

What is missing: metrics, dashboards and alerts. Right now, if the platform goes down at night, nobody finds out until someone opens it. That is a good project for anyone who wants to learn this properly.

## Further reading

- [OpenTelemetry for Python](https://opentelemetry.io/docs/languages/python/)
- [structlog documentation](https://www.structlog.org/)
- [Google SRE book: Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)

---

[Back to the levels](../README.md#the-levels)
