# github-code-review

Reviews code changes, either the local diff before you push or an open pull request on GitHub, against a checklist covering correctness, security, quality, tests, performance and docs. Findings come back grouped by severity, and for a PR they can be posted as inline comments and a formal review through `gh` or the REST API.

## Example prompts

- "Review my branch against main before I push. I touched the login flow in src/auth/ and want to know if anything is unsafe."
- "Review PR #123 in this repo, run the tests locally, and post inline comments plus a summary. Request changes if anything is blocking."
- "Look at https://github.com/acme/billing-api/pull/87 and tell me whether it is safe to approve. Do not post anything yet."

## Example output

```text
$ git diff main...HEAD --stat
 src/auth/login.py     | 41 ++++++++++++++++++++++++---------
 src/models/user.py    | 12 ++++++++--
 tests/test_auth.py    | 28 ++++++++++++++++++++++
 3 files changed, 68 insertions(+), 13 deletions(-)

## Code Review Summary

### Critical
- **src/auth/login.py:45** - SQL injection: `username` is formatted
  directly into the query string.
  Suggestion: use a parameterized query.

### Warnings
- **src/models/user.py:23** - Password stored in plaintext. Use bcrypt or argon2.
- **src/auth/login.py:62** - Leftover `print(token)` debug statement leaks
  session tokens to the log.

### Suggestions
- **tests/test_auth.py** - Missing edge case: expired token test.

### Looks Good
- Redirect handling now validates the `?next=` target
- Good test coverage for the happy path

One critical issue found. Want me to fix it before you push?
```

*Illustrative sample, not a recorded run.*
