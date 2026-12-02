# github-issues

Creates, searches, labels, assigns, comments on and closes GitHub issues, using `gh` when it is available and `curl` against the REST API when it is not. Use it to file a well-structured bug report or feature request, or to triage a backlog.

## Example prompts

- "File a bug in this repo: after login, users always land on /dashboard instead of the page in ?next=. Label it bug and backend and assign it to me."
- "Triage everything labelled needs-triage: read each issue, set a priority label, and assign the obvious owners."
- "Close all open issues labelled wontfix as not planned."

## Example output

```text
$ gh issue create \
    --title "Login redirect ignores ?next= parameter" \
    --body "## Bug Description
After logging in, users always land on /dashboard.

## Steps to Reproduce
1. Navigate to /settings while logged out
2. Get redirected to /login?next=/settings
3. Log in

## Expected Behavior
Redirect to /settings, respecting the ?next= query parameter.

## Actual Behavior
Redirected to /dashboard.

## Environment
- OS: any
- Version: main @ 4f2c1ab" \
    --label "bug,backend" \
    --assignee @me

https://github.com/acme/webapp/issues/42

Created issue #42 "Login redirect ignores ?next= parameter", labelled
bug and backend, assigned to you. To start work on it:
gh issue develop 42 --checkout
```

*Illustrative sample, not a recorded run.*
