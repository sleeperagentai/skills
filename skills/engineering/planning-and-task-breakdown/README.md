# planning-and-task-breakdown

Turns a spec or clear requirements into an ordered list of small tasks, each with acceptance criteria, verification steps and dependencies, sliced vertically with checkpoints between phases. It writes `tasks/plan.md` and `tasks/todo.md` (or items in your issue tracker) and no code.

## Example prompts

- "Break `docs/specs/team-invites.md` down into tasks I can hand to separate agent sessions."
- "Adding search with filters and pagination feels too big to start. Plan it out and tell me what can run in parallel."
- "Revise `tasks/plan.md`: we dropped SSO from scope, so reorder what is left."

## Example output

```markdown
<!-- tasks/todo.md -->
## Task 1: Owner can invite a teammate by email

**Description:** Adds the `invites` table, `POST /api/invites` and the invite
form on the team settings page, so one invite can be created end to end.

**Acceptance criteria:**
- [ ] Submitting a valid email creates a pending invite and shows it in the list
- [ ] Inviting an existing member returns a 409 with a readable message

**Verification:**
- [ ] Tests pass: `npm test -- invites`
- [ ] Build succeeds: `npm run build`
- [ ] Manual check: create an invite from /settings/team

**Dependencies:** None

**Files likely touched:**
- `db/migrations/0042_invites.sql`
- `src/api/invites.ts`
- `src/pages/settings/TeamInvites.tsx`

**Estimated scope:** Medium: 3-5 files

## Checkpoint: After Tasks 1-3
- [ ] All tests pass
- [ ] Invite, accept and revoke work end to end
- [ ] Review with human before proceeding
```

*Illustrative sample, not a recorded run.*
