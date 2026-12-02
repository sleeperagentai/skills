# grilling

Interviews you about a plan, decision or idea until nothing is left assumed. It asks every question that can be answered now in one numbered round, each with a recommended answer, waits for your replies, then asks the next round. Facts it can look up in the repo it finds itself.

## Example prompts

- "Grill me on my plan to move our background jobs from cron to a Postgres-backed queue."
- "I want to add team workspaces to the app. Stress-test the design before I write a spec."
- "Grill me about whether we should split the monolith's billing module into its own service."

## Example output

```text
Round 1. I have a sub-agent checking how many cron jobs exist and how long they run;
questions that depend on that wait for round 2.

❓ **Q1** - **Delivery guarantee**: Should jobs be at-least-once, with every handler
written to be idempotent? The alternative is exactly-once, which needs a transactional
outbox for each job type.

➡️ Yes: at-least-once with idempotent handlers. It is simpler and fits a Postgres queue.

---

❓ **Q2** - **Queue location**: Should the queue table live in the main application
database, so enqueueing can share a transaction with the business write?

➡️ Yes: same database. A job is then never enqueued for a write that rolled back.

---

❓ **Q3** - **Cutover**: Should we move one job type at a time, leaving the rest on
cron until each is proven?

➡️ Yes: migrate job by job, starting with the lowest-risk one.

Answer these and I will ask the next round. I will not act on anything until you
confirm we have a shared understanding.
```

*Illustrative sample, not a recorded run.*
