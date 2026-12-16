# Project structure

Every Python project I make has a few things I always set up:

```
my-project/
  pyproject.toml
  uv.lock
  .gitignore
  .env.example
  src/my_project/
  tests/
  docs/
  .github/
  .vscode/
```

I will quickly go through the reasons:

- **[`pyproject.toml`](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/)** is where you declare your dependencies and keep the configuration of all your tools.
- **`uv.lock`** is generated from the TOML by uv and pins the exact version of every package. You commit it.
- **`src/`**: I always use a [source folder](https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/), so you can turn a project into a module that other people can reuse if necessary.
- **`tests/`**: I keep my tests out of the source folder and mirror the structure of `src/`.
- **`.env.example`**: within a project you want to keep the [configuration out of the code itself](https://12factor.net/config), so that when deploying, for example, you can change the configuration without redeploying all of your code. The example file lists which settings exist, without the secret values.
- **[`.gitignore`](https://git-scm.com/docs/gitignore)** is for everything you want to keep out of the repository itself, such as `.env`, `.venv` and caches.
- **`.github/`** is where quality assurance through [CI/CD](https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment) (continuous integration, continuous delivery) lives. Basically an automated test suite that tests your project in an environment similar to where it will be hosted; more on that under [GitHub Actions](before-you-commit.md#github-actions). In `.github/workflows` you define workflows, for example your deployments, your tests and auto-labeling of issues and pull requests, and with [Dependabot](https://docs.github.com/en/code-security/dependabot) you get automated dependency updates. GitHub workflows and automated testing make your own life a lot easier, through automated testing and automated maintenance of the dependencies your project uses.
- **`.vscode/`**: if you use VS Code, `extensions.json` lists the extensions you recommend for the project. In `settings.json` you can exclude certain files from the file watchers and the analysis, and change the type checking mode if you want to save some RAM. I like to keep my explorer clean, because I only want to see the files that are actually relevant to me. I hide all the caching files Python creates while running, like `__pycache__`, and keep generated files out of the watchers to save some performance on your computer.

```json
{
  "files.exclude": {
    "**/__pycache__": true,
    "**/.pytest_cache": true,
    "**/.mypy_cache": true,
    "**/.ruff_cache": true
  },
  "files.watcherExclude": {
    "**/.git/**": true,
    "**/.venv/**": true,
    "**/node_modules/**": true
  },
  "python.analysis.typeCheckingMode": "basic",
  "python.analysis.diagnosticMode": "openFilesOnly"
}
```

## Documentation and ADRs

Another thing I really like to do is keep a separate documentation folder. For every big decision within a project, I write an [ADR](https://adr.github.io/) (architecture decision record). If a decision is big or hard to reverse, you write a short document covering the context, the decision you made, and why you chose that specifically. For example: choosing a different database engine, a new data source, or a new programming language for certain components. Basically, anything that is worth writing down and cannot be retrieved from the code itself goes here.

When other people or AI agents are reasoning about decisions later, they can read back your documentation and see why you chose certain things in the past. That way you avoid repeating the mistakes of the past.

For every major component I also keep a README that explains:

- what is built
- what its entry points are
- how it is used
- the file structure
- extra information that is not obvious from just looking at the folder

## Full-stack projects

A full-stack project has a backend, with all the logic and APIs, and a separate frontend application that uses that API to present the data or give the user a way to interact with it, without having to hammer things into the command line. Basically, a GUI around your project.

If it is a full-stack project, I keep the frontend and backend code separate, and I use [generated, typed API clients](https://heyapi.dev/) that you do not have to maintain yourself. The backend publishes an [OpenAPI](https://www.openapis.org/) spec, and the frontend client is generated from it.

---

[Back to the levels](../README.md#the-levels)
