# Our research platform

The current research platform is a bit messy, because I have not cleaned it up in some time, but it uses most of the principles in this guide. It is the project we worked on last year.

The stack:

- **[FastAPI](https://fastapi.tiangolo.com/)** is the most common API framework for Python projects. It has really nice abstractions for building APIs and works very well with libraries like [SQLAlchemy](https://www.sqlalchemy.org/) and [Pydantic](https://docs.pydantic.dev/).
- **[SQLModel](https://sqlmodel.tiangolo.com/)** is an [ORM](https://en.wikipedia.org/wiki/Object%E2%80%93relational_mapping) (object-relational mapping), built on SQLAlchemy and Pydantic, that lets you do database modeling without having to learn all of SQL. To understand an ORM, you need to understand two things: the basics of **[PostgreSQL](https://www.postgresql.org/docs/current/tutorial.html)** (tables, rows, objects and the different data types), and Python data modeling, typing your objects through Pydantic. Keeping those two separate can be annoying. Writing a model once, referencing it from your code, and having it map one-to-one to a table inside Postgres is pretty useful, and that is the reason I like to use an ORM. You still have to learn a bit of SQL for Postgres.
- **[LangChain](https://docs.langchain.com/)** for building agents. I enjoy it because it is model-agnostic and has a lot of functionality. It is not perfect, but it does most of the job. If you want graph-based agents, or a supervisor with subagents, **[LangGraph](https://www.langchain.com/langgraph)** works well for that.
- **[pandas](https://pandas.pydata.org/)** for financial data. There is also an open-source library called **[edgartools](https://github.com/dgunning/edgartools)**, built specifically for SEC EDGAR data, which does better financial processing and filing document processing for us.
- **[React](https://react.dev/), [Vite](https://vite.dev/) and [Bun](https://bun.sh/)** for the frontend. Bun is a package manager similar to uv, but wider: it uses the [npm](https://www.npmjs.com/) packages you are probably already familiar with, and goes a bit further as a runtime and bundler too.

I have mostly talked about the backend, because I am mostly a backend/ML engineer. For frontends I cannot teach you as much, but I still recommend these tools, or finding your own approach and the tools you like.

## Docker and Docker Compose

Then reproducibility. For every project I will eventually host or put in prod, I use [Docker](https://docs.docker.com/get-started/) and build a Docker image. A Docker image is a packaged snapshot of your application with its operating system, dependencies and code, so it runs the same on every machine. On top of that I use [Docker Compose](https://docs.docker.com/compose/), which lets you combine different Docker images into services that run together. For example:

- a database service (PostgreSQL)
- a [Redis](https://redis.io/) cache service
- a file storage service ([SeaweedFS](https://github.com/seaweedfs/seaweedfs), S3 compatible)
- a database viewer service ([Adminer](https://www.adminer.org/))
- a backend service
- a frontend service

You can run all of them together from one compose file:

```bash
docker compose up -d --build
```

---

[Back to the levels](../README.md#the-levels)
