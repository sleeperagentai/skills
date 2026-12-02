# performance-optimization

Works through a performance problem in a fixed order: measure a baseline, find the real bottleneck, fix that one thing, measure again and keep or revert, then add a guard against regression. Covers Core Web Vitals, bundle size, React re-renders, N+1 queries, indexes, connection pools and caching.

## Example prompts

- "`GET /api/tasks` takes about 1.8 s for users with a lot of tasks. Find out why and fix it."
- "LCP on our landing page is 4.6 s on mobile. Get it under 2.5 s."
- "The JS bundle grew by 300 KB after last sprint. Find what caused it and add a CI check so it does not happen again."

## Example output

```text
1. MEASURE   GET /api/tasks?owner=42   p50 1.82 s (20 requests, local, prod-sized data)
             query log: 1 x SELECT tasks, 200 x SELECT users WHERE id = ?

2. IDENTIFY  N+1 on task.owner in src/api/tasks.ts, plus:
             EXPLAIN ANALYZE SELECT id, title FROM tasks
               WHERE owner_id = 42 ORDER BY created_at DESC LIMIT 20;
             -> Seq Scan on tasks (rows=184000), Sort node above the scan

3. FIX       - const tasks = await db.tasks.findMany();
             - for (const task of tasks) task.owner = await db.users.findUnique(...)
             + const tasks = await db.tasks.findMany({
             +   include: { owner: true }, take: 20, orderBy: { createdAt: 'desc' },
             + });
             CREATE INDEX idx_tasks_owner_created ON tasks (owner_id, created_at DESC);

4. VERIFY    p50 1.82 s -> 46 ms. Queries per request 201 -> 2.
             Plan now: Index Scan using idx_tasks_owner_created, no Sort. Kept.

5. GUARD     Test asserting the endpoint issues at most 3 queries.
             Alert on p99 > 500 ms for this route.
```

*Illustrative sample, not a recorded run.*
