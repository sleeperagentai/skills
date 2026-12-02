# using-agent-skills

The meta-skill for the engineering workflow skills: it maps a task to the skill that fits its development phase (define, plan, build, verify, review, ship) and sets the operating rules that apply across all of them, such as surfacing assumptions, pushing back, staying in scope and verifying. Reach for it at the start of a session or when you are unsure which skill applies.

## Example prompts

- "I need to add Stripe subscriptions to the app. Which skills should we use, and in what order?"
- "The checkout page throws a 500 on submit since yesterday's deploy. What's the right workflow for this?"
- "Start of session: we're picking up the half-finished notifications feature. Tell me how you'll approach it before you touch anything."

## Example output

```
This is a new feature with no spec, touching payments and auth, so several
skills apply in sequence:

1. spec-driven-development      Define what we're building and how we know it's done
2. planning-and-task-breakdown  Break the spec into small, verifiable tasks
3. source-driven-development    Check the Stripe and framework docs for our versions
4. incremental-implementation   Build slice by slice
   + api-and-interface-design   for the webhook and billing endpoints
5. test-driven-development      Failing test first for each slice
6. security-and-hardening       Webhook signature checks, payment data handling
7. code-review-and-quality      Review before merge
8. shipping-and-launch          Feature flag, staged rollout, rollback plan

ASSUMPTIONS I'M MAKING:
1. Stripe Billing with hosted Checkout, not a custom card form
2. One subscription per account, monthly and yearly plans
3. Existing session auth identifies the account being billed
→ Correct me now or I'll proceed with these.

One concern before we start: you mentioned storing card details in our own
database. That brings the app into PCI scope. Hosted Checkout avoids it.
Your call, but I'd recommend against storing them.

Starting with spec-driven-development.
```

*Illustrative sample, not a recorded run.*
