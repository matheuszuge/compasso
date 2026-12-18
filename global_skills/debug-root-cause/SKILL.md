---
name: debug-root-cause
description: Finds the root cause of a bug before any code changes. Use when something fails, throws, returns a wrong result, is flaky, or "used to work".
---

Do not change code to fix the bug until you can explain why it happens.

1. **Reproduce** it with the smallest command or test you can. If you cannot, say so and ask for what is missing (logs, input, environment).
2. **Read** the whole error and stack trace, and the code it points to.
3. **Check what changed** recently: `git log`, `git diff`, dependencies, configuration.
4. **Hypothesize** one cause at a time and test it with evidence (a log, a debugger, a test). Discard it if the evidence disagrees.
5. **Fix the cause**, not the symptom, with the smallest change. Check other callers of the same code for the same problem.
6. **Prove it:** add a test that fails without the fix and passes with it, then run the existing tests.
7. **Report** the cause, the fix, and anything still unexplained.

Remove temporary logs and debug code before finishing.
