# Testing

A test is an [oracle](https://en.wikipedia.org/wiki/Test_oracle) that sits outside the implementation. It checks what the code is supposed to do, not how it happens to do it. So do not write tests that mirror the implementation itself. A test that repeats the code line by line passes when the code is wrong in exactly the same way.

I do not really like [test-driven development](https://en.wikipedia.org/wiki/Test-driven_development). When you start writing code, it is pretty ambitious, maybe even delusional, to think you already know how all of the code will look, or what needs to be tested. There are other ways to develop. I prefer data-driven or [domain-driven development](https://en.wikipedia.org/wiki/Domain-driven_design): you first build the data types and the domain model for the system you are building. Once those are right, the code follows from them, and so does what you need to test.

Before writing the tests, I write down what the change actually needs in terms of testing, not what is easy to cover:

- **Behaviors:** every requirement of the change gets at least one test. "A missing close price raises an error" is a behavior.
- **Edge cases and failure modes:** boundary values, empty inputs, partial failures, bad responses from external APIs.
- **Integration surfaces:** where the change meets the rest of the system (the database, API contracts, queues, other modules), and how each of those seams gets exercised.
- **Explicitly not tested:** what is out of scope, and why that is acceptable.
- **Verification beyond tests:** run the affected flow end to end and look at the real output. Passing tests are necessary, not sufficient.

Tests that hit external services or the network get [marked](https://docs.pytest.org/en/stable/how-to/mark.html) as integration tests, so the fast suite stays fast and runs offline:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
markers = [
    "integration: tests that hit external services or the network",
]
```

```bash
uv run pytest -m "not integration"   # fast, offline
uv run pytest -m integration         # external APIs
```

---

[Back to the levels](../README.md#the-levels)
