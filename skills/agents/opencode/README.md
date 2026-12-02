# opencode

Delegates coding work to the OpenCode CLI as an external worker, driven through Hermes terminal and process tools. Reach for it for one-shot tasks with `opencode run`, longer interactive sessions in the background, PR reviews, or several tasks in parallel in separate worktrees.

## Example prompts

- "Use OpenCode to add retry logic to the API calls in ~/project and update the tests."
- "Have OpenCode review PR 42 in ~/project and report bugs, security risks and test gaps."
- "Run two OpenCode workers in parallel: one fixes issue #101, the other adds parser regression tests, each in its own worktree."

## Example output

```text
terminal(command="opencode --version")
terminal(command="opencode auth list")
  -> 1 provider configured (openrouter)

terminal(command="opencode run 'Add retry logic to API calls and update tests'",
         workdir="~/project")
  -> exit 0

Summary
- Files changed:
    src/api/client.py      retry wrapper with exponential backoff, 3 attempts
    tests/test_client.py   3 new cases: retry on 503, give up after 3, no retry on 4xx
- Tests: 41 passed
- Remaining risk: POST requests are retried too. Confirm those endpoints are
  idempotent, or limit retries to GET.
- Next step: review the diff, then commit.
```

For iterative work the skill starts the TUI in the background instead (`terminal(command="opencode", background=true, pty=true)`), sends prompts with `process(action="submit", ...)`, checks progress with `poll` and `log`, and exits with Ctrl+C, never `/exit`.

*Illustrative sample, not a recorded run.*
