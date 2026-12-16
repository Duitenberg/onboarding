# Databases

## Why a database

When you start out, a CSV or a JSON file is a perfectly fine place to keep data. It stops being fine the moment more than one thing touches the data. Two processes writing to the same file at the same time corrupt it. A script that crashes halfway through a write leaves half a file. Finding one ticker's prices means loading the whole file into memory. And nothing stops anyone from writing a negative price or a date that does not exist.

A database solves exactly those problems. Many users and processes can read and write at the same time, a write either fully happens or not at all, you can ask for exactly the rows you need, and the database itself can refuse data that does not make sense.

For almost everything in this committee, that database is [PostgreSQL](https://www.postgresql.org/docs/current/tutorial.html). It is free, extremely reliable, relational (more on that below), handles JSON when you need it, and has extensions for nearly everything, like [pgvector](https://github.com/pgvector/pgvector) for embeddings. When in doubt, use Postgres. You will rarely be wrong.

## Modeling your data

A relational database stores data in tables. A table has columns (the fields, each with a type) and rows (the records). Every table has a primary key: the column, or combination of columns, that uniquely identifies a row. Tables point at each other with foreign keys: a price row points at the listing it belongs to.

The most important idea in modeling is to store every fact once. If the company name of a ticker is stored in the listings table, the prices table and the reports table, then one day it changes in one place and not in the others, and now your data contradicts itself. Instead, the name lives in one table, and the other tables refer to it by key. This is called [normalization](https://learn.microsoft.com/en-us/office/troubleshoot/access/database-normalization-description), and it removes a whole category of bugs where the data slowly drifts out of sync with itself.

In Python, with [SQLModel](https://sqlmodel.tiangolo.com/tutorial/), the model of a listing and its daily prices looks like this:

```python
from datetime import date
from decimal import Decimal

from sqlalchemy import CheckConstraint
from sqlmodel import Field, SQLModel


class Listing(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    ticker: str = Field(unique=True, index=True)
    name: str


class PriceBarDaily(SQLModel, table=True):
    __table_args__ = (
        CheckConstraint("close > 0", name="close_is_positive"),
        CheckConstraint("volume >= 0", name="volume_is_not_negative"),
    )

    listing_id: int = Field(foreign_key="listing.id", primary_key=True)
    trading_date: date = Field(primary_key=True)
    close: Decimal = Field(max_digits=18, decimal_places=6)
    volume: int
```

The primary key of `PriceBarDaily` is the combination of the listing and the date. That one decision means the database guarantees there is never more than one price per listing per day, no matter how many times a job runs or how buggy it is.

## Constraints: let the database say no

In [Writing Python](writing-python.md#no-default-values-for-outside-data) I wrote that code loading outside data should raise an error when the data is wrong, instead of quietly filling in defaults. Constraints are the same idea, enforced by the database itself:

- **NOT NULL:** this column always has a value.
- **UNIQUE:** no two rows have the same value here, like two listings with the same ticker.
- **Foreign keys:** a price can only point at a listing that exists.
- **CHECK:** any rule you can write as a condition, like `close > 0`.

Why put the rules in the database when your Python code already validates? Because your Python code is not the only thing writing to it. There is the loader job, a backfill script someone wrote in an afternoon, a migration, and someone fixing a row by hand at night. The database is the one place all of them have to go through, so it is the last line of defense, and the only one you can really count on. See the [Postgres docs on constraints](https://www.postgresql.org/docs/current/ddl-constraints.html).

## Migrations

Your schema changes over time: a new column, a new table, a renamed field. On your laptop you could drop the database and create it again. In production there is data in it that you cannot lose, so every change has to be applied to the existing database, in the right order, in a way you can repeat on every environment.

That is what migrations are: versioned scripts that each describe one change to the schema, applied in order. With [Alembic](https://alembic.sqlalchemy.org/en/latest/tutorial.html), Python's standard migration tool, you change your model, let Alembic generate a migration from the difference, review it, and commit it with your code.

Why not just let the app create the tables at startup? Because functions like `create_all` only create tables that do not exist yet. They never change an existing table, so the first time you add a column, production silently does not get it. Migrations also go through review like any other code, so a change that drops a column with data in it does not happen by accident.

A few things to keep in mind:

- **Always read generated migrations.** Alembic guesses. A renamed column often comes out as "drop the old column, add a new one", which deletes the data in it.
- **Change things in small steps when code is running against them.** During a deployment, the old version of your app can still be running while the new schema is already there. To rename a column safely: add the new column, copy the data over, switch the code to the new column, and only remove the old one in a later deployment. Every step works with both the old and the new code.

## Consistent writes: atomicity and idempotency

Writes go wrong in two ways that have nothing to do with your logic: they can half-happen, and they can happen twice. Two properties protect you against those, atomicity and idempotency, and they are worth understanding as a pair.

### Atomicity: all or nothing

A transaction groups several changes into one unit that either completely happens or does not happen at all. The textbook example is a transfer: money leaves one account and arrives in another. If the program crashes between those two steps without a transaction, the money just disappears. With a transaction, the database guarantees that both happen, or neither.

That guarantee is called atomicity: the transaction is atomic, it cannot be split into a part that happened and a part that did not. It is the A in ACID (atomicity, consistency, isolation, durability), the set of guarantees a database like Postgres gives you for transactions. The [Postgres tutorial](https://www.postgresql.org/docs/current/tutorial-transactions.html) explains how to use them.

### Sessions

In SQLAlchemy and SQLModel, you work with transactions through a [session](https://docs.sqlalchemy.org/en/20/orm/session_basics.html): you make your changes on the session and commit them together. A good pattern is one session per unit of work, like one request or one job, created at the start and closed at the end.

The "closed at the end" part matters more than it looks. While a session is working, it holds a database connection, and a database only has a limited number of those (see [Connections](#connections)). A session that is never closed never gives its connection back. Leak one per request, for example because an error skips the line that closes it, and the connections run out one by one. Then every new request waits for a connection that never comes, and all reads and writes just stop, for your whole app, and for every other app, script or migration that uses the same database. Nothing is wrong with the database itself; it simply has no connections left to give.

That is why you never open and close sessions by hand. Use a `with` block, which always closes the session, also when an exception is raised halfway:

```python
# no: if anything between these lines raises, the session and its connection are never released
session = Session(engine)
session.add(quote)
session.commit()
session.close()

# yes: the session is closed when the block ends, whatever happens inside it
with Session(engine) as session:
    session.add(quote)
    session.commit()
```

In FastAPI, a dependency that yields the session does the same thing for every request.

Two more things to avoid, and why:

- **Sharing a session between threads.** A session is not thread-safe. Two threads using the same one mix their changes together and corrupt each other's work, in ways that only show up sometimes.
- **Keeping a transaction open for a long time**, for example while waiting on an API call. An open transaction holds its connection the whole time, and it holds locks: other queries that need the same rows wait until it finishes. A few of those at once, and the rest of your app is waiting on one slow API. Do the slow work first, then open the transaction, write, and commit.

### Idempotency: safe to repeat

Atomicity makes one write all-or-nothing. But there is a second problem it does not solve: what happens when the same write is done twice?

That happens far more often than you would think, and usually not because of a bug in your logic. A data job crashes after 300 of 500 tickers and runs again from the start. A user double-clicks a button. A message queue delivers the same message twice, which most queues are allowed to do. And the trickiest one: your code sends a write to the database or to an API, and the connection drops before the answer comes back. Did the write happen or not? You cannot know. The only safe thing to do is try again, and that is only safe if doing it twice does no harm.

That property has a name: idempotency. An operation is idempotent if doing it twice has the same effect as doing it once. The word comes from math, where it means a function you can apply again without changing the result: taking the absolute value of a number that is already absolute changes nothing.

The difference is often small in the code:

```sql
-- idempotent: run it once or five times, the balance is 100
UPDATE account SET balance = 100 WHERE id = 42;

-- not idempotent: every retry adds another 10
UPDATE account SET balance = balance + 10 WHERE id = 42;
```

Setting a value is idempotent; changing it relative to what is already there is not. The same split exists in web APIs: [HTTP](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent) defines `PUT` (replace this resource) and `DELETE` as idempotent, and `POST` (create something new) as not, so clients and proxies know which requests they may retry on their own.

Once you start looking for it, you design for it:

- **Give your data a natural key**, and let the database enforce it. A price is identified by its listing and its date, so that pair is the primary key. Now a second insert of the same price cannot create a duplicate; it can only fail or overwrite.
- **Use upserts for writes that may be repeated.** An [upsert](https://www.postgresql.org/docs/current/sql-insert.html#SQL-ON-CONFLICT) inserts the row, or updates it if it already exists, so the second run overwrites the first run's rows with the same values:

  ```sql
  INSERT INTO price_bar_daily (listing_id, trading_date, close, volume)
  VALUES (:listing_id, :trading_date, :close, :volume)
  ON CONFLICT (listing_id, trading_date)
  DO UPDATE SET close = EXCLUDED.close, volume = EXCLUDED.volume;
  ```

  With this, a failed price job is fixed by simply running it again. Nobody has to find and delete the half-written rows first.

- **Use an idempotency key when there is no natural key.** For things like placing an order, there is nothing in the data itself that makes two orders "the same". So the client generates a unique ID for the request, and the server stores it with a unique constraint. A retry with the same ID finds the existing record and returns it, instead of placing a second order. Payment APIs work this way; [Stripe's documentation](https://docs.stripe.com/api/idempotent_requests) explains it well.

### Why you need both

Together, they are what make writes consistent in a world where things fail halfway. Atomicity makes sure a write never half-happens, so after a failure you are always in a clean state: either before the write or after it. Idempotency makes sure that from that state you can simply retry, without the retry making the write happen twice. Atomicity without idempotency means a safe failure you cannot safely recover from; idempotency without atomicity means retrying on top of half-written data.

If you want to dive deeper into this, and into how data systems work in general, read [Designing Data-Intensive Applications](https://dataintensive.net/) by Martin Kleppmann. It is one of the best books on the topic.

## Indexes

Without an index, finding all prices for AAPL means Postgres reads every row in the table and checks each one. That is called a sequential scan. With a few thousand rows you do not notice. With fifty million price rows, one query takes seconds.

An [index](https://www.postgresql.org/docs/current/indexes.html) works like the index at the back of a book: instead of reading every page, you look up the word and go straight to the right pages. Postgres keeps a sorted structure next to the table, so it can jump straight to the rows it needs.

Indexes are not free, which is why you do not put one on every column. Every insert and update also has to update every index on that table, and each index takes disk space. So you add them for the columns you actually filter, join or sort by.

The order of columns in an index matters. An index on `(listing_id, trading_date)` helps with "all prices of this listing" and "prices of this listing between two dates", because it is sorted by listing first. It does not help with "all prices on this date across all listings", for the same reason a phone book sorted by last name does not help you find everyone with a certain first name.

To see what Postgres actually does with a query, put [`EXPLAIN ANALYZE`](https://www.postgresql.org/docs/current/using-explain.html) in front of it. If a query on a big table shows `Seq Scan` where you expected `Index Scan`, you have most likely found your missing index. [Use The Index, Luke](https://use-the-index-luke.com/) is the best free explanation of all of this.

## Connections

Every connection to Postgres is a separate process on the database server, and each one costs memory. That is why a database has a maximum number of connections. Opening a new connection for every query is slow (setting one up takes much longer than a simple query), and with many containers each opening their own connections, you can hit that maximum and the database starts refusing new ones.

The solution is a [connection pool](https://docs.sqlalchemy.org/en/20/core/pooling.html): your app opens a fixed number of connections at startup and reuses them for every query. SQLAlchemy does this for you. What you still have to do is the math: the number of app containers times the pool size of each must stay below the database's connection limit, with room left for migrations, scripts and you.

## Backups

A backup you never restored is not a backup, it is a hope. Backups fail silently in many ways: the job stopped running months ago, the files are empty, or they are from a version you can no longer restore. The only way to know is to actually restore one, into a separate database, and check that your data is there.

For Postgres, [`pg_dump`](https://www.postgresql.org/docs/current/app-pgdump.html) makes a full copy of a database that you can restore anywhere. Run it on a schedule, keep the copies somewhere else than the database server itself, and always take one right before running migrations in production, so a bad migration is never the end of your data.

## Decide what you store

Not everything needs to live in your own database. Our research platform splits its data in three groups: data that is fully served from its own database and refreshed every night (like end-of-day prices), data that is cached in the database but fetched live when it is missing or stale, and data that is always fetched live because it changes too fast to store. Asking for each kind of data "how fresh does this need to be, and what does it cost to fetch?" tells you which group it belongs in, and saves you from both a slow app and a database full of data nobody uses.

## Further reading

- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html)
- [SQLModel tutorial](https://sqlmodel.tiangolo.com/tutorial/)
- [Alembic tutorial](https://alembic.sqlalchemy.org/en/latest/tutorial.html)
- [Use The Index, Luke](https://use-the-index-luke.com/)
- [Designing Data-Intensive Applications](https://dataintensive.net/) by Martin Kleppmann

---

[Back to the levels](../README.md#the-levels)
