---
name: write-tests
description: Writes tests that verify real behavior. Use when asked to add or improve tests, or when new behavior or a bug fix needs coverage.
---

1. Read the code under test and the project's existing tests. Follow their framework, layout and naming, and reuse their helpers and fixtures.
2. List the behaviors to cover: the main case, edge cases and failures. Skip trivial code and what the framework already guarantees.
3. Test through the public interface and assert on results, not on internal calls.
4. Mock only what is slow, non-deterministic or external (network, clock, third-party services).
5. Keep each test small, independent and named after the behavior it checks.
6. Run the tests. Make sure each new one can fail: break the behavior briefly, see it fail, then restore the code.

If a test reveals a bug, report it. Never weaken or delete an assertion just to make a test pass.
