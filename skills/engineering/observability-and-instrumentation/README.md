# observability-and-instrumentation

Adds logging, metrics, tracing and alerting to code so that production behaviour can be diagnosed from the outside. Reach for it when shipping a feature that will run in production, or after an incident where nobody could tell what happened from the data available.

## Example prompts

- "Instrument the payment retry path in `src/checkout/retry.ts` so on-call can tell why payments fail and whether the provider is slow."
- "Last night's incident on `/api/tasks` took two hours to diagnose. Review the handler's logging and tell me what telemetry is missing."
- "Write alert rules and a short runbook for the export queue. Page only on things users feel."

## Example output

```text
FEATURE: checkout payment retry
QUESTIONS ON-CALL WILL ASK:
1. What fraction of payments succeed on first attempt vs after retry?
2. When a payment fails permanently, why?
3. Is the payment provider slower than usual?

SIGNALS
- Log (why):     payment_failed, level warn on a handled retry, error when final
                 fields: requestId, paymentId, provider, errorCode, attempt
- Metric (that): payment_attempts_total{provider, outcome}
                 provider_call_duration_seconds{provider, status_class} histogram
- Trace (where): manual span chargeProvider inside the auto-instrumented request

// src/checkout/retry.ts
req.log.warn({
  event: 'payment_failed',
  paymentId: id,
  provider: 'stripe',
  errorCode: err.code,
  attempt: n,
}, 'payment failed');

ALERT (page): permanent failure rate > 1% for 5 min -> docs/runbooks/payment-failure-rate.md
NOT labels:   user_id, paymentId, error message text (unbounded cardinality)
VERIFIED:     forced a provider timeout in staging, found the event by requestId
```

*Illustrative sample, not a recorded run.*
