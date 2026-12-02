# plan

Plan mode for the Hermes agent: it inspects the repo read-only, writes a concrete markdown plan to `.hermes/plans/`, and changes nothing else. Reach for it when you want to review the approach before any code is written.

## Example prompts

- "/plan add rate limiting to the public API in `server/routes/`"
- "Don't implement anything yet. Write me a plan for migrating the job queue from Redis to Postgres."
- "/plan" (after discussing a bug, it plans the fix from the conversation so far)

## Example output

```markdown
<!-- .hermes/plans/2026-03-14_101502-api-rate-limiting.md -->
# Plan: rate limiting for the public API

## Goal
Limit unauthenticated clients to 60 requests/min per IP on `/api/v1/*`.

## Current context / assumptions
- Express app, routes in `server/routes/`, Redis already used for sessions.
- No existing limiter. Requests arrive behind one proxy.

## Step-by-step plan
1. Add `server/middleware/rateLimit.ts` (sliding window in Redis).
2. Mount it in `server/routes/index.ts` before the v1 router.
3. Return 429 with a `Retry-After` header.

## Files likely to change
- `server/middleware/rateLimit.ts` (new), `server/routes/index.ts`, `server/config.ts`

## Tests / validation
- `npm test -- rateLimit`: 61st request in a minute gets 429.

## Risks, tradeoffs, and open questions
- Should authenticated users get a higher limit?
```

The chat reply is then one or two lines: what was planned and the saved path.

*Illustrative sample, not a recorded run.*
