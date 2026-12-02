# ci-cd-and-automation

Sets up or changes CI/CD pipelines so every change passes lint, type check, tests, build and a security audit before merge, with staged deploys and a rollback path. Use it when a project has no pipeline, when adding a check or deployment step, or when CI is failing or slow.

## Example prompts

- "Set up GitHub Actions for this Node 22 and TypeScript API: lint, type check, unit tests, build and npm audit on every PR and on pushes to main."
- "Our CI takes 18 minutes. Look at `.github/workflows/ci.yml` and make it faster without dropping any checks."
- "Add an integration test job that runs Prisma migrations against Postgres 16, and a manual rollback workflow."

## Example output

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'
      - run: npm ci
      - name: Lint
        run: npm run lint
      - name: Type check
        run: npx tsc --noEmit
      - name: Test
        run: npm test -- --coverage
      - name: Build
        run: npm run build
      - name: Security audit
        run: npm audit --audit-level=high
```

```text
Still to do on your side: turn on branch protection for main (required
status check "quality", 1 approval, no force pushes). No secrets are needed
for this job. Verified locally: lint, tsc, tests and build all pass.
```

*Illustrative sample, not a recorded run.*
