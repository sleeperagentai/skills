# ci-pipeline-remediation

Gets a red CI pipeline on an existing repo back to green without a giant auto-format PR. It classifies each failure (infra gap, rule backlog, real bug, vendored noise), ignores build output, fixes the few real bugs, demotes the style backlog to warnings, and renames jobs so their labels say what they verify.

## Example prompts

- "CI on main has been red for the last six runs in our pnpm monorepo. The `Node` job fails on `biome check` with thousands of errors. Get it green without reformatting the whole codebase."
- "The Go job passes on my laptop but fails in GitHub Actions with `ERR_MODULE_NOT_FOUND: typescript`. Find out why and fix the workflow."
- "Our redocly lint step fails on 300 `operation-summary` errors in `api/openapi.yaml`. Fix what is actually broken and defer the rest."

## Example output

```text
$ gh run list --branch main --workflow ci.yml --limit 5
  5 of 5 runs failed. Red job: "Node"

$ pnpm exec biome check --max-diagnostics=10000 . 2>&1 | grep -oE '^\./[^:]+' | sort | uniq -c | sort -rn | head -3
  4127 ./apps/web/storybook-static
   211 ./apps/web/src
    38 ./packages/ui/src

Classification
- Vendored/compiled noise: 4127 hits in storybook-static/ (gitignored, but biome still walks it)
- Real bugs: 2 (suspicious/noFallthroughSwitchClause, suspicious/noUnsafeOptionalChaining)
- Rule backlog: 247 style and a11y hits (useTemplate, noNonNullAssertion, noSvgWithoutTitle)

Changes
A. biome.json: added **/storybook-static/**, **/.next/**, **/dist/** to files.ignore
B. apps/web/src/lib/router.ts: added the missing return in the switch
   apps/web/src/hooks/useSession.ts: guarded the unsafe optional chain
C. biome.json: demoted style/useTemplate, style/noNonNullAssertion and
   a11y/noSvgWithoutTitle to "warn", with a comment naming the cleanup PR

$ pnpm exec biome check --diagnostic-level=error .
  Checked 412 files. No errors.

Also renamed the job: "Node" -> "Web · typecheck + build + biome".
I did not run `biome check --write`: it would have reformatted about 400 files.
```

*Illustrative sample, not a recorded run.*
