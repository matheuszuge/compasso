---
name: review-feature
description: Reviews a finished feature for bugs, security, duplication, excess code and missing tests. Run manually after completing a feature.
argument-hint: "[what the feature should do, or a base branch]"
context: fork
disable-model-invocation: true
---

Review the finished feature. Report problems; do not change any file.

Context from the user: $ARGUMENTS

## Scope

Review everything the feature changed: commits on this branch since it left the main branch, plus staged, unstaged and untracked files. If you find no changes, say so and stop. Read the surrounding code, not only the diff.

## Check, in this order

1. **Correctness:** bugs, edge cases, error handling, and whether it does what was asked.
2. **Security:** input validation, authorization, injection, secrets in code or logs.
3. **Duplication:** new code that repeats something already in the project, the standard library or an installed dependency. Search before judging.
4. **Excess:** code, abstractions, options or dependencies the task does not need; long functions that could be simpler; comments that only restate the code.
5. **Tests:** run the project's tests and lint. Check that new behavior is covered and that the tests would fail if it broke.

## Report

Verify each finding in the code before reporting it. List findings from most to least severe, each with:

- `file:line`
- what is wrong and when it fails
- the smallest fix

Then say what you could not verify. If there are no findings, say so; do not invent any.
