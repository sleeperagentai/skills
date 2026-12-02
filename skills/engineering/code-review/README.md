# code-review

Reviews the diff between `HEAD` and a fixed point (a commit, branch or tag) on two separate axes: Standards (does it follow the repo's documented conventions, plus a baseline of Fowler code smells) and Spec (does it implement what the issue asked for). Each axis runs in its own sub-agent and the two reports are shown side by side, never merged.

## Example prompts

- "Review this branch since main. The spec is issue #142."
- "Review everything since `v2.3.0` against `docs/specs/export-csv.md`."
- "Review my last 5 commits (`HEAD~5`). There is no spec, just check them against CONTRIBUTING.md."

## Example output

```markdown
Fixed point: main (git diff main...HEAD, 6 commits). Spec: issue #142.
Standards sources: CONTRIBUTING.md, docs/CODING_STANDARDS.md

## Standards

- **Hard violation**, `src/export/csv.ts:48`: raw `throw new Error(...)`.
  CODING_STANDARDS.md, "Errors": "Throw `AppError` subclasses only."
- **Judgement call, possible Data Clumps**, `src/export/csv.ts`, `src/export/xlsx.ts`:
  `(userId, from, to, tz)` travel together through four functions.
  Bundle them into one `ExportRange` type.
- **Judgement call, possible Speculative Generality**, `src/export/registry.ts`:
  a plugin registry with a single exporter. Inline until a second one exists.

## Spec

- **Missing**: "Exports over 10,000 rows are emailed as a link." No size check in the diff.
- **Scope creep**: the diff adds an XLSX exporter. The issue asks for CSV only.
- **Looks wrong**: "Dates use the account time zone." `formatRow` uses the server time zone.

Summary: Standards 3 findings (worst: raw Error in csv.ts). Spec 3 findings
(worst: large exports are never emailed).
```

*Illustrative sample, not a recorded run.*
