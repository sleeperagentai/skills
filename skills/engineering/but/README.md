# but

Makes the agent use the GitButler CLI (`but`) instead of git write commands for all version control: selective commits by file or hunk, branches and stacks, amend, squash, reorder, pull, conflict resolution, push and pull requests. Use it in any repository where GitButler is the version-control tool.

## Example prompts

- "Commit only the retry changes in `src/http/client.ts` and its test to a new branch called `http-retry`. Leave my other edits uncommitted."
- "Squash the four WIP commits on `feature-search` into one commit with a proper message."
- "Pull the latest main into this workspace and resolve any conflicts on `billing-export`."

## Example output

```text
$ but diff
uvw M src/http/client.ts
  uvw:2e4  @@ -41,6 +41,19 @@  add retry with backoff
  uvw:e2c  @@ -88,3 +101,3 @@  rename local variable
qyo M src/http/client.test.ts
kpl M README.md

$ but commit -b http-retry -m "Retry idempotent requests with backoff" uvw:2e4 qyo
Created branch http-retry
Created commit nn  Retry idempotent requests with backoff
```

```text
Committed the retry hunk in src/http/client.ts and the whole test file to a
new branch, http-retry. The variable rename (uvw:e2c) and README.md are still
uncommitted. Nothing was pushed.
```

The fast path is two commands: one `but diff` to read the IDs, one `but commit -b` that creates the branch and the commit. There is no separate branch, staging or verification step.

*Illustrative sample, not a recorded run.*
