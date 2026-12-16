# Databases

> **Outline, not written yet.** What this page should cover, what our research platform does today, and where to read more. The opinions still have to be written.

## What this should cover

- Modeling: tables, keys and relations, and when to [normalize](https://en.wikipedia.org/wiki/Database_normalization)
- [Migrations](https://alembic.sqlalchemy.org/en/latest/tutorial.html): changing a schema without losing data
- [Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html) and sessions: what one unit of work is, and who owns the session
- [Indexes](https://use-the-index-luke.com/) and reading a query plan
- Idempotent writes: [upserts](https://www.postgresql.org/docs/current/sql-insert.html#SQL-ON-CONFLICT), so a job can safely run twice
- Caching patterns: [cache-aside](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) and stale-while-revalidate, and when not to cache
- Background jobs that live next to the database
- Backups, and testing a restore
- Common traps: the [N+1 query problem](https://docs.sqlalchemy.org/en/20/orm/queryguide/relationships.html), connection pool exhaustion, timezone handling in time series

## What our research platform does today

- PostgreSQL through SQLModel, with schema changes as Alembic migrations
- A DB-first data strategy in three tiers: fully served from the database (nightly refresh), cached in the database with a live fallback (stale-while-revalidate), and always live (`docs/architecture/db-first-data-strategy.md`)
- End-of-day prices bulk-loaded into a daily price table and served from Postgres
- Sync tools with a session factory and a thread pool, and the reasoning for not going fully async yet (`docs/architecture/concurrency-and-session-management.md`)
- Redis next to Postgres, separate background workers for prices and documents, and a job queue on [Procrastinate](https://procrastinate.readthedocs.io/), a task queue that runs on PostgreSQL
- Database backups documented in `docs/server-operations.md`

## Resources

- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html)
- [SQLModel tutorial](https://sqlmodel.tiangolo.com/tutorial/)
- [Alembic tutorial](https://alembic.sqlalchemy.org/en/latest/tutorial.html)
- [Use The Index, Luke](https://use-the-index-luke.com/): indexes and query performance
- [Designing Data-Intensive Applications](https://dataintensive.net/) by Martin Kleppmann

---

[Back to the levels](../README.md#the-levels)
