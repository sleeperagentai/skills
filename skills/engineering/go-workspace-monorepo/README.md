# go-workspace-monorepo

Rules for adding imports between modules in a Go monorepo where each service has its own `go.mod`. It prevents the usual failure where `go mod tidy` tries to fetch an intra-repo module from a private host instead of using the local checkout.

## Example prompts

- "Import `github.com/acme/platform/services/webhooks` into `apps/api` and get `go mod tidy` to pass."
- "`go mod tidy` in `apps/api` fails with `fatal: could not read Username for 'https://github.com'`. Fix it."
- "Run the tests for every module listed in `go.work`. `go test ./...` from the repo root errors out."

## Example output

```text
Added the import in apps/api/internal/server/routes.go:
  import "github.com/acme/platform/services/webhooks"

Checked the existing replace lines in apps/api/go.mod. This module carries its own
replace block, so go.work alone is not enough. Appended, before running tidy:

  replace github.com/acme/platform/services/webhooks => ../../services/webhooks

(The path is relative to apps/api/go.mod, not the repo root.)

$ cd apps/api && go mod tidy
go: found github.com/acme/platform/services/webhooks in
    github.com/acme/platform/services/webhooks v0.0.0-00010101000000-000000000000

The v0.0.0-0001... version confirms it resolved to the local checkout.

$ go build ./...
(ok)

Only apps/api was tidied. I did not run go mod tidy on modules I did not change.
```

*Illustrative sample, not a recorded run.*
