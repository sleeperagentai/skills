# delegate-task-tool

Operating rules for Hermes's built-in `delegate_task` tool, which spawns subagents in isolated contexts. It covers how to write the `goal` and `context`, how to size and batch parallel tasks (three at a time), and how to verify what a child reports before telling the user it worked.

## Example prompts

- "Split the five tasks in `docs/plans/billing-refactor.md` across subagents and get them implemented on `feat/billing`."
- "Run three parallel read-only reviewers over the render pipeline branch, one per layer, then fix what they find."
- "The subagent working on the Storybook inventory was truncated with files uncommitted. Finish the job."

## Example output

```text
Pre-dispatch check (parent)
  git cat-file -e origin/main:apps/api/billing/invoice.go     ok
  git cat-file -e origin/main:apps/api/billing/proration.go   MISSING
  -> Task 4 cites a file that is not on the base. Held back, question sent to you.

Batch 1 of 2 (cap is 3 concurrent). Tasks 1, 2 and 3 have disjoint file scopes:

delegate_task(tasks=[
  { goal: "Implement Task 1 from /repo/docs/plans/billing-refactor.md in /repo.
           After `pnpm typecheck && pnpm build` pass, commit and push. THEN run
           `pnpm test billing` and paste the tail.",
    context: "Repo: /repo, branch feat/billing. You own apps/api/billing/invoice/.
              Do NOT touch apps/web/ or services/db/ (siblings own them).
              Stage with `git add <paths>` only, never `git add -A`.
              Do not reformat regions you did not change.
              Commit messages go through `git commit -F <file>`." },
  { goal: "Implement Task 2 ...", context: "... You own services/db/ ..." },
  { goal: "Implement Task 3 ...", context: "... You own apps/web/billing/ ..." },
])

Status: 3 children running. Task 5 goes out in the next batch. Ending the turn,
results arrive as their own message.

After results: `git show --stat <sha>` checked against each ownership list and
`pnpm test billing` rerun in the parent before reporting success.
```

*Illustrative sample, not a recorded run.*
