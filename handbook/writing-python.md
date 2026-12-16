# Writing Python

## Learning Python itself

If you are new to Python, I recommend any 2, 3 or 6 hour YouTube course that covers all the different topics. They go over everything and explain all the different syntax. Play around and try things out as you are working through the topics. When you are learning, it is best to look at it, hear it, and practice it while you are looking at it. That way you get the full learning loop: seeing the functions explained, but also doing it yourself.

## Linting and naming

Within Python there is something called [linting](https://docs.astral.sh/ruff/linter/). You can write the same code in many different ways; a linter keeps your code readable and maintainable by enforcing one consistent way. I use [Ruff](https://docs.astral.sh/ruff/) for linting and formatting.

An example is variable naming. It is a much discussed topic and everybody is very opinionated about it. If you look at researchers' code, or the code that comes with papers, you will find a lot of short variable names. They write their code like math equations. In production, at real companies, people keep variable and function names as actual words that you can read in one go.

The rule: if you can read a function name and unambiguously understand what the function does, you wrote a good function name.

```python
# no
def calc(df, w, r):
    ...

# yes
def compute_portfolio_return(prices: pd.DataFrame, weights: pd.Series, risk_free_rate: float) -> float:
    ...
```

## Type annotations

Python is very loose. It does not require [type annotations](https://docs.python.org/3/library/typing.html), and you are allowed to pass everything around as dicts. I really do not enjoy that, and it also makes your agents write very bad code. So for everything in Python, I keep it type-annotated: for any data structure you use, you make the type you want explicit.

```python
# no: every caller has to guess which keys exist
def load_quote(path: Path) -> dict:
    ...

# yes
@dataclass(frozen=True)
class Quote:
    ticker: str
    date: datetime.date
    close: Decimal
    volume: int

def load_quote(path: Path) -> Quote:
    ...
```

This helps you in a few different ways:

- Your agents write much better code.
- Your code editor gives you autocomplete on whatever you are writing. When the type is properly annotated, the editor knows what you are working with, and when you want to call a function on that type, it shows you the list of functions the type already has.
- Type checkers like [Pyright](https://microsoft.github.io/pyright/) (inside Pylance) and [mypy](https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html) can verify much more of your code before you ever run it.
- Most other languages, C++ definitely, require you to define the type. Making the type of whatever data structure you pass around explicit is a good habit, so that when you switch from Python to C++ or Go, you do not carry bad habits with you.

A good check to see if you are doing it well: if further down in the code you have to do type checks ([`isinstance`](https://docs.python.org/3/library/functions.html#isinstance)) in the logic itself, you are not using type annotations correctly. Fix the type where the data comes from.

The configuration I use, from our research platform:

```toml
[tool.ruff]
target-version = "py313"

[tool.ruff.lint]
select = [
    "E", "W",   # pycodestyle
    "F",        # pyflakes: unused imports, undefined names
    "I",        # import sorting
    "B",        # bugbear: likely bugs
    "C4",       # comprehensions
    "UP",       # modern syntax for the target Python
    "ARG001",   # unused function arguments
    "T201",     # print() in committed code
]

[tool.mypy]
strict = true
```

## No default values for outside data

Something I have noticed and find very important: whenever data comes from outside the code, preferably do not use default values, or as little as possible.

What I mean is this. Say you are loading a dataset, and that dataset has a few holes or missing data because someone messed something up. That can happen. I prefer the code that loads it to throw an error when something is wrong with the data, rather than filling the missing data with placeholders. Otherwise, when you are analyzing it, it is much harder to know why certain numbers are off, especially when the numbers are not obviously wrong.

```python
# no: a missing price becomes 0.0 and your backtest makes up returns
close = row.get("close", 0.0)

# yes
if "close" not in row:
    raise ValueError(f"Missing close price for {ticker} on {date}")
close = Decimal(row["close"])
```

Default loading is very easy to do in Python, and if you use a lot of it, it becomes much less deterministic whether a value is a default or actually loaded from real data. That makes your debugging a living hell. If another component of your system relies on this component for its data, and that data is broken somewhere upstream, you have to go through all the different layers just to find out it was a default value all along.

## One function, one job

This is not really specific to Python, it is software engineering in general: I keep most functions to one job. Sounds obvious, but there are many different kinds of jobs, like fetching data, transforming it, splitting it and presenting it.

I really like the satisfying feeling of having a lot of small components that you call from a bigger function, and it all just works together. You can test each small component by itself, and the bigger function just becomes calling a bunch of components. If you go all the way up to your main file, the entry point of your program, you want to call one function, and that function calls all the different subsystems, where each subsystem can run and be tested on its own.

```python
def run_momentum_report(ticker: str, output_path: Path) -> None:
    """Build and save the momentum report for one ticker."""
    prices = fetch_daily_prices(ticker)
    clean_prices = drop_non_trading_days(prices)
    momentum = compute_momentum(clean_prices, lookback_days=90)
    write_report(momentum, output_path)
```

This gives a very maintainable structure and makes it easy for people to work together. Imagine that whole report was one function of 300 lines. One person is switching the price source from CSV files to an API, another is changing how momentum is calculated. They both have to edit the same function, their changes collide, and neither can test their part without running the whole thing. With the split above, each of them changes one small function and tests it on its own.

## A few smaller things

- For paths I use [`pathlib`](https://docs.python.org/3/library/pathlib.html). For printing and formatting I use [f-strings](https://docs.python.org/3/tutorial/inputoutput.html#formatted-string-literals).
- Logging is required. In any project that will be hosted on a cloud server, or anywhere you cannot directly read the output, I use [`logging`](https://docs.python.org/3/howto/logging.html), because it gives you timestamps and a lot of other useful metadata that you do not want to write into every print statement yourself. It also gives you better [telemetry](telemetry.md) and an overview of your project as it runs.
- `CamelCase` for classes, `snake_case` for functions and variables.
- For exception handling, when something breaks I catch the [specific exception](https://docs.python.org/3/tutorial/errors.html), rather than doing a catch-all `except Exception`.

## Docstrings

Within a file or module you have internal private functions and public functions. Public functions are the ones you present to other modules or to your main program, and they will probably be used the most by other systems.

When you write a function, you will have forgotten you wrote it in 3 or 4 months. You want to leave yourself a small breadcrumb: why you wrote the function, what the inputs are, what types they have, and very shortly what it does. That is where [docstrings](https://peps.python.org/pep-0257/) come in. Docstrings are Python's built-in documentation, basically comments attached to the function. For every argument, return value or error you raise, you write a short description of what it is or how it is used. Preferably write something better than just repeating the variable name, or add a bit of extra information.

I use the [Google style](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings):

```python
def annualized_volatility(daily_returns: pd.Series, trading_days: int = 252) -> float:
    """Compute annualized volatility from daily simple returns.

    Args:
        daily_returns: Daily simple returns, one row per trading day.
        trading_days: Trading days per year used for scaling.

    Returns:
        Annualized standard deviation of returns.

    Raises:
        ValueError: If fewer than two returns are provided.
    """
```

## Further reading

- The [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html) if you want to go a bit deeper.
- The [SOLID principles](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html) of programming.

---

[Back to the levels](../README.md#the-levels)
