# linear

Manages Linear issues, projects, teams and documents through the GraphQL API, using `curl` or the bundled `scripts/linear_api.py` helper and a personal API key. Use it to list or search issues, create and update them, change status, and comment.

## Example prompts

- "Show me the ENG team's issues that are In Progress in Linear, with assignee and priority."
- "Create a high-priority Linear issue in ENG titled 'SSO login fails for Okta users' with the stack trace below as the description."
- "Move ENG-482 to Done and add a comment saying the fix shipped in release 4.12."

## Example output

```
$ python3 scripts/linear_api.py list-issues --team ENG --status "In Progress" --limit 10
[
  {
    "identifier": "ENG-482",
    "title": "SSO login fails for Okta users",
    "state": {"name": "In Progress"},
    "priority": 1,
    "assignee": {"name": "Mei Tanaka"},
    "team": {"key": "ENG"},
    "updatedAt": "2026-12-01T16:42:10.311Z",
    "url": "https://linear.app/acme/issue/ENG-482/sso-login-fails-for-okta-users"
  },
  {
    "identifier": "ENG-469",
    "title": "Migrate billing webhooks to the new queue",
    "state": {"name": "In Progress"},
    "priority": 3,
    "assignee": null,
    "team": {"key": "ENG"},
    "updatedAt": "2026-11-28T09:05:47.902Z",
    "url": "https://linear.app/acme/issue/ENG-469/migrate-billing-webhooks-to-the-new-queue"
  }
]

ENG has 2 issues In Progress:
- ENG-482 SSO login fails for Okta users. Urgent, assigned to Mei Tanaka.
- ENG-469 Migrate billing webhooks to the new queue. Medium, unassigned.
```

*Illustrative sample, not a recorded run.*
