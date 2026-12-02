# kanban-worker

Reference for an agent that the Hermes Kanban dispatcher has spawned as a worker on a card. It covers workspace kinds, good handoff summaries and metadata, when to block for review instead of completing, useful heartbeats, and how to read a retry.

## Example prompts

- "You were dispatched on a card to add a rate limiter to the API. The code is done and 14 tests pass. Hand it off properly for human review."
- "This card shows two earlier runs with `outcome: timed_out`. Work out what went wrong before you start again."
- "You need a decision on whether to key the rate limit on IP or user_id. Block the card so a human can answer quickly."

## Example output

```python
import json

# Structured details go in a comment, because kanban_block only carries the reason.
kanban_comment(
    body="review-required handoff:\n" + json.dumps({
        "changed_files": ["rate_limiter.py", "tests/test_rate_limiter.py"],
        "tests_run": 14,
        "tests_passed": 14,
        "diff_path": "/srv/worktrees/api-rate-limiter",
        "decisions": ["user_id primary, IP fallback for unauthenticated requests"],
    }, indent=2),
)

# Code changes are not done until a human has looked: block, do not complete.
kanban_block(
    reason="review-required: rate limiter shipped, 14/14 tests pass. "
           "Needs eyes on the user_id/IP fallback choice before merging",
)
```

```text
Card is now blocked with a review-required reason, so it shows on the dashboard
as needing review. After approval, `hermes kanban unblock <id>` respawns the
worker with the comment thread for any follow-ups.
```

*Illustrative sample, not a recorded run.*
