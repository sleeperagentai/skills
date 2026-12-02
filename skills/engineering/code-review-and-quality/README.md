# code-review-and-quality

Reviews a change on five axes (correctness, readability, architecture, security, performance), labels each finding by severity and ends with an approve or request-changes verdict. Use it before merging any change, whether a person, another agent or you wrote it, including dependency upgrades.

## Example prompts

- "Review the password reset change in `src/auth/reset.ts` and its tests before I merge it."
- "Another agent wrote this 900 line PR for the reporting module. Review it and tell me what must change."
- "Review this Dependabot PR that bumps prisma from 5 to 6. Is it safe to merge?"

## Example output

```markdown
## Review: Add password reset flow

Context: implements the reset section of the auth spec. Tests reviewed first:
happy path and expired token are covered, reuse of a token is not.

**Critical:** `src/auth/reset.ts:31` compares the token with `===` on the raw
value and never marks it used. A token works any number of times until expiry.
Store a hash, compare in constant time, delete on first use. Add a test.

`src/auth/reset.ts:52` returns 404 for unknown emails and 200 for known ones.
That lets anyone enumerate accounts. Return the same 200 for both.

`src/auth/reset.ts:60-95` adds a fourth copy of the "load user, check locked,
check verified" chain. Reuse `requireActiveUser()` from `src/auth/guards.ts`.

**Consider:** `sendResetEmail` is awaited inside the handler, about 300ms per
request. Queue it if the mailer has a job runner.

**Nit:** `data` on line 44 could be `resetRequest`.

DEAD CODE IDENTIFIED:
- legacyResetUrl() in src/auth/urls.ts, no remaining references
→ Safe to remove?

### Verdict
- [x] **Request changes**: 1 Critical and 2 required items to address
```

*Illustrative sample, not a recorded run.*
