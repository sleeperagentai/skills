# kanban-orchestrator

Playbook for a Hermes orchestrator profile that routes work through the Kanban board instead of doing it itself. It covers discovering which profiles exist, splitting a request into lanes, creating cards with the right parent links, and recovering stuck workers.

## Example prompts

- "Investigate whether we should migrate from MySQL to Postgres: compare cost and performance, then give me a recommendation memo for the CTO. Route it through the board."
- "Fix the two release blockers in the billing service and also check which model variants our config supports. Split this across my profiles."
- "The card assigned to `docker-worker` has crashed three times. Get it moving again on a different profile."

## Example output

```text
Profiles found with `hermes profile list`: researcher, analyst, writer.

Proposed task graph (tell me if a lane should go to a different profile):

  T1 research: Postgres cost vs current         -> researcher
  T2 research: Postgres performance vs current  -> researcher   (parallel with T1)
  T3 synthesize migration recommendation        -> analyst      parents: T1, T2
  T4 draft decision memo                        -> writer       parents: T3

t1 = kanban_create(title="research: Postgres cost vs current",
                   assignee="researcher", body="Compare infrastructure, migration and ops costs over 3 years...")["task_id"]
t2 = kanban_create(title="research: Postgres performance vs current",
                   assignee="researcher", body="Compare latency and throughput at ~500GB, 10k QPS peak...")["task_id"]
t3 = kanban_create(title="synthesize migration recommendation",
                   assignee="analyst", body="Read T1 and T2. One page, explicit trade-offs, go/no-go.",
                   parents=[t1, t2])["task_id"]
t4 = kanban_create(title="draft decision memo",
                   assignee="writer", body="Turn the recommendation into a 2-page memo for the CTO.",
                   parents=[t3])["task_id"]

I've queued 4 tasks. The dispatcher will pick up T1 and T2 now. T3 starts when
both finish, T4 after T3. Follow along on the dashboard or with
`hermes kanban tail <id>`.
```

*Illustrative sample, not a recorded run.*
