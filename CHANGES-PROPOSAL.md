# Proposal: onboarding guide as levels + handbook

Delete this file before merging. Nothing has been pushed to `Duitenberg/onboarding`.

## Your text

Every line of the original `README.md` is still here, word for word, checked by a script. It was moved, not rewritten:

| Original section | Now in |
|---|---|
| Intro and Conclusion | `README.md` |
| Operating system, Version control, uv, Code editor | `handbook/environment.md` |
| Project structure | `handbook/project-structure.md` |
| Writing Python | `handbook/writing-python.md` |
| Before you commit | `handbook/before-you-commit.md` |
| Testing | `handbook/testing.md` |
| Git workflow | `handbook/git-workflow.md` |
| Working with coding agents | `handbook/coding-agents.md` |
| Debugging | `handbook/debugging.md` |
| Our research platform | `handbook/research-platform.md` |

The only changes to your pages are markup: inline links on terms you already wrote, headings raised one level on single-section pages, one page title ("Your environment"), a back link, and the `#github-actions` anchor now pointing to `before-you-commit.md`. Exercises 1 and 2 are unchanged apart from five inline links.

## New

- `README.md`: "The levels" table, three short paragraphs on how the levels work, and the handbook index
- `levels/0-setup.md` to `levels/5-contributing.md`: read, build, and a "you can explain" checklist per level
- `exercises/03` to `05`: ship the loader, serve the prices, first real PR (same format as your exercises)
- Outlines for `handbook/databases.md`, `authentication.md`, `infrastructure-as-code.md`, `telemetry.md` and `performance.md`: topics, what the research platform does today (taken from its repo and docs), and resources. The opinions are yours to write.
- `.github/workflows/links.yml`: checks every link on each PR and weekly. About 165 external links were added; I spot-checked the least obvious ones but could not test them all from here.

## Flagged, not changed (your wording)

- **pip:** "pip does not do exact dependency pinning" is not quite right. `pip freeze` pins exact versions; what uv adds is a resolved lockfile covering transitive dependencies, with hashes.
- **Black:** you recommend Ruff for formatting but list the Black Formatter extension.
- **mypy:** `strict = true` will bury beginners. Exercise 2 asks for strict; consider `basic` until level 3.
- **CLAUDE.md:** Claude Code can now read `AGENTS.md` directly ([docs](https://code.claude.com/docs/en/memory)), so the `@AGENTS.md` import may no longer be needed.
- **Stale since you wrote it:** the Copilot pricing paragraph, "ask me about it" for ratchet (now linked), and "TypeSafe's new Jev model" (no link found).
- **Committee projects:** the intro and level 5 send people to the Duitenberg org, which has no public project with starter issues. Level 5 does not work until one exists.
