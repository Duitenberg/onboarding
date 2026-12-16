# Level 2: Code someone else can read

**Goal:** write code that another person, or an agent, can read, trust and build on.

## Read

- [Writing Python](../handbook/writing-python.md)
- [Project structure](../handbook/project-structure.md)

## Build

- [Exercise 2: a price data loader with adapters](../exercises/02-price-data-loader.md)

## You can explain

- Why the loader raises an error on a missing close price instead of filling in a default
- Why `Quote` is a frozen dataclass and not a dict
- What the `PriceSource` protocol buys you when you add a third data source
- How each function in your loader does one job
- What ruff and mypy caught in your code, and why it mattered

Previous: [Level 1](1-first-code.md) · Next: [Level 3](3-shipping.md) · [All levels](../README.md#the-levels)
