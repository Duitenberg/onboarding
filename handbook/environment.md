# Your environment

## Operating system

Most of the projects I work on, I work on in Linux. I prefer Linux because it has much better tooling. AI agents are better at working in it, and most [GitHub Actions runners](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners) and servers run on Linux. It is more widely used overall, and skills in a Linux terminal will help you further along in your career.

If you do not want to switch away from your Windows laptop, you can still use Linux through [WSL2](https://learn.microsoft.com/en-us/windows/wsl/install). Installing WSL is easy nowadays and has first-party support. I use it every day and it works well:

```powershell
wsl --install
```

You can also just use Linux directly on any computer, which works great too.

The language of the Linux terminal is [Bash](https://linuxcommand.org/lc3_learning_the_shell.php). Every command in this guide is a Bash command, and the scripts in our projects (setup, lint and test scripts) are Bash scripts too. You do not need to master it, but learn the basics: moving around folders (`cd`, `ls`, `pwd`), reading files (`cat`, `less`), searching (`grep`, `find`), [pipes](https://linuxcommand.org/lc3_lts0070.php) (`|`) and [environment variables](https://help.ubuntu.com/community/EnvironmentVariables). Agents also work through Bash all the time, so being able to read the commands they run is how you know what they are doing on your machine. [The Linux command line for beginners](https://ubuntu.com/tutorials/command-line-for-beginners) from Ubuntu is a good place to start.

## Version control: Git and GitHub

[Git](https://git-scm.com/) is the [version control](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control) system itself: it runs on your machine and tracks every change to your code. [GitHub](https://github.com/) is basically a wrapper around Git. It hosts your Git repositories and adds everything around them, like [pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests), [issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues), [code review](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews) and [GitHub Actions](https://docs.github.com/en/actions). There are a few other nice full-stack platforms around Git, such as [GitLab](https://about.gitlab.com/) and [Bitbucket](https://bitbucket.org/), but GitHub is the one I primarily use.

You probably already have a GitHub account, otherwise you would not be reading this. You have probably also set your identity already, but if not, you can do it like this:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Same with setting up an SSH key: [GitHub's guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

If you are new to Git, I recommend watching [How Git Works: Explained in 4 Minutes](https://www.youtube.com/watch?v=e9lnsKot_SQ) from [ByteByteGo](https://www.youtube.com/@ByteByteGo). It is a short four-minute video on repositories, branches and commits, and it links to a more extensive guide if you want to go deeper.

I really enjoy the ByteByteGo videos in general. They are a really good source of illustrations of pretty complicated system design topics. Watch the older videos especially: the newer ones are a little bit off, but the old ones are definitely really good.

## Python and dependencies: uv

Now we get to working in Python itself. Within Python you need something that can pin the dependencies of your projects. The standard tool is [pip](https://pip.pypa.io/), which you are probably familiar with, but pip does not do exact dependency pinning, and that makes it hard to recreate a project on another machine.

[uv](https://docs.astral.sh/uv/) replaces pip (it even accepts the same `uv pip install` commands) and does exact dependency pinning through a [lock file](https://docs.astral.sh/uv/concepts/projects/). That allows for a few things:

- [Security scanning](https://github.com/pypa/pip-audit) of all your dependencies becomes much easier.
- Everybody gets [reproducible builds](https://reproducible-builds.org/).
- Dependency clashes, where two packages need versions of a third that do not go together, show up immediately when you pin.

I use uv for installing all my Python libraries. You can install it like this:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv python install 3.13
```

Add packages with `uv add <package>`, not by typing version numbers into files yourself.

## Code editor

There are a lot of different code editors out there. I will not tell you which one to use, but I will tell you which one I prefer. I have tried a few. Over time I went from very heavy editors like [Visual Studio](https://visualstudio.microsoft.com/) to [IntelliJ](https://www.jetbrains.com/idea/) and a few others. The one I like most is [VS Code](https://code.visualstudio.com/), because you can shape and customize it to your own workflow, and it gives a good base to do that.

If you are more of a keyboard warrior, you can also get into [Vim](https://www.vim.org/), but that mostly means working in a Linux terminal.

These are the extensions I use:

| Area | Extensions |
|---|---|
| Python | [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python), [Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance), [Python Debugger](https://marketplace.visualstudio.com/items?itemName=ms-python.debugpy), Python Environments, [Black Formatter](https://marketplace.visualstudio.com/items?itemName=ms-python.black-formatter), [autoDocstring](https://marketplace.visualstudio.com/items?itemName=njpwerner.autodocstring) |
| Notebooks | [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter), Jupyter Keymap, Jupyter Notebook Renderers, Jupyter Cell Tags, Jupyter Slide Show |
| Git and GitHub | [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens), [GitHub Pull Requests](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github), [GitHub Actions](https://marketplace.visualstudio.com/items?itemName=github.vscode-github-actions) |
| Coding agents | [Claude Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code), [Codex](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt) |
| Containers and cloud | [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker), [Container Tools](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-containers), [Bicep](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-bicep) |
| Security | [Aikido Security](https://www.aikido.dev/) |
| Data | [Rainbow CSV](https://marketplace.visualstudio.com/items?itemName=mechatroner.rainbow-csv) |
| Other languages | [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack), [clangd](https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.vscode-clangd), [CMake Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools), [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop), [Astro](https://marketplace.visualstudio.com/items?itemName=astro-build.astro-vscode) |

The coding agents I prefer to use inside VS Code, rather than through their web apps, are [Codex](https://openai.com/codex/) and [Claude Code](https://code.claude.com/docs). In the past I loved [Copilot](https://github.com/features/copilot), back when you still paid per message instead of per token. That meant you could leverage the hell out of every agent request: you paid something like 8 cents for a request that burned through 5 or 10 million tokens, which was crazy.

---

[Back to the levels](../README.md#the-levels)
