# documentation-and-adrs

Writes documentation that records why a decision was made: architecture decision records (ADRs), API docs, READMEs, changelog entries and comments on known gotchas. Use it when you make a choice that would be expensive to reverse, or change a public API.

## Example prompts

- "We just decided to use PostgreSQL with Prisma instead of MongoDB for the task app. Write the ADR."
- "Document the `createTask` function in `src/api/tasks.ts`: parameters, return value, errors and an example."
- "Add a changelog entry for the task sharing feature we shipped in 1.2.0."

## Example output

The skill first checks for an existing ADR convention in the repo (directory, numbering, headings) and matches it. With none found, it writes `docs/decisions/ADR-001-use-postgresql.md`:

```markdown
# ADR-001: Use PostgreSQL for primary database

## Status
Accepted

## Date
2026-03-04

## Context
We need a primary database for the task management app. Requirements:
- Relational data (users, tasks, teams)
- ACID transactions for task state changes
- Full-text search on task content
- Managed hosting, since the team has little ops capacity

## Decision
Use PostgreSQL with Prisma ORM.

## Alternatives Considered

### MongoDB
- Pros: flexible schema, easy to start with
- Cons: our data is relational, relationships would be managed by hand
- Rejected: leads to complex joins or duplicated data

### SQLite
- Pros: zero configuration, fast reads
- Cons: limited concurrent writes, no managed production hosting
- Rejected: not suitable for a multi-user web app

## Consequences
- Type-safe access and migrations through Prisma
- PostgreSQL full-text search replaces a separate search service
- Hosting on a managed service (Supabase, Neon or RDS)
```

*Illustrative sample, not a recorded run.*
