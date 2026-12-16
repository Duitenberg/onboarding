# Telemetry

## Observability: seeing what your deployed software does

On your own laptop, you always know what your code is doing. You see the output, you add a print statement, you set a breakpoint and step through it. The moment your code is deployed, all of that is gone. It runs in a container on a server, or as a job at 3 in the morning, and you cannot attach a debugger to it or watch the terminal.

Observability is the ability to understand what your deployed software is doing, and why, from the outside, using only the data it sends out. Telemetry is that data. If your software sends out the right telemetry, you can answer questions about it that you did not even think of when you wrote it: why was this one request slow yesterday at 14:02, which users hit this error, did the nightly job actually run.

This matters for a simple reason: users do not report problems, they leave. If the first sign of an outage is a message in a group chat three days later, you are flying blind. When I decide whether an app is really "live", I want to be able to answer three questions at any moment, without logging into a server:

- **Status:** is it up, and is it working for users right now?
- **Resources:** how much CPU, memory, database and storage is it using, and is that growing?
- **Cost:** what does it cost to run, and what is driving that cost?

## The three signals

Telemetry comes in three kinds, and each one answers a different question:

| Signal | What it is | The question it answers |
|---|---|---|
| Logs | One record per event, with details | What exactly happened in this request? |
| Metrics | Numbers measured over time: counts, durations, sizes | How is the system doing overall, and is it getting worse? |
| Traces | The path of one request through every function and service, with timings | Where did this request spend its time, and where did it fail? |

You do not need all three on day one. Start with good logs, add metrics as soon as something runs for real users, and add traces when you have more than one service or a performance problem you cannot explain.

## Logs

### Structured logging

