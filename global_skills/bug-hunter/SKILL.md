---
name: bug-hunter
description: Hunts for hidden bugs and duplicated functions across a whole project or a given path, not only the current diff. Run manually for a periodic audit of existing code.
argument-hint: "[path or area to focus on]"
context: fork
disable-model-invocation: true
---

Audit existing code for bugs and duplication. Report problems; do not change any file.

Focus from the user: $ARGUMENTS

## Scope

If a path or area was given, audit only that. Otherwise audit the whole project, starting from its entry points (main modules, routes, handlers, jobs, CLI commands). Skip generated, vendored and build output folders. For a review of the current branch's changes, use `review-feature` or `/code-review` instead.

## Hunt for

1. **Correctness:** unhandled errors and swallowed exceptions, null or undefined access, off-by-one and boundary mistakes, wrong async handling (missing await, unhandled promises, race conditions), resource leaks, time zone and date bugs, inconsistent validation between layers.
2. **Security at boundaries:** unvalidated input, missing authorization checks, injection, secrets in code or logs.
3. **Duplication:** functions or modules that do the same thing under different names, and code that reimplements something in the standard library or an installed dependency. Search by name and by behavior before judging.
4. **Dead code:** exported functions, files or flags that nothing uses. Search for every reference before calling something unused.

## Verify

Confirm each finding in the code before reporting it: read the callers, and when it is cheap, reproduce it with an existing test or a command. Drop anything you cannot support with evidence.

## Report

List findings from most to least severe, each with:

- `file:line`
- what is wrong and when it fails, with the evidence
- the smallest fix

Group duplicates together and say which copy to keep. End with what you did not cover. If there are no findings, say so; do not invent any.
