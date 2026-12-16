# Debugging

I can go on for hours about debugging, but very simply:

1. First look at what the actual problem is, and see if you can reproduce it.
2. Add extra logging around the problem.
3. If that does not work, use the [Python debugger](https://code.visualstudio.com/docs/python/debugging) and set breakpoints to see where the problem is.
4. If that still does not work, ask for help or have an AI agent look at it.

Whenever there is a problem with the code, I like to fix the fundamental problem for good rather than the symptom, even if it takes a bit longer. AI agents sometimes also tend to put a quick patch on the symptom, like a `try/except` or a default value that makes the error go away. That is putting a band-aid on a bullet wound: it looks fixed for now, but it will definitely cause issues later. So instead of patching around something you have control over, find the base of it and fix the real issue.

---

[Back to the levels](../README.md#the-levels)
