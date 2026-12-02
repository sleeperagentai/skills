# grill-me

A slash-command entry point for the `grilling` skill: an interview that sharpens a plan or design, one round of questions at a time. It only runs when you invoke it yourself; the agent does not trigger it on its own.

## Example prompts

- "/grill-me I plan to replace our REST API with tRPC across the web and mobile clients."
- "/grill-me Here is my design for per-tenant rate limiting in `docs/rate-limits.md`."
- "/grill-me We are about to pick SQLite over Postgres for the desktop sync engine."

## Example output

The skill hands over to `grilling`, which replies with a numbered round of questions, each with a recommended answer:

```text
❓ **Q1** - **Scope of the switch**: Should tRPC replace REST only for the first-party
web and mobile clients, keeping the public REST API for third-party integrations?

➡️ Yes: keep the public REST API. External consumers cannot use tRPC's typed client.

---

❓ **Q2** - **Migration order**: Should the web client move first, since it shares a
TypeScript workspace with the server, and mobile follow once the routers are stable?

➡️ Yes: web first, mobile second.

---

❓ **Q3** - **Coexistence**: Should both transports call the same service functions
during the migration, so no business logic is duplicated?

➡️ Yes: thin REST handlers and tRPC procedures over one service layer.
```

After you answer, it asks the next round, and continues until every open decision is settled.

*Illustrative sample, not a recorded run.*
