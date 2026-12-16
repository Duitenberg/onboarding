# Pulling off a project in the Duitenberg Quant Committee?

*An opinionated guide to building Python-based quant development projects*

Welcome to the engineering onboarding guide for the Duitenberg Quantitative Finance Committee. Within our committee we mostly write code in Python and probably a bit of C++. This guide is specifically about writing Python. It is an overview of what I have learned over the last few years building our own research platform, plus my own Python experience.

Take whatever you think is useful, and treat (most) things as suggestions rather than something you have to follow. You do not have to share every opinion I have about which tools to use or SWE in general, but this is the way I prefer to work when working in Python.

Based on your current experience with coding, there are a few stages you can get into:

- **New to programming:** start with a smaller project, like loading price data from a CSV file ([exercise 1](exercises/01-prices-from-csv.md)).
- **Already a bit comfortable with Python:** you can get into writing, for example, a data loader adapter ([exercise 2](exercises/02-price-data-loader.md)).
- **Already building your own projects:** start working towards your first PR on one of our [committee projects](https://github.com/Duitenberg).

Each exercise is short and comes with a prompt for your [coding agent](handbook/coding-agents.md): the agent sets up the layout of the project, you write the code yourself, and the agent reviews your work.

The sections are ordered from least to most experienced. The point is to help you be successful, or at least get familiar with the tools most people use to write software, without having to discover all of this yourself. Basically, the fundamentals.

## The levels

| Level | You build | Read first |
|---|---|---|
| [0. Set up](levels/0-setup.md) | A working Linux, Git and Python setup | [Your environment](handbook/environment.md) |
| [1. First code](levels/1-first-code.md) | [Exercise 1](exercises/01-prices-from-csv.md): prices from a CSV | [Learning Python itself](handbook/writing-python.md#learning-python-itself), [If you are starting out](handbook/coding-agents.md#if-you-are-starting-out) |
| [2. Code someone else can read](levels/2-readable-code.md) | [Exercise 2](exercises/02-price-data-loader.md): a loader with adapters | [Writing Python](handbook/writing-python.md), [Project structure](handbook/project-structure.md) |
| [3. Shipping safely](levels/3-shipping.md) | [Exercise 3](exercises/03-ship-the-loader.md): tests, CI and a reviewable PR | [Before you commit](handbook/before-you-commit.md), [Testing](handbook/testing.md), [Git workflow](handbook/git-workflow.md), [Debugging](handbook/debugging.md) |
| [4. Systems](levels/4-systems.md) | [Exercise 4](exercises/04-serve-the-prices.md): serve prices from Postgres in Docker | [Our research platform](handbook/research-platform.md) and the systems pages below |
| [5. Contributing](levels/5-contributing.md) | [Exercise 5](exercises/05-first-real-pr.md): your first PR on a committee project | [Working with coding agents](handbook/coding-agents.md) |

Level 0 is only setup: read the page, get your tools working, and move on once you can answer its "you can explain" list. From level 1 on, every level works the same way: read the pages, build the exercise, and check yourself against the "you can explain" list on the level page. Your coding agent reviews the exercise. When you finish one, post a link to your exercise repo in the committee chat, so people know where you are. From level 5 on, a person reviews your work.

You do not have to start at level 0. Skim the "you can explain" list of a level: if you can already answer all of it, move on.

## The handbook

The reference behind the levels. Read the pages when a level points to them, or whenever you need them.

- [Your environment](handbook/environment.md): operating system, Git and GitHub, uv, code editor
- [Project structure](handbook/project-structure.md)
- [Writing Python](handbook/writing-python.md)
- [Before you commit](handbook/before-you-commit.md): checks, pre-commit hooks, GitHub Actions
- [Testing](handbook/testing.md)
- [Git workflow](handbook/git-workflow.md)
- [Working with coding agents](handbook/coding-agents.md)
- [Debugging](handbook/debugging.md)
- [Our research platform](handbook/research-platform.md): the stack, Docker and Docker Compose

Systems:

- [Databases](handbook/databases.md)
- [Authentication](handbook/authentication.md)
- [Infrastructure as code](handbook/infrastructure-as-code.md)
- [Telemetry](handbook/telemetry.md)
- [Performance: profiling and optimization](handbook/performance.md)

## Conclusion

After reading through this guide, you have a decent understanding of the tools and fundamentals for building an application in Python, and of the standards most people and platforms use when working in Python. It only scratches the surface of software engineering, but it is a pretty good beginning to a wider view of the world of the projects you will be working in.

Just reading is not going to make you a better engineer, though. The real experience comes from actually trying, building and working with these tools. I encourage you to start playing around with your own projects, or try to contribute to the projects we already have.

Best of luck!

Dejan Honderd
