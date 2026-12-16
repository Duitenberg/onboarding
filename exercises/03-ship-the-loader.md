# Exercise 3: ship the loader

Take your loader from [exercise 2](02-price-data-loader.md) and make it safe to change: real tests, checks before every commit, CI on every pull request, and one pull request that someone could actually review.

Write the tests for the named cases from exercise 2. Add one change of your own as a pull request in your own repository: for example, a third adapter for another data source, or a check that the CSV and API close prices agree within a tolerance. Keep it to one story.

Prompt for your agent:

```text
In my price loader project, set up pre-commit hooks (large files, trailing
whitespace, end of file, ruff check, ruff format, mypy) and make sure the GitHub
Actions workflow runs ruff, mypy and pytest on every pull request, skipping tests
marked as integration.

Do not write the tests or the feature for me. When I ask for a review of my pull
request, check it against https://github.com/Duitenberg/onboarding, focusing on:
whether the tests check behavior rather than mirror the implementation, which
edge cases are missing, whether the PR is one story, and whether every commit
message follows the guide. Explain what you would change and why, without
rewriting it for me.
```

Done when CI passes on your pull request and you merged it yourself.

Back to [level 3](../levels/3-shipping.md).
