# context-engineering

Sets up and manages what a coding agent sees: a rules file such as `CLAUDE.md`, the relevant spec section and source files for the task, trimmed error output, and a tidy conversation. Use it when starting a session or a new project, when switching tasks, or when the agent starts inventing APIs and ignoring project conventions.

## Example prompts

- "Set up a CLAUDE.md for this repo. It's a React 18 and Express app with Prisma, and agents keep using default exports and class components."
- "I'm about to add email validation to the registration endpoint. Load only the context you need for that and show me your plan first."
- "This session has got long and you are repeating old mistakes. Summarise where we are so I can continue in a fresh session."

## Example output

```markdown
# Project: Taskboard

## Tech Stack
- React 18, TypeScript 5, Vite, Tailwind CSS 4
- Node.js 22, Express, PostgreSQL, Prisma

## Commands
- Build: `npm run build`
- Test: `npm test`
- Lint: `npm run lint --fix`
- Type check: `npx tsc --noEmit`

## Code Conventions
- Functional components with hooks (no class components)
- Named exports (no default exports)
- Colocate tests next to source: `Button.tsx` -> `Button.test.tsx`
- Use `cn()` for conditional classNames

## Boundaries
- Never commit .env files or secrets
- Ask before modifying the database schema
- Always run tests before committing

## Patterns
See `src/components/TaskCard.tsx` for a component in the house style.
```

```text
CONFUSION:
README says tests live in tests/, but 41 of 44 test files sit next to source.
A) Document colocated tests (matches the code)   B) Keep tests/ as the rule
→ I wrote A. Tell me if you want B.
```

*Illustrative sample, not a recorded run.*
