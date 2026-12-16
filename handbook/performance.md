# Performance: profiling and optimization

> **Outline, not written yet.** What this page should cover, what our platform and competition work do today, and where to read more. The opinions still have to be written.

## What this should cover

- Measure before you optimize: find where the time actually goes first
- Profilers:
  - [cProfile](https://docs.python.org/3/library/profile.html), built into Python
  - [py-spy](https://github.com/benfred/py-spy), a sampling profiler you can attach to a running process
  - [Scalene](https://github.com/plasma-umass/scalene) for CPU and memory together
  - [pyinstrument](https://github.com/joerick/pyinstrument) for readable call trees
  - [tracemalloc](https://docs.python.org/3/library/tracemalloc.html) for memory
- Benchmarks you can repeat: fixed inputs, several runs, compared against a baseline
- The usual wins, roughly in order: a better algorithm or data structure, fewer database round trips and the right [index](https://www.postgresql.org/docs/current/using-explain.html), caching, [vectorized pandas and NumPy](https://pandas.pydata.org/docs/user_guide/enhancingperf.html) instead of Python loops, precomputing, and only then concurrency
- Concurrency in Python: [asyncio](https://docs.python.org/3/library/asyncio.html) for waiting on I/O, processes for CPU work, and what the [GIL](https://docs.python.org/3/glossary.html#term-global-interpreter-lock) means for threads
- When to move a hot path to C++, and what it costs you

## What we do today

- Research platform: a database cache for fundamentals filled by background jobs, and a database-first price store instead of live API calls
- Battlecode: a C++ bot, partly because matches started about 20 times faster and ran about 3 times faster than in Python, which made large test runs practical; work moved into the draft and precompute stage to stay inside the compute budget; and an arena tool to compare bot versions over many matches

## Resources

- [Python profilers](https://docs.python.org/3/library/profile.html)
- [pandas: enhancing performance](https://pandas.pydata.org/docs/user_guide/enhancingperf.html)
- [PostgreSQL: using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)

---

[Back to the levels](../README.md#the-levels)
