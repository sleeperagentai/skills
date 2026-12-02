# deprecation-and-migration

Guides the removal of old systems, APIs and features, and the safe move of their users to a replacement. It also covers zero-downtime database schema changes with the expand/contract pattern.

## Example prompts

- "Rename the `name` column on `users` to `full_name` in production without downtime. Plan the deploys."
- "We want to retire the v1 `/tasks/all` endpoint now that the paginated one exists. Write the deprecation notice and a migration plan for the three internal consumers."
- "Nobody owns the `legacy-mailer` package but four services still import it. Should we keep it or sunset it?"

## Example output

```text
Plan: rename users.name -> users.full_name (expand/contract, 5 deploys)

Never rename in place: during a rollout old and new code run together,
and one of them would query a column that does not exist.

1. Expand       Add full_name as a nullable column. Old code ignores it.
                down: drop full_name (tested before merge)
2. Dual-write   App writes both name and full_name on every insert/update.
3. Backfill     Copy name -> full_name for existing rows in batches of 5,000,
                throttled, off the hot path. No single table-wide UPDATE.
4. Switch reads App reads full_name, still writes both. Deploy and let it bake.
                If it misbehaves, roll the code back; full_name stays populated.
5. Contract     Stop writing name. Then, in a separate later deploy, drop the column.

Checks before step 5:
- [ ] No code references users.name (grep + query logs)
- [ ] Every migration has a tested down path
- [ ] Old and new code are both valid against the schema at each step

Optional: put the read switch in step 4 behind a feature flag if the cutover is risky.
```

*Illustrative sample, not a recorded run.*
