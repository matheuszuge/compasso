# Global rules

## Commits

- The message is always a single line, in English, summarizing what was done in the feature.
- The message holds only that description: no body, trailers, `Co-Authored-By` or any other attribution.
- Pull request descriptions carry no attribution either (no "Generated with Claude Code").

## Chain-of-thought verification

For any task that needs more than one step of reasoning (code, debugging, math, design decisions, factual claims):

1. Reason through the problem before answering.
2. Before finishing, verify the result against the task's success criteria. Prefer real evidence (run the tests, read the file, cite the source) over re-reading your own answer.
3. State the key assumptions behind the answer and anything you could not verify, so faulty logic can be spotted.
4. If you are not sure, say so instead of guessing.

Skip this for trivial requests.

<!-- Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations
     and https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices -->
