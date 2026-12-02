# git-workflow-and-versioning

Git discipline for everyday work: small atomic commits with typed messages, short-lived branches, worktrees for parallel agents, pre-commit checks, and releases with semantic versions, tags and a human-readable changelog. Use it whenever you commit, branch, open a PR or cut a release.

## Example prompts

- "My working tree has the new phone validation, a refactor of `validation.ts` and a prettier run all mixed together. Split it into clean commits."
- "We added CSV import and removed the `GET /v1/tasks/all` endpoint. What version should this release be, and write the changelog entry."
- "Set up two worktrees so one agent can work on `feature/task-creation` while another does `fix/duplicate-tasks`."

## Example output

```text
$ git diff --staged | grep -i "password\|secret\|api_key\|token"     (no matches)
$ npm test && npm run lint && npx tsc --noEmit                        ok

$ git log --oneline
c41d2e7 feat: add phone number validation to registration
9b0a6f3 refactor: extract validation logic to shared utility
3e7718a chore: apply prettier to src/routes

CHANGES MADE:
- src/lib/validation.ts: extracted shared validators (refactor, no behavior change)
- src/routes/register.ts: added phone validation using the shared utility
- src/routes/*.ts: formatting only, in its own commit

THINGS I DIDN'T TOUCH (intentionally):
- src/routes/auth.ts: has a similar validation gap, out of scope

POTENTIAL CONCERNS:
- The phone schema rejects numbers without a country code. Confirm this is desired.
```

*Illustrative sample, not a recorded run.*
