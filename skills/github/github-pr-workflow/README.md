# github-pr-workflow

Runs the pull request lifecycle end to end: create a branch, commit with Conventional Commits messages, push, open the PR, watch CI, fix failures and merge. Every step has a `gh` form and a `git` plus `curl` fallback, and it covers the pitfalls of merging stacked PRs.

## Example prompts

- "Fix the login redirect bug in src/auth/login.py on a new branch, open a PR that closes #42, and wait for CI."
- "CI is red on my PR. Read the failed logs, fix the problem, push, and repeat until it is green."
- "I have three stacked PRs (#51, #52, #53). Merge them into main without the later ones getting auto-closed."

## Example output

```text
$ git checkout main && git pull origin main
$ git checkout -b fix/login-redirect-bug
  (edits src/auth/login.py, tests/test_login.py)
$ git add src/auth/login.py tests/test_login.py
$ git commit -m "fix: correct redirect URL after login

Preserves the ?next= parameter instead of always redirecting to /dashboard."
$ git push -u origin HEAD
$ gh pr create \
    --title "fix: correct redirect URL after login" \
    --body "## Bug Description
Users always landed on /dashboard after login.

Fixes #42

## Fix
- Read and validate ?next= before redirecting

## Test Plan
- [x] Added regression test for this bug
- [x] Existing tests still pass"
https://github.com/acme/webapp/pull/57

$ gh pr checks --watch
test    pass    1m12s
lint    pass    18s

PR #57 is open and CI is green. Say the word and I will squash-merge it
with: gh pr merge --squash --delete-branch
```

*Illustrative sample, not a recorded run.*
