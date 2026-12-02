# doubt-driven-development

Before a non-trivial decision stands, the agent states it as a claim, hands only the artifact and its contract to a fresh-context reviewer told to find faults, then classifies each finding and fixes what is real. Use it when correctness matters more than speed: auth, migrations, concurrency, irreversible operations.

## Example prompts

- "Before you commit the new session cache in `src/cache/session.ts`, doubt it. I need to be sure it is thread-safe under concurrent reads."
- "Stress-test this plan to backfill 40 million `orders` rows before we run it in production."
- "You said the webhook handler is idempotent. Cross-examine that claim before we rely on it."

## Example output

```text
CLAIM: "SessionCache.get/set is thread-safe under the read-heavy workload in the spec."
WHY THIS MATTERS: a race here corrupts user sessions and is hard to catch in QA.

EXTRACT: diff of SessionCache (62 lines) + contract (concurrent get/set, 5 min TTL,
         no stale read after invalidate). My reasoning is stripped out.

DOUBT (cycle 1): fresh-context reviewer, adversarial prompt, ARTIFACT + CONTRACT only.
  F1  get() checks expiry then reads the entry in two steps; evict() can run between them.
  F2  invalidate() removes the key but an in-flight refresh() writes it back afterwards.
  F3  Map is not safe across worker threads.

Single-model review complete. Want a cross-model second opinion?
Options: Gemini CLI, Codex CLI, manual external review, or skip.
> skip
Proceeding with single-model findings only.

RECONCILE:
  F1  Valid + actionable   read the entry once, check expiry on the local copy
  F2  Valid + actionable   add a generation counter, refresh() drops stale writes
  F3  Noise                the cache is per-process by design; added to the contract

DOUBT (cycle 2): one finding, naming only. Trivial.
STOP: stop condition met after 2 cycles. Ready to commit.
```

*Illustrative sample, not a recorded run.*
