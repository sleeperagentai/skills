# openstudio-development

Working notes for the agentclip/openstudio monorepo (Go API and workers, Temporal, Postgres, Next.js web app, Remotion renderer). Load it before planning or changing anything there: it holds the standing rules, the known traps and pointers to per-topic references for migrations, provider adapters, the credit ledger, the audio pipeline and subagent dispatch.

## Example prompts

- "In the openstudio monorepo, add a migration for a `content.project_notes` table so each project can carry free-text notes per workspace."
- "Stage 2 returns 'We couldn't check this request right now' on every request on my local stack. Find out why moderation is failing closed."
- "Here is the PRD for social publishing through an aggregator. Review it against what already ships before we build anything."

## Example output

```text
Checked first: no project_notes table in services/db/migrations/*.sql.
`ls services/db/migrations/ | tail -1` -> next number is 00061.

services/db/migrations/00061_project_notes.sql

  -- +goose Up
  -- +goose StatementBegin
  CREATE TABLE content.project_notes (
    id           TEXT PRIMARY KEY,
    workspace_id TEXT NOT NULL REFERENCES platform.workspaces(id) ON DELETE CASCADE,
    project_id   TEXT NOT NULL REFERENCES content.projects(id) ON DELETE CASCADE,
    body         TEXT NOT NULL,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now()
  );
  CREATE INDEX project_notes_project_idx ON content.project_notes (project_id);
  GRANT SELECT, INSERT, UPDATE, DELETE ON content.project_notes
    TO openstudio, openstudio_app, openstudio_service;
  ALTER TABLE content.project_notes ENABLE ROW LEVEL SECURITY;
  ALTER TABLE content.project_notes OWNER TO openstudio;
  CREATE POLICY tenant_isolation ON content.project_notes FOR ALL TO openstudio_app
    USING (workspace_id = platform.current_workspace())
    WITH CHECK (workspace_id = platform.current_workspace());
  CREATE POLICY service_bypass ON content.project_notes
    FOR ALL TO openstudio_service USING (TRUE) WITH CHECK (TRUE);
  -- +goose StatementEnd

Verified: goose up / down / up all OK. Queried as the app role, not the superuser:
  psql "postgres://openstudio@localhost:5432/openstudio?sslmode=disable" \
    -c 'SELECT 1 FROM content.project_notes LIMIT 1'    -> (0 rows), no permission error
Store code goes in services/db only. Not committed yet: commit runs as its own step.
```

*Illustrative sample, not a recorded run.*
