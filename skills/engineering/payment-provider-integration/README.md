# payment-provider-integration

A fixed layout for wiring Stripe or Paddle into a backend: a provider-neutral adapter interface, hosted checkout and portal only, webhooks that are safe against provider retries, and plan or credit changes that cannot be applied twice. It ships as three sequential PRs, and starts by locking prices and credit amounts with you before any migration is written.

## Example prompts

- "Add Stripe subscriptions to our Go API: three paid plans, monthly and yearly, with credits granted each period."
- "Our `invoice.paid` webhook granted credits twice when Stripe retried. Make the grant replay-safe."
- "Review `services/billing/` before we add Paddle as a second provider. What leaks Stripe details outside the adapter?"

## Example output

```text
Before I write migrations I need the catalog locked. These numbers end up in
CHECK constraints, env vars and UI copy:

1. Paid tiers and monthly price in whole dollars? (Lite / Creator / Pro)
2. Yearly discount per tier, rounded up to the whole dollar?
3. Credits per period per tier? (yearly = x12 on the single annual invoice)
4. Trial? Default: none.
5. Top-up packs: how many, credits and price each? Default: never expire.

Then three PRs, each merged before the next starts:

PR1  Scaffolding + webhook verify (no money moves)
     services/billing/          Provider interface, catalog, event constants
     services/billing/stripe/   the only code that knows about Stripe
     tables: billing_customers, billing_subscriptions, billing_events
             (all carry `provider`, events keyed on provider + provider_event_id)
     POST /webhooks/billing/{provider}   HMAC-SHA256, skew <= 5 min
     GET  /billing/plan                  BILLING_ENABLED=false by default
PR2  Checkout + Portal + plan flip + subscription credits
     plan flips on subscription.updated only when status is active or trialing
     invoice.paid -> GrantIdempotent(provider_event_id)
PR3  One-time packs + invoice download
```

*Illustrative sample, not a recorded run.*
