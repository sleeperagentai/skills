# shipping-and-launch

Prepares a production launch: a pre-launch checklist (code quality, security, performance, accessibility, infrastructure, docs), a feature-flagged staged rollout with advance, hold and roll back thresholds, monitoring, an error budget gate and a written rollback plan. Reach for it before deploying anything that reaches users.

## Example prompts

- "We want to ship task sharing to production next week. What has to be in place first, and how should we roll it out?"
- "Write a rollback plan for the `orders` table migration and the new checkout service going out on Tuesday."
- "The canary for the new search endpoint is at 5%: error rate is 30% above baseline and P95 is up 15%. Advance, hold or roll back?"

## Example output

```
PRE-LAUNCH: task sharing

Code quality     [x] tests, build, lint pass   [ ] 2 TODOs left in ShareDialog.tsx
Security         [x] npm audit clean           [ ] no rate limit on POST /shares
Performance      [x] no N+1 on /tasks/:id      [x] bundle within budget
Accessibility    [ ] focus not trapped in the share modal
Infrastructure   [x] migration ready           [x] health check responds
Documentation    [ ] changelog not updated
→ 4 items open. Not ready to deploy until these are green.

ROLLOUT (flag: taskSharing, owner: you, expires 2 weeks after 100%)
1. Deploy to staging, full suite, manual smoke test
2. Deploy to production with flag OFF, check health and error monitoring
3. Enable for team, 24 h monitoring window
4. Canary 5%, 24-48 h, compare against baseline
5. 25% → 50% → 100%, same checks at each step
6. Monitor 1 week, then remove the flag and the dead code path

Advance: error rate within 10% of baseline, P95 within 20%, no new JS error types
Hold:    error rate 10-100% above baseline, or P95 20-50% above
Roll back: error rate > 2x baseline, P95 > 50% above, or any data integrity issue

ROLLBACK PLAN
1. Disable taskSharing flag (< 1 minute)
2. Verify: health check, error monitoring
3. Notify the team
Database: shares table is additive, rows are preserved on rollback
```

*Illustrative sample, not a recorded run.*
