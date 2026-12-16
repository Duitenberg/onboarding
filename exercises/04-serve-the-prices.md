# Exercise 4: serve the prices

Turn your loader into a small service. A loader job stores daily quotes in PostgreSQL. A FastAPI endpoint serves them. Everything starts with one Docker Compose command.

- `GET /quotes/{ticker}?start=...&end=...` returns typed quotes from the database
- the schema is created by an Alembic migration, not by creating tables at startup
- running the loader job twice for the same day does not create duplicate rows
- the endpoint needs an API key; requests without one get a 401
- every request logs one structured line with the ticker, the number of rows and the duration
- profile one slow request, find where the time goes, and fix it (for example with an index)

Prompt for your agent:

```text
Set up a new Python service for me with uv: FastAPI, SQLModel, Alembic and
psycopg as dependencies, ruff, mypy and pytest as dev dependencies. Add a
Dockerfile for the backend and a compose.yml with a postgres service and the
backend service, with configuration through environment variables and a
.env.example.

Create empty modules with typed function stubs and Google-style docstrings for:
a QuoteRecord table model, a loader job that upserts quotes, an API key
dependency, and the GET /quotes/{ticker} route. Do not implement them, and do not
write the migration.

I will write the implementations, the migration and the tests myself. When I ask
for a review, check my code against https://github.com/Duitenberg/onboarding,
focusing on idempotent writes, migrations, validation at the boundary, logging
and how I measured performance. Explain what you would change and why, without
rewriting it for me.
```

Done when `docker compose up -d --build` starts the stack from a fresh clone, and you can show the before and after of your profiling.

Back to [level 4](../levels/4-systems.md).
