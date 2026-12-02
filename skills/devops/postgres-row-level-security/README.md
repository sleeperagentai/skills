# postgres-row-level-security

Rules for Postgres schemas that use row-level security for tenant isolation: table ownership, `FORCE ROW LEVEL SECURITY`, policy roles, session variables on pooled connections, and CI guards. Reach for it when writing or reviewing a migration in an RLS schema, or when the app gets `permission denied` (42501) on a query that works as superuser.

## Example prompts

- "Write a goose migration that adds a `content.comments` table with a `workspace_id` column. The other tables in `content` use RLS with the `app_rw` role."
- "Inserts into `billing.invoices` fail from the app with SQLSTATE 42501, but the same query works in psql as postgres. Find the cause."
- "Audit whether our RLS policies actually enforce anything. The Go service connects with pgx as the table owner."

## Example output

```sql
-- +goose Up
CREATE TABLE content.comments (
    id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id uuid NOT NULL,
    body         text NOT NULL,
    created_at   timestamptz NOT NULL DEFAULT now()
);

ALTER TABLE content.comments ENABLE ROW LEVEL SECURITY;
ALTER TABLE content.comments FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON content.comments
    FOR ALL TO app_rw
    USING (workspace_id = platform.current_workspace())
    WITH CHECK (workspace_id = platform.current_workspace());

CREATE POLICY service_bypass ON content.comments
    FOR ALL TO app_service USING (TRUE) WITH CHECK (TRUE);

-- Last statement: a migration run by a superuser would otherwise leave the
-- table owned by that role, and the app would fail with 42501.
ALTER TABLE content.comments OWNER TO app_rw;

-- Verify after applying: every table should show the same owner and flags.
-- SELECT c.relname, r.rolname AS owner, c.relrowsecurity, c.relforcerowsecurity
-- FROM pg_class c JOIN pg_roles r ON r.oid = c.relowner
-- JOIN pg_namespace n ON n.oid = c.relnamespace
-- WHERE n.nspname = 'content' ORDER BY relname;
```

*Illustrative sample, not a recorded run.*
