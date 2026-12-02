# incremental-implementation

Builds a feature in thin vertical slices: implement one small piece, test it, verify it, commit, then move on. Use it for any change that touches more than one file, or when a task feels too big to land in one step.

## Example prompts

- "Implement task sharing from `docs/plan.md`. Go one slice at a time and keep the build green between slices."
- "Add real-time task updates over WebSockets. Start with the riskiest part and prove it works before building the rest."
- "Ship the new billing page in small merges behind a feature flag so main stays deployable."

## Example output

```text
Slicing task sharing into 4 vertical slices, all behind FEATURE_TASK_SHARING (default off):

  Slice 1: share a task with one user (table + POST /tasks/:id/shares + minimal UI)
  Slice 2: list who a task is shared with
  Slice 3: revoke a share
  Slice 4: "Shared with me" view

Slice 1
  Implement  migration 0042_task_shares (with rollback), shareTask(), POST route, Share button
  Test       $ npm test          218 passed (4 new)
  Verify     $ npm run build     ok
             $ npx tsc --noEmit  ok
             Manual: shared a task with a second user, row created, flag off hides the button
  Commit     feat: share a task with another user (behind FEATURE_TASK_SHARING)

NOTICED BUT NOT TOUCHING:
- src/utils/format.ts has an unused import (unrelated to this task)
- The auth middleware could use better error messages (separate task)
→ Want me to create tasks for these?

Slice 1 is done and independently revertable. Moving to Slice 2.
```

*Illustrative sample, not a recorded run.*
