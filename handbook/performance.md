# Performance: profiling and optimization

Making code faster is one of the most satisfying things to work on, and one of the easiest places to waste a week. The reason is simple: the slow part of your program is almost never where you think it is. So the first rule is the same as in [Debugging](debugging.md): look at what the actual problem is before you fix anything.

## Do you even need it?

Before optimizing, ask whether it matters. A report that runs once a night in three minutes is fine. An API endpoint that takes three seconds while a user waits is not. Optimize what a user or a budget actually feels, and leave the rest readable.

Some places where performance really does matter in this committee:

- endpoints a user is waiting on
- data jobs that have to finish within a window, like loading prices after the market closes
- competitions with a compute budget, where faster code literally means a better bot
- your own feedback loop: if your tests or simulations take ten minutes, you test less, and you build worse things

## The loop

This is how I work on anything performance-related:

1. **Reproduce it with a fixed input.** The same ticker, the same date range, the same map. Otherwise you are measuring noise.
2. **Measure a baseline.** Run it a few times and write the number down.
3. **Profile.** Find out where the time actually goes.
4. **Fix the biggest thing**, and only that.
5. **Measure again** against the baseline. If it did not get faster, revert it, however clever it was.
6. **Keep the benchmark**, so you notice when it gets slow again.

Step 5 is the one people skip. An optimization you did not measure is a guess that made your code harder to read.

## Profilers

A profiler tells you where your program spends its time. Python comes with one, and there are a few better ones worth installing as dev dependencies.

| Tool | Use it for |
|---|---|
| [cProfile](https://docs.python.org/3/library/profile.html) | Built in. Which functions take the most time in total. |
| [py-spy](https://github.com/benfred/py-spy) | A sampling profiler you can attach to a running process, even in production, without changing code. Makes flame graphs. |
| [pyinstrument](https://github.com/joerick/pyinstrument) | Readable call trees. Good first look. |
| [Scalene](https://github.com/plasma-umass/scalene) | CPU and memory together, line by line. |
| [tracemalloc](https://docs.python.org/3/library/tracemalloc.html) | Built in. Where memory gets allocated. |

```bash
# whole program, sorted by cumulative time
uv run python -m cProfile -s cumulative -m my_project.report AAPL

# flame graph of a run
uv run py-spy record -o profile.svg -- python -m my_project.report AAPL

# what a running process is doing right now
uv run py-spy top --pid 12345
```

A [flame graph](https://www.brendangregg.com/flamegraphs.html) is the one I look at most: the wider a block, the more time is spent in it. You are looking for the widest block that is your code.

For a slow endpoint in a running service, check your [telemetry](telemetry.md) first. Request durations and traces often tell you which part is slow before you open a profiler.

## Where the time usually goes

Roughly in the order I check them:

**1. The algorithm or the data structure.** Looking something up in a list inside a loop is O(n²); putting it in a dict or a set first makes it O(n). No amount of tuning beats this.

**2. Waiting on I/O.** Most slow Python code is not slow because Python is slow. It is waiting: on the database, on an API, on disk. The classic one is the [N+1 problem](https://docs.sqlalchemy.org/en/20/orm/queryguide/relationships.html): one query for a list of stocks, then one more query per stock. Batch it into one query. For a slow query, look at the query plan with [`EXPLAIN ANALYZE`](https://www.postgresql.org/docs/current/using-explain.html), and you will often find a missing index.

**3. Doing the same work twice.** Cache what is expensive and does not change. Our research platform loads end-of-day prices into Postgres once and serves them from there, instead of calling an external API on every request, and keeps company fundamentals in a database cache that background jobs fill. Every cache needs an answer to one question: when is it stale? If you cannot answer that, do not cache it.

**4. Python loops over data.** pandas and NumPy run their operations in C. A Python loop over rows throws that away.

```python
# no: a Python loop over every row
returns = []
for i in range(1, len(prices)):
    returns.append(prices["close"].iloc[i] / prices["close"].iloc[i - 1] - 1)

# yes: one vectorized operation
returns = prices["close"].pct_change().dropna()
```

If you ever write `iterrows()`, stop and check whether there is a column operation for it. There usually is. The pandas guide on [enhancing performance](https://pandas.pydata.org/docs/user_guide/enhancingperf.html) covers the rest.

**5. Work you can do earlier.** Precompute what you can before the time-critical part starts. In the Battlecode competition, the compute budget per turn was the limit, so I moved as much computing as possible into the draft and precompute stage, before the game itself started. The same idea applies to a web app: compute it in a nightly job, not when the user clicks.

## Concurrency

Only after all of the above. In Python:

- **Waiting on I/O** (many API calls, many database queries): use [`asyncio`](https://docs.python.org/3/library/asyncio.html) or a thread pool. While one request waits, another runs.
- **CPU-heavy work** (simulations, big calculations): use multiple processes. Because of the [GIL](https://docs.python.org/3/glossary.html#term-global-interpreter-lock), threads in regular Python do not run Python code on more than one core at the same time.

Concurrency adds a whole new class of bugs: race conditions, deadlocks, shared state, database sessions that should not be shared across threads. Our research platform deliberately runs its tools synchronously with a thread pool and a session per thread, and documents why it is not fully async yet. Make a choice like that on purpose, and write it down.

## When to use C++

Sometimes the hot path really needs a faster language. For Battlecode I wrote our bot in C++. I timed it: matches started about 20 times faster and ran about 3 times faster than in Python, which made it possible to play every new version 150 matches against the top teams, instead of a handful.

But be honest about the cost. C++ is slower to write, harder to debug, and has its own memory bugs. Move the hot path, not the whole project, and only when the profiler tells you that hot path is what matters.

## Benchmarks you can trust

A benchmark is only useful if it compares like with like.

- **Freeze a baseline.** Keep the previous version runnable next to the new one, so you can always compare the two on the same inputs. In Battlecode we froze each submitted version as the control for the next one.
- **Use many inputs, not one.** A change that wins on one map can lose on eight others. Run a suite.
- **Run several times.** Timings vary between runs; one run tells you nothing.
- **When something gets worse, bisect.** [`git bisect`](https://git-scm.com/docs/git-bisect) walks through your commits to find the exact one that made it slower. It is much faster than guessing.

## Further reading

- [Python profilers](https://docs.python.org/3/library/profile.html)
- [pandas: enhancing performance](https://pandas.pydata.org/docs/user_guide/enhancingperf.html)
- [PostgreSQL: using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [Use The Index, Luke](https://use-the-index-luke.com/), on indexes and query performance

---

[Back to the levels](../README.md#the-levels)
