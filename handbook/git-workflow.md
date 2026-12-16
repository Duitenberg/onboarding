# Git workflow

A [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) (PR) is a request to merge the changes on your branch into the main branch, so other people can review them first.

When I work on a project by myself, my PRs can be as big as I want, because I am the only one responsible for them. When working with other people, it is smart to shape your PRs so someone else can actually review them.

For example, when you are building a certain function or submodule, every big change becomes one pull request. I do not care that much about the line count, especially when refactoring. What matters is whether the pull request is one story, one feature, rather than an ADHD brain where, while working, you go "oh, I can also fix this, and this, and that."

When I am working on something and find an issue that is worth fixing but is not what I am working on, I write a [GitHub issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues) for the project. I come back to it later and decide whether it really needs fixing. If it needs fixing fast, I open a new [git worktree](https://git-scm.com/docs/git-worktree) based on the main branch I want to merge into, write the short fix there, merge it, and merge that back into my own branch.

If someone else is reviewing your work, it is nice to keep it to one thing.

For [commit messages](https://www.conventionalcommits.org/), I start with one word, for example `feat`, `fix`, `refactor` or `test`, followed by a short description of what you did in that commit:

```
fix: reject quotes with a missing close price
```

See every commit as one small update or upgrade of your project that you can refer back to if needed. Sometimes people [cherry-pick](https://git-scm.com/docs/git-cherry-pick) certain commits into their own branch while they work. Even after your pull request is merged, they can still take specific commits out of it without merging everything else. So keep commits small, one change each.

---

[Back to the levels](../README.md#the-levels)
