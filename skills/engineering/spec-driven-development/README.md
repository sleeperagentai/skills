# spec-driven-development

Writes a specification before any code, through a gated workflow: Specify, Plan, Tasks, Implement, with your review between each phase. Reach for it when starting a project or feature, when requirements are vague, or when one request bundles several capabilities that need splitting into a capability map first.

## Example prompts

- "I want to add CSV export to the reports page. Write the spec before touching any code."
- "Make the dashboard faster. Turn that into a spec with success criteria I can actually test."
- "We need accounts, billing, notifications and usage reporting for the new SaaS. Break it into modules before you spec anything."

## Example output

```
ASSUMPTIONS I'M MAKING:
1. Export covers the rows currently filtered on screen, not the full dataset
2. Generation is server-side (existing Express API), streamed, no background job
3. Only users who can view a report can export it
→ Correct me now or I'll proceed with these.

# Spec: Report CSV Export

## Objective
Analysts can download the current report view as CSV to work on it in a spreadsheet.

## Tech Stack
Next.js 15, Express 5, PostgreSQL 16 (Prisma)

## Commands
Build: npm run build    Test: npm test -- --coverage    Lint: npm run lint --fix

## Testing Strategy
Unit tests for the row serialiser, integration test for GET /reports/:id/export

## Boundaries
- Always: validate filter params, run tests before commits
- Ask first: schema changes, new dependencies
- Never: include columns the user cannot see on screen

## Success Criteria
- Export of 50,000 rows starts downloading in < 2s
- File opens in Excel and Google Sheets with correct UTF-8 and quoting

## Open Questions
- Should the export respect the user's locale for dates and decimals?
```

*Illustrative sample, not a recorded run.*
