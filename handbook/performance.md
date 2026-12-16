# Performance: profiling and optimization

## What performance means

Performance is how much time and how many resources your software needs to do its job. That sounds like one thing, but it is usually three different ones:

- **Latency:** how long one thing takes. One request, one report, one turn of a bot.
- **Throughput:** how many things you can do per second. Requests per second, matches per hour, tickers processed per minute.
- **Resource use:** what it costs to do it. CPU, memory, network, and in the end, money.

They pull against each other more often than you would expect. Batching a thousand database writes into one improves throughput, but the first write now waits for the other 999. Caching everything in memory improves latency, until you run out of memory. So before optimizing anything, you have to know which of the three you actually care about, and for whom.

## Why performance matters

### Latency is part of the alpha

The most extreme example of performance mattering is in our own field. A lot of price information starts in Chicago, where equity index futures trade on the CME, while the stock exchanges themselves run in data centers in New Jersey. When the futures price moves in Chicago, the stocks in New Jersey are very likely to follow a moment later. Whoever knows about the move first can update their quotes or trade on it before anyone else.

That is why trading firms [spent years racing to shorten that one connection](https://arxiv.org/abs/1302.5966). In 2010 a company [dug a new, straighter fiber-optic cable](https://spectrum.ieee.org/wall-street-tries-shortwave-radio-to-make-highfrequency-trades-across-the-atlantic) between the two, just to shave a few milliseconds off. Within a few years, microwave networks, which send the signal in a straight line through the air from tower to tower, beat it and [got the round trip down to about 8.2 milliseconds](https://www.theregister.com/2013/02/27/microwave_versus_fibre/), close to the [limit set by the speed of light itself](https://www.computerworld.com/article/1594365/high-frequency-traders-use-50-year-old-wireless-tech.html). Firms also put their servers in the same building as the exchange (co-location), and some of their trading logic runs on dedicated hardware instead of normal software.

For a market maker, being slow is not just a missed opportunity. If your quotes are a few microseconds behind the market, faster traders will trade against your stale prices every time the price moves. Part of the edge of these firms is literally that they are faster than everyone else.

You will probably never build that. But it is a good reminder that performance is not a nice-to-have: in some systems, it is the product.

### Latency for people

Most of us build things that people use, and people have their own latency limits. They come from human perception, not from technology, so they have been the same for decades. Jakob Nielsen's [three response time limits](https://www.nngroup.com/articles/response-times-3-important-limits/) and Google's [RAIL model](https://web.dev/articles/rail) give a good feel for them:

| Interaction | Budget | Why |
|---|---|---|
| Clicking a button, typing, toggling | under 100 ms | Below this, it feels instant. Above it, people notice the delay. |
| Animation and scrolling | about 10 ms of work per frame | At 60 frames per second you have 16 ms per frame, and the browser needs part of that to draw. |
| Opening a page or a new view | under 1 second | People stay in their flow, even though they notice the wait. |
| Anything longer | show progress | After about 10 seconds, people switch to something else. |

So "fast enough" depends completely on the interaction. A nightly report that takes three minutes is fine. A search box that takes 300 milliseconds per keystroke is not.

### Your own feedback loop

The performance people forget most is their own. Building anything is an iteration loop: you change something, run it, look at the result, and change it again. How fast you build is roughly how many times you can go around that loop.

If your tests or simulations take ten minutes, you get maybe 20 tries in an afternoon, and you start batching changes together so each run is "worth it". Then when something breaks, you do not know which change did it. If the loop takes ten seconds, you try hundreds of small things, and you learn from each of them. Over a few months, that difference is enormous. Fast tests, fast builds and fast simulations are not a luxury; they decide how good your work gets.

### Compute budgets

In competitions you usually get a tight compute budget: a fixed amount of CPU time, memory or instructions per turn. Faster code does not make a better bot by itself. What it does is free up that budget. Every operation you save in pathfinding is an operation you can spend on better decisions somewhere else. The same goes for memory: a smaller data structure leaves room for more information.

## Amdahl's law: where to optimize

A program is almost never one thing. A request to an API might spend its time like this:

| Stage | Time |
|---|---|
| Database query | 400 ms |
| Python processing | 80 ms |
| Turning the result into JSON | 20 ms |
| **Total** | **500 ms** |

Say you make the Python processing ten times faster. Impressive work, but the request goes from 500 to 428 ms. Make the database query ten times faster instead, and it goes from 500 to 140 ms.

That is Amdahl's law, named after Gene Amdahl, who [described it in 1967](https://doi.org/10.1145/1465482.1465560): the speedup of the whole is limited by how much of the time is spent in the part you improve. It has a second consequence that is just as important. After the database fix, the query is 40 of the 140 ms, and the Python processing (80 ms) is now the biggest stage. Every optimization makes the part you optimized less important, and moves the bottleneck somewhere else. Optimizing the same part again gives you less and less.

So performance work is never "make this function fast". It is: find the stage that takes the biggest share right now, improve it, measure again, and see which stage is the biggest now. And stop when you are within the budget you actually need, because each next step costs more for less.

## Measuring performance

Performance is not one number. Run the same request a hundred times and you get a hundred different durations. Some of the reasons:

- **Cold and warm caches.** The first run reads from disk, opens database connections and fills caches. The tenth run finds everything ready.
- **Other work on the machine.** Your browser, another container, a backup job.
- **The network.** Every call over a network has its own variation.
- **Garbage collection**, which pauses your program at moments you do not control.
- **Different inputs.** One ticker has 30 years of data, another one has 2.

Because of this, you describe performance as a distribution, with percentiles:

- **p50 (the median):** half of the requests are faster than this. The typical experience.
- **p95 and p99:** 95% or 99% of the requests are faster than this. The bad experiences.

The slow tail matters more than it looks. If a page needs 20 backend calls, and each call is slower than its p99 one time in a hundred, then the chance that at least one of the 20 is slow is 1 - 0.99^20, about 18%. Almost one in five page loads hits the tail. Google wrote a well-known paper about exactly this: [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/).

### Benchmarks

A benchmark is a measurement you can repeat: the same inputs, the same conditions, run many times, so you can compare one version of your code with another. Without one, "it feels faster" is all you have, and that feeling is wrong surprisingly often.

What makes a benchmark trustworthy:

- **Warm up first**, and leave the first runs out, unless cold starts are what you are measuring.
- **Run it many times** and compare distributions, not single runs. Two runs can differ more than your optimization does.
- **Keep a baseline.** Keep the old version runnable next to the new one, and compare them on exactly the same inputs.
- **Use many inputs, not one.** A change that is faster on one input can be slower on others. In Battlecode, one of our new versions lost every game on eight maps where the previous version still won, and we only saw it because we ran the full map pool.
- **When something gets slower, bisect.** [`git bisect`](https://git-scm.com/docs/git-bisect) walks through your commits to find the exact one that made it worse, much faster than guessing.

Tools: [`timeit`](https://docs.python.org/3/library/timeit.html) for a small snippet, [pytest-benchmark](https://pytest-benchmark.readthedocs.io/) for functions inside your test suite, and [hyperfine](https://github.com/sharkdp/hyperfine) for whole commands. For a web service under load, [Locust](https://locust.io/) lets you write load tests in Python.

## Profiling

Measuring tells you that something is slow. Profiling tells you why: it measures where the time (or the memory) goes inside your program, per function or even per line. Without it, you are guessing which stage to optimize, and the slow part of a program is almost never where you expect it.

There are two kinds of profilers, and the difference matters:

- **Deterministic (tracing) profilers** record every single function call. You get exact call counts, which is great for finding a function that is called two million times when you expected ten. The cost is overhead: tracing every call slows the program down, most of all for small, fast functions, so the timings get skewed.
- **Sampling profilers** look at what the program is doing a few hundred times per second, and count where they find it. The numbers are statistical instead of exact, but the overhead is so low that you can run them on a live system.

### The ones worth knowing

**[cProfile](https://docs.python.org/3/library/profile.html)** is the deterministic profiler built into Python. Nothing to install, and its call counts are often the fastest way to spot a function that runs far more often than it should.

**[py-spy](https://github.com/benfred/py-spy)** is a sampling profiler that attaches to a program that is already running, by its process ID, without restarting it or changing any code. That makes it the tool for "the server is slow right now": you look at what it is doing at that moment, in production, with almost no overhead.

**[Scalene](https://github.com/plasma-umass/scalene)** profiles CPU and memory per line, and separates time spent in Python itself from time spent in native code (like NumPy or a database driver). That last part answers a question the others do not: if 90% of the time is already in native code, making your Python faster will not help.

For memory, [`tracemalloc`](https://docs.python.org/3/library/tracemalloc.html) is built in and shows you where memory gets allocated, by comparing snapshots.

```bash
# exact call counts and times per function, sorted by cumulative time
uv run python -m cProfile -s cumulative -m my_project.report AAPL

# a flame graph of a whole run
uv run py-spy record -o profile.svg -- python -m my_project.report AAPL

# what a running process is doing right now
uv run py-spy top --pid 12345

# CPU and memory per line, Python versus native time
uv run scalene my_project/report.py
```

### Reading a flame graph

py-spy (and many other tools) can draw a [flame graph](https://www.brendangregg.com/flamegraphs.html). Every box is a function, and the boxes on top of it are the functions it called. The width of a box is the share of samples in which that function was running. The horizontal order means nothing; it is not a timeline. So you look for the widest boxes, and especially for a wide box with little on top of it: that is time spent in that function itself, not in something it calls.

### Profiling the web

In a frontend, the same ideas apply with different tools. The [Performance panel in Chrome DevTools](https://developer.chrome.com/docs/devtools/performance) records everything the browser does: scripts, layout, painting. Any task over 50 ms on the main thread blocks the page from responding to input, so those are the first thing to look for. [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview) audits a whole page, and Google's [Core Web Vitals](https://web.dev/articles/vitals) give you three numbers that describe what users feel: how fast the main content shows up (LCP), how fast the page reacts to input (INP), and how much the layout jumps around while loading (CLS).

For a backend service, look at your [telemetry](telemetry.md) before opening a profiler. Traces show you which stage of a slow request took the time, across services, which a profiler on one process cannot.

## Where the time usually goes

Once the profiler points somewhere, these are the usual suspects, roughly in the order I would look at them.

### The algorithm and the data structure

The biggest wins are almost always here, and no amount of tuning beats them. The classic one is a lookup in a list inside a loop:

```python
# no: "in" on a list checks every element, so this is O(trades * holdings)
held_tickers = [position.ticker for position in portfolio]
relevant_trades = [trade for trade in trades if trade.ticker in held_tickers]

# yes: "in" on a set is a hash lookup, so this is O(trades + holdings)
held_tickers = {position.ticker for position in portfolio}
relevant_trades = [trade for trade in trades if trade.ticker in held_tickers]
```

With 100 holdings and 10,000 trades, the first version does up to a million comparisons; the second does about ten thousand lookups. The code looks almost the same.

### Waiting on I/O

Most slow Python is not slow because Python is slow. It is waiting: on the database, on an API, on disk. The usual causes:

- **Too many round trips.** The [N+1 problem](https://docs.sqlalchemy.org/en/20/orm/queryguide/relationships.html): one query for a list of stocks, then one more query for each stock. 500 stocks means 501 round trips, each with its own network delay. One query that fetches everything at once is usually dozens of times faster. The same goes for API calls: use a batch endpoint if there is one.
- **A query without the right index.** See [Databases](databases.md#indexes).
- **Moving more data than you need.** Selecting every column when you need two, or sending a whole table to the frontend to show ten rows.

### Doing the same work twice: caching

A cache stores the result of expensive work so the next request can reuse it. Caching can happen at almost every layer of a system, and the closer to the user it sits, the faster it is:

```mermaid
flowchart LR
    U[User] --> B[Browser cache]
    B --> C[CDN]
    C --> A[API response cache]
    A --> R[Application cache, e.g. Redis]
    R --> Q[Database query]
    Q --> D[Database buffer cache]
    D --> S[(Disk)]
```

- **Browser cache:** the browser keeps files it already downloaded, controlled by [HTTP cache headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching). Nothing goes over the network at all.
- **CDN:** a network of servers close to your users that keeps copies of static files and sometimes whole responses.
- **API response cache:** the same request returns the stored response instead of running your code again.
- **Application cache:** you store computed results yourself, in memory or in [Redis](https://redis.io/), keyed by their inputs.
- **Database:** Postgres keeps recently used data in memory (its buffer cache), so a repeated query often never touches the disk.

The catch is always the same question: when is the cached data wrong? A cached stock price from yesterday is fine for a long-term report, and terrible for a trading decision. Every cache needs an answer to "how stale may this be", either as a time limit (a TTL) or as an explicit invalidation when the source changes. The closer to the user the cache sits, the harder it is to invalidate, because you no longer control it. If you cannot answer the question, do not cache it.

### Doing things as early as possible

When you are under a latency constraint, anything you can compute before the time-critical part starts, you should. The work does not disappear, but it moves to a moment where time is cheap.

A real example from the Battlecode competition: our bots needed path distances across the whole map, from the spawns and between the groups of resource camps. You get those from distance fields, a breadth-first search that gives the distance from one point to every tile on the map. On the biggest map, one field per camp group adds up to about 600,000 units of compute. A normal turn could never pay for that, and doing it during the game would eat the budget exactly when the bot needs it for decisions. But the first turn of the draft phase, before the game starts, gets ten times the normal budget, roughly a million units. So the distance fields go in the draft. And because the longest path on any map is 162 tiles, every distance fits in a single byte, which makes a table of them small enough for the 1,024 bytes of memory the draft can pass on to the game. During the game, looking up a distance then costs almost nothing.

The same idea shows up everywhere: computing reports in a nightly job instead of when someone clicks, building static pages at deploy time, or loading price history into your own database once instead of calling an API on every request.

### Web performance

For frontends, a few things matter more than anything else:

- **Ship less.** Every kilobyte of JavaScript has to be downloaded, parsed and run before the page works. Split your bundle per page ([code splitting](https://developer.mozilla.org/en-US/docs/Glossary/Code_splitting)), so a user only loads what that page needs.
- **Load what is not visible later.** Images below the fold can use [lazy loading](https://web.dev/articles/browser-level-image-lazy-loading).
- **Cache static files aggressively**, with a content hash in the file name, so a new version gets a new name and the old one can be cached forever.
- **Keep the main thread free.** Long-running work in JavaScript blocks every click and scroll; move it out of the way or split it up.

### Keep it readable

Fast code is often harder to read. Before keeping an optimization, compare what you won with what it costs in readability. Making a function twice as complex for a 2% gain is a bad trade; doing it for a 10x gain on the hottest path in your system can be worth it. When you do keep it, put it behind a clear function name, and leave a comment with why it is written like this and what you measured, so the next person does not "clean it up" back into the slow version.

## Concurrency

Everything so far makes one piece of work faster. Concurrency is different: it is about doing several pieces of work in overlapping time.

A cook in a kitchen is a good picture. One cook with three pans can make three dishes at once, because most of cooking is waiting: while one pan heats up, they chop for the next one. That is concurrency. Three cooks working at the same time is parallelism. Concurrency is about dealing with many things at once; parallelism is about doing many things at the exact same moment, on multiple CPU cores.

### Why it helps

Most programs spend a lot of their time waiting. Say you fetch end-of-day prices for 500 tickers from an API, and each request takes 200 ms, almost all of which is waiting on the network. One after the other, that is 100 seconds, with your CPU doing nothing most of that time. With 20 requests in flight at once, it takes around 5 seconds. Nothing got faster; you just stopped waiting in a line.

```python
import asyncio

import httpx


async def fetch_all_quotes(tickers: list[str]) -> list[Quote]:
    """Fetch end-of-day quotes for many tickers, at most 20 requests at a time."""
    in_flight = asyncio.Semaphore(20)  # stay within the API's rate limit

    async with httpx.AsyncClient(base_url=EODHD_BASE_URL, timeout=10) as client:

        async def fetch_quote(ticker: str) -> Quote:
            async with in_flight:
                response = await client.get(f"/eod/{ticker}", params={"fmt": "json"})
                response.raise_for_status()
                return parse_quote(ticker, response.json())

        return await asyncio.gather(*(fetch_quote(ticker) for ticker in tickers))
```

Concurrency is worth exploring when:

- you have a lot of **independent** work: the result of one ticker does not depend on another,
- and that work is mostly **waiting**: network calls, database queries, reading files (this is called I/O-bound),
- or it is **CPU-heavy work** that can be split into independent chunks, like running many simulations.

It is not worth it when each step depends on the previous one, when the tasks are so small that the overhead of managing them is bigger than the work, or when you have not tried the things above yet. Making the algorithm right or fixing an N+1 query is usually a bigger win, with far fewer ways to go wrong.

### The tools in Python, and the GIL

- **Waiting on I/O:** [`asyncio`](https://docs.python.org/3/library/asyncio.html), like the example above, or a thread pool with [`concurrent.futures`](https://docs.python.org/3/library/concurrent.futures.html). While one task waits, another runs.
- **CPU-heavy work:** multiple processes, with `ProcessPoolExecutor`.

Why processes for CPU work? Standard Python has the [Global Interpreter Lock](https://docs.python.org/3/glossary.html#term-global-interpreter-lock) (GIL): only one thread at a time can run Python code. Threads still help with I/O, because a thread that waits on the network releases the lock. But for pure computation, four threads are no faster than one. Separate processes each have their own interpreter and their own lock, so they really run in parallel.

This is changing. [PEP 703](https://peps.python.org/pep-0703/) made the GIL optional, and since Python 3.14 the free-threaded build [is officially supported](https://peps.python.org/pep-0779/). It is not the default yet: you install it separately (as `python3.14t`, for example with `uv python install 3.14t`), and some libraries with C extensions do not support it yet. The plan is for it to become the default build eventually. The [free-threading guide](https://docs.python.org/3/howto/free-threading-python.html) explains what changes. It is one of the more interesting developments in Python right now.

### What it costs

Concurrent code is harder to get right, and it helps to know why. In sequential code, things happen in the order you wrote them. In concurrent code, the order depends on timing, and the timing is different on every run. Two tasks that both read a balance, add to it and write it back can overwrite each other's update (a race condition), but only when their timing overlaps exactly, maybe one run in a thousand. Two tasks that each wait for something the other one holds wait forever (a deadlock). These bugs do not show up in your tests, then show up in production, and are hard to reproduce once you go looking for them.

So keep the concurrent part small, avoid sharing changeable state between tasks, and give each task its own resources, like its own database session.

## A faster language

Sometimes the hot path really needs a faster language. Python adds overhead to every single operation, which does not matter when most of the time is spent inside NumPy, a database or a network call. It matters a lot when your program does millions of small operations in Python itself: simulations, game logic, custom loops over data. Before switching languages, check whether [NumPy](https://numpy.org/) or [Numba](https://numba.pydata.org/) can already handle that hot path for you.

For the Battlecode competition, we rewrote our bot from Python to C++. Inside the game, that gained less than you might expect: per turn, the C++ bot could only do about 10 to 20% more work within the compute budget (the game gives Python bots 25 times the fuel of C++ bots, to make up for Python being slower). The big win was outside the game. A whole match took far less time to run: a match between two C++ bots started about 20 times faster and finished about 3 times faster than one between Python bots. We tested every new version by playing it against our own previous versions on our own machines (playing the top teams meant submitting jobs to the competition's online match system), so every test run against our older versions finished much sooner. That meant we could run many more matches per change, and get real numbers on whether a change was an improvement, instead of a feeling from a handful of games.

C++ is not free, though, and it helps to know exactly why it costs more:

- **Fewer abstractions.** There is no pandas, and much less of the "one line does a lot" style Python has. You write more code to do the same thing.
- **You manage memory.** In Python, memory is freed for you. In C++ you decide how long every piece of data lives and who owns it. Get that wrong and you read memory that was already freed, or leak memory that is never freed.
- **You are explicit about types and layout.** Every type is spelled out, and how data is laid out in memory affects speed. That precision is where the speed comes from, but it is work.
- **A compile step.** Every change has to be compiled before you can run it, which slows down your own loop (until the faster runtime more than wins it back).
- **Debugging is harder, and this is why:** when Python does something wrong, it raises an exception with a traceback that points at the line. When C++ reads past the end of an array or uses freed memory, that is undefined behavior: the program might crash much later somewhere unrelated, or keep running with silently wrong numbers. You need tools like a debugger ([gdb](https://sourceware.org/gdb/)) and [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) to find where it really went wrong.

So move only the hot path, and only when the profiler tells you that hot path is what matters. You can also keep the rest in Python and call the C++ part from it with [pybind11](https://pybind11.readthedocs.io/).

## Further reading

- [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/), on why the slowest requests matter
- [pandas: enhancing performance](https://pandas.pydata.org/docs/user_guide/enhancingperf.html)
- [web.dev: Fast load times](https://web.dev/explore/fast)
- [Brendan Gregg on flame graphs](https://www.brendangregg.com/flamegraphs.html)

---

[Back to the levels](../README.md#the-levels)
