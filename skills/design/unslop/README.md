# unslop

Edits a piece of writing to remove the patterns that make it read as AI-generated: stock vocabulary, em dashes, forced groups of three, vague attributions, chatbot phrases, hedging and metaphor where a literal phrase exists. It keeps the meaning and the intended tone. It only runs when you ask for it by name.

## Example prompts

- "/unslop the intro paragraph of `docs/overview.md`."
- "/unslop this release note before I post it: <pasted text>"
- "/unslop the PR description and tell me which rules each change came from."

## Example output

```text
Before
  Our scheduler serves as a pivotal piece of the platform — it's not just a
  cron replacement, but a robust, flexible, and scalable foundation. Experts
  agree that it significantly improves reliability. In order to get started,
  it is important to note that jobs are validated at deploy time. I hope
  this helps!

After
  The scheduler runs jobs on a cron expression or when a condition you
  describe becomes true. In the March load test it retried 412 failed jobs
  and lost none. To start, define a job. The deploy step validates each job
  and fails if the schedule does not parse.

Changes
  8   "serves as" became a plain statement of what it does
  7   cut "pivotal", "robust"
  13  removed the em dash
  9   dropped "not just X, but Y"
  10  dropped the three-adjective list
  5   "Experts agree" replaced with the load test result
  30  "significantly improves" replaced with the measured numbers
  23  "In order to" became "To", cut "it is important to note that"
  29  "jobs are validated" became "the deploy step validates each job"
  20  removed "I hope this helps!"
```

*Illustrative sample, not a recorded run.*

The numbers are the rule ids from the skill, which stay stable so other skills can cite them.
