# Working with coding agents

Depending on how experienced you are with coding: when starting out, I advise not to use coding agents very heavily. They write code very fast, but if you are unable to review their work or set the right boundaries and oracles, they will very quickly produce bad work that harms the project you are working on. The exception is a very quick proof of concept of a new idea. Go fast there, but assume the whole thing can be thrown away.

The rabbit hole of learning to work with coding tools is very, very deep. There are a ton of YouTube videos and guides on how to use them, but I recommend starting with the basic setup of [Claude Code](https://code.claude.com/docs) or [Codex](https://learn.chatgpt.com/docs). I use both, because they change every day and new models get released all the time.

## Rules

For most projects I give the agents rules. Most of the time I point them to [`CONTRIBUTING.md`](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/setting-guidelines-for-repository-contributors) or the documentation for my coding standards. Anything agent-specific, or things agents normally struggle with, goes in [`AGENTS.md`](https://agents.md/).

I like to keep all agent instructions in one place. Codex reads `AGENTS.md` by default, and for Claude I just point [`CLAUDE.md`](https://code.claude.com/docs/en/memory) towards it, because I do not like updating multiple places for one thing:

```markdown
<!-- CLAUDE.md -->
@AGENTS.md
```

## Skills

Agents are more powerful when they have access to [skills](https://code.claude.com/docs/en/skills). A skillset I really like is [grill-me from Matt Pocock](https://github.com/mattpocock/skills); he has a wide set of skills I use. I also made my own skillset called [ratchet](https://github.com/dej-h/ratchet), ask me about it.

## Prompting

The best prompts, for me, give the agent a specific goal to work towards, with very clear requirements and an oracle outside of itself that it can test against to see if it reached the goal. That way you can leave the agent running towards that goal within the limits and requirements you set, and you get everything you need from it for that project.

If the project or task is very large, make the agent write its goal and plan to a markdown file outside its own context. Then have it call another agent or [subagent](https://code.claude.com/docs/en/sub-agents) with a fresh context window, to review the current local work against the requirements as originally written down. That is usually the 80/20 of working with coding agents.

I still review all the code agents write when I care about the module or about its maintainability in the future. For a small UI feature or something similar, I sometimes skip the review if my whole testing pipeline already passes.

That only goes for my own projects. When you work on a shared project and open a pull request with agent-written code you did not review yourself, you are not saving time. You are handing the actual review, and the work of making the code correct, to the person who has to review it. That is a direct form of laziness and is generally not appreciated, here or anywhere you would work in the future! Review it yourself first, then ask someone else. In other words, respect people's time.

Something I really like about agents is that they can run end-to-end tests for you. They can set up a disposable database, run the end-to-end tests, and actually prove that whatever you are working on works all the way through to your original goal.

Whenever you use external APIs/integrations, make sure the agent takes the latest information from that API's documentation or source. If you let an agent work from memory, it will make a lot of mistakes. I made my own tool for this, [JevSeek](https://github.com/dej-h/jevseek), for finding API capabilities, using TypeSafe's new Jev model. Take a look if you want your agents to find APIs and their details faster.

It sounds obvious, but do not share your secrets, like API keys, with an agent. There is a good chance they get leaked, and you do not want someone maxing out your token bill, or whatever bill that key is linked to, or getting into your computer or Google account.

## If you are starting out

Like I said before: if you are still starting out with coding, I strongly encourage you to not only let agents write (all) your code. Try to understand what you are building and how it works (if you intend to get better in the field), before writing it yourself or using an agent to write some of it for you.

> *You do not want to be the person who can only write code as well as an agent can. Your skill ceiling becomes whatever an AI can make, and over time, leaning on it like that takes the joy out of creating/building as well (speaking from my own experience).*

The check I use for agent work: after you or the agent finished, can you explain the trade-offs you made? Why you chose a certain module, why you chose the abstractions you made, how you tested it, and why this part matters for the project? If you cannot, you are gambling. You closed your eyes, gave it a prompt, scrolled through the agent's summary and decided it was good enough.

---

[Back to the levels](../README.md#the-levels)
