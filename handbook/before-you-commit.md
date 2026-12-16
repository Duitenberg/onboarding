# Before you commit

Before you commit or push any changes, there are a few checks you or your AI agents can run: linting, formatting, type checks and tests.

```bash
uv run ruff check --fix
uv run ruff format
uv run mypy src
uv run pytest
```

Please run your local test suite before committing, so you do not have to wait for CI to find out you broke something.

## Pre-commit hooks

Something I like to use is [pre-commit hooks](https://pre-commit.com/). A [pre-commit hook](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks) is a script that runs before every commit. In it you can, for example, check that you are not uploading a 10 GB file to GitHub and fail the commit because of it, normalize line endings, or remove trailing whitespace. You can also use it to generate code graphs, run your local checks, or stop the commit when it does not pass certain checks or your test suite fails.

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: check-added-large-files
      - id: end-of-file-fixer
      - id: trailing-whitespace
  - repo: local
    hooks:
      - id: ruff-check
        name: ruff check
        entry: uv run ruff check --fix --exit-non-zero-on-fix
        language: system
        types: [python]
      - id: ruff-format
        name: ruff format
        entry: uv run ruff format
        language: system
        types: [python]
      - id: mypy
        name: mypy
        entry: uv run mypy src
        language: system
        pass_filenames: false
```

`pre-commit` is a tool like any other, so first add it to your dev dependencies with `uv add --dev pre-commit`.

Install it once per repository with `uv run pre-commit install`.

## GitHub Actions

[GitHub Actions](https://docs.github.com/en/actions) is GitHub's [CI/CD](https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment). It lets you run test suites, including more extensive ones, on a server: it rebuilds your whole project from scratch and runs all the tests, on a machine very similar to where the code will actually run. That checks that everything in the codebase still works as it did before, with your new change in it.

Believe it or not, your computer, where you write the code, will probably be slightly different from the place where the code will be hosted, or where the final version of the code will live. That difference is worth testing, and it is the main reason CI/CD exists. It lets other people, reviewers for example, see that your change passes the test suites, and it lets you set up the testing environment as close as possible to how the code will run on the actual server. For example, to check that you are not relying on some random operating system library that only exists on your computer.

```yaml
# .github/workflows/checks.yml
name: checks
on: [pull_request]
jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: astral-sh/setup-uv@v7
      - run: uv sync --frozen
      - run: uv run ruff check
      - run: uv run ruff format --check
      - run: uv run mypy src
      - run: uv run pytest -m "not integration"
```

---

[Back to the levels](../README.md#the-levels)
