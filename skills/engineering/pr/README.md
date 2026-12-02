# pr

A template for pull request bodies with three sections: a Summary shown as a small diagram, tree or diff sketch, Evidence with a before and after, and Merge Danger stating whether the change is a one-way or two-way door and its blast radius. Use it whenever the agent writes a PR description.

## Example prompts

- "Write the PR body for this branch. It adds a cache check to the save handler."
- "Open a PR for the transport refactor and show the file layout change in the description."
- "Rewrite the description of PR #212 so a reviewer can see the risk at a glance."

## Example output

````markdown
## Summary

Saving unchanged content now returns the cached result instead of writing again.

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

## Evidence

- **Before:** `save twice with same content` fails, expected 1 write, got 2
  **After:** `save twice with same content` passes, 1 write (48/48 in `save.test.ts`)

## Merge Danger

**Door:** two-way

Reverting restores the old write path. No data or schema changes.

**Blast Radius:** autosave

Editors that rely on a write per save to refresh `updatedAt` will no longer see it change.
````

*Illustrative sample, not a recorded run.*