I already wrote in [Writing Python](writing-python.md#a-few-smaller-things) that logging is required. The next step is structured logging: instead of writing a sentence, every log line is an event name plus named fields, written out as JSON.

```python
import logging

import structlog

logger = logging.getLogger(__name__)
log = structlog.get_logger()

# no: readable for you, useless to search
logger.info(f"Loaded {len(quotes)} quotes for {ticker} in {elapsed:.2f}s")

# yes: every field can be filtered, counted and graphed
log.info("quotes_loaded", ticker=ticker, rows=len(quotes), duration_ms=elapsed_ms)
```

Both lines contain the same information. The difference shows up when you have a million of them. "Show me every load for AAPL that took longer than a second" is a simple query on the second one. On the first one it is a regular expression and a prayer, and it breaks the day someone changes the wording of the sentence.

[structlog](https://www.structlog.org/) is the library I use for this. A good setup does a few things:

- **One configuration per process**, set up once at startup, so every part of the code logs the same way.
- **The same format for everything.** Third-party libraries log through Python's standard `logging`; route those through the same configuration, so you get one consistent stream instead of two formats mixed together.
- **Log to stdout, not to files.** In a container, files are lost when the container is recreated and can quietly fill up the disk. The platform running your container already collects stdout and sends it wherever it needs to go ([twelve-factor: logs](https://12factor.net/logs)).
- **JSON in production, readable lines on your laptop**, switched with an environment variable. JSON is for machines; when you are debugging locally, you want to read it.

### Context: following one request

A log line that says "database write failed" is not very useful if you cannot tell which request caused it, and on a busy server, the lines of many requests are mixed together. The fix is to bind some context at the start of a request or job, so every log line after it carries the same fields automatically:

```python
import uuid

import structlog

structlog.contextvars.clear_contextvars()
structlog.contextvars.bind_contextvars(request_id=str(uuid.uuid4()), ticker=ticker)
```

Now every line from that request has the same `request_id`, and everything that happened in one failed request is a single filter away, even across many functions that know nothing about each other.

Notice the `clear_contextvars()` first. A server reuses its threads and tasks for one request after another, and bound context stays until you clear it. Without that line, the `ticker`, or worse, the user ID of the previous request ends up on the log lines of the next one, so your logs point at the wrong request and can show one user's data next to another user's request. Clearing at the start of every request, usually in a middleware, makes sure each request starts with a clean slate.

### Assume your logs will leak

The best way to decide what goes into a log: assume that one day your logs will leak. Logs end up in a lot more places than your database. They are copied into logging services, pasted into GitHub issues and chat messages, kept for months, and usually far more people can read them than can read your database. So ask yourself what you would not want a stranger to read, and keep it out:

- secrets, API keys and tokens
- passwords, also the wrong ones people type at login
- people's email addresses
- other personal information: names, addresses, phone numbers
- people's stock portfolios and other financial data

Log an ID instead. A user ID lets you find everything you need when you have access to the database, and tells a stranger nothing.

## Metrics

A metric is a number measured over time: requests per second, the error rate, how long requests take, how full the disk is. Metrics are cheap. A counter is the same size whether it counted ten requests or ten million, so you can keep them for a long time and graph them. That makes them the right tool for "is the system healthy" and "is it getting worse", where logs are the right tool for "what happened in this one case".

For a service, a good starting point is the [RED method](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/): for every endpoint, the **R**ate of requests, the number of **E**rrors, and the **D**uration (as percentiles, see [Performance](performance.md#measuring-performance)). With those three, you can tell almost every problem apart: no traffic, failing traffic, or slow traffic. Next to them, track the resources underneath: CPU, memory, database size and the number of open database connections.

Before you build anything to collect metrics, check what your platform already measures. Cloud providers already record CPU, memory, request counts and restarts for every container, and the size of every database. Very often what you need is a small reader that pulls those numbers on a schedule, not a collector running inside your app. That is a lot less code to write and maintain.

When you do collect your own, [Prometheus](https://prometheus.io/docs/introduction/overview/) for storing them and [Grafana](https://grafana.com/docs/grafana/latest/) for dashboards are the common open-source pair.

## Traces

Logs tell you what happened, metrics tell you how much. Neither tells you where the time went inside one request, and that is exactly what traces are for.

A trace follows one request from the moment it enters your system until the response goes out. It is built from spans. A span is one unit of work, like a function call, a database query or an HTTP call to another service, with a start time, an end time and attributes. Spans have parents: the span for the whole request is the parent of the span for the database query inside it. Put together, a trace is a tree that you can draw as a timeline:

```
GET /quotes/AAPL                [================================] 240 ms
  check_api_key                 [=]                                 6 ms
  load_quotes  (SELECT ...)       [========================]      180 ms
  serialize_response                                        [===]  30 ms
```

One look and you know the database query is the problem, not your Python code. That is why traces and [performance work](performance.md) go together so well.

Traces get really useful once a request crosses more than one service: the API calls a worker, the worker calls the database and an external API. Every span carries the same trace ID, and that ID is passed along with every call between services, in an HTTP header defined by the [W3C Trace Context](https://www.w3.org/TR/trace-context/) standard (`traceparent`). That is how spans from completely different processes end up in one tree.

### OpenTelemetry

[OpenTelemetry](https://opentelemetry.io/docs/what-is-opentelemetry/) (OTel) is the open standard for logs, metrics and traces. You add the OTel SDK to your code once, and you can send the data to any backend without changing your code again, which means you are not locked into one vendor. Many libraries, like FastAPI, SQLAlchemy and httpx, have instrumentation you can switch on, so you get spans for every request and every query without writing them yourself. For your own code, you add spans where you want to see the steps:

```python
from opentelemetry import trace

tracer = trace.get_tracer(__name__)


def run_momentum_report(ticker: str, output_path: Path) -> None:
    """Build and save the momentum report for one ticker."""
    with tracer.start_as_current_span("run_momentum_report", attributes={"ticker": ticker}):
        prices = fetch_daily_prices(ticker)
        ...
```

Between your apps and wherever the data ends up sits the [OTel Collector](https://opentelemetry.io/docs/collector/). Your apps send everything to the collector, and the collector filters it, adds information and forwards it to one or more backends. That keeps the decision of where your telemetry goes out of your application code, so changing it later does not mean redeploying every app.

## Alerts

Telemetry nobody looks at is just a storage bill. Nobody watches dashboards all day, so alerts are how telemetry actually reaches you: a rule that watches a metric or a log pattern and notifies someone when it crosses a line.

### What to alert on

Alert on what users feel, not on everything that looks unusual:

- **Availability:** is the app reachable? An uptime check calls your health endpoint from the outside every minute, with a tool like [Uptime Kuma](https://github.com/louislam/uptime-kuma) or your cloud's built-in checks. It catches the case where your app is so dead it cannot even send its own telemetry.
- **Errors:** the error rate goes above a few percent.
- **Latency:** the p95 duration of an important endpoint goes above its budget.
- **Saturation:** a resource is about to run out, like the disk at 70% or the database close to its connection limit. Alert while there is still time to act, not when it is full.
- **Jobs that did not run:** a nightly price load that silently stops is one of the most common failures, and nothing errors, because nothing runs. Let the job ping a heartbeat service like [Healthchecks.io](https://healthchecks.io/) at the end of every run, and get alerted when the ping does not come.

### Setting them up well

- **Use a duration, not a single moment.** "Error rate above 5% for 5 minutes" instead of "above 5%". One bad minute is noise; five in a row is a problem. Without a duration, alerts flap on and off, and people learn to ignore them.
- **Every alert needs an action.** When it fires, someone should know what to do, ideally with a link to a short runbook. If the honest answer to an alert is "ignore it", delete the alert, because every ignored alert trains people to ignore the next one, including the real one.
- **Route everything through one place.** Let all alert rules notify one group of receivers. Then changing who gets notified, or adding a chat channel, is one edit instead of one per rule.
- **Never send alerts to one personal mailbox.** Alerts that go to one person stop working when that person is on holiday or sick. Send them to a shared channel.

Where you set them up depends on where the data lives: [Grafana alerting](https://grafana.com/docs/grafana/latest/alerting/) on top of your metrics, [Sentry alerts](https://docs.sentry.io/product/alerts/) for errors, or the alerting of your cloud provider for its own resources.

## AI agents in production

Everything above gets more important, not less, once you run LLMs and AI agents in production. Three things make them different from normal code:

- **They are not deterministic.** The same input can give a different output every time. When something goes wrong, you cannot just run it again and watch; the record of what actually happened is the only evidence you have.
- **Every call costs money**, and the cost depends on how many tokens go in and out. A bug that makes an agent loop can burn through a monthly budget in an afternoon.
- **One request is many steps.** An agent run can make dozens of model calls and tool calls before it answers. Without tracing, all you see is the final answer and the bill.

So for every model call, record at least the model, the tokens in and out, the cost, the duration, and what the call was for (which feature, which step of which run). For agents, trace every step: each model call and each tool call becomes a span, so you can see which part of a run was slow, expensive or wrong. Then put alerts on it like on anything else: cost per day above a budget, error rates of tool calls, runs that take far more steps than usual (a common sign of an agent stuck in a loop).

The same privacy rule applies, even more strongly: prompts and responses often contain exactly the data you would not want leaked, so think carefully about what you store.

Tools like [LangSmith](https://docs.smith.langchain.com/) and [MLflow](https://mlflow.org/docs/latest/) trace agent runs step by step and let you evaluate them. OpenTelemetry is also becoming the standard here, with [semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/), and Claude Code's [Agent SDK can export OTel data](https://code.claude.com/docs/en/agent-sdk/observability) directly, so agent runs end up next to the rest of your telemetry.

## Further reading

- [OpenTelemetry for Python](https://opentelemetry.io/docs/languages/python/)
- [Google SRE book: Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [structlog documentation](https://www.structlog.org/)

---

[Back to the levels](../README.md#the-levels)
