# constraint-driven-development

Writes a project's quality bar down as a contract, `CONSTRAINTS.md`, with a number and a checking command for every rule, and then watches diffs for attempts to lower it (new `@ts-ignore`, skipped tests, stubs, edited thresholds). Use it when no bar is written down, when you need a threshold and have no number in mind, or when an agent keeps silencing checks to get to green. It asks at most four questions, each with a default.

## Example prompts

- "Set up constraints for this TypeScript API. I care about test coverage and security but I don't have numbers in mind."
- "The agent keeps adding eslint-disable comments and skipping tests to make CI pass. Put a stop to that."
- "We're at 62% coverage and argue about it in every PR. Define a coverage rule we can actually hold."

## Example output

```markdown
Detected: TypeScript, vitest, biome, GitHub Actions, AGENTS.md. Coverage today: 62.4%.
You picked: coverage + security, block on the floor, measure and hold, 90s at task end.

# Constraints

Last reviewed: 2026-12-02 by @you

## Floor (always enforced, no setup required)
- No new suppression comments: `@ts-ignore`, `eslint-disable`
- No unimplemented stubs, no empty `catch {}`
- No skipped or deleted tests without a reason in the commit message
- No secrets in source
- This file does not get weakened to make a change pass

## Enforced with numbers
| Dimension      | Rule                        | Checked by                         | Runs at      |
|----------------|-----------------------------|------------------------------------|--------------|
| Types          | Zero type errors            | `tsc --noEmit`                     | every edit   |
| Secrets        | No secrets in source        | `gitleaks detect --redact`         | every edit   |
| Coverage       | Changed lines >= 80% covered | `vitest run --coverage` + git diff | task end, CI |
| Security: deps | Nothing at high or above    | `osv-scanner scan source -r .`     | CI           |

## Measured, not yet enforced
| Metric           | Today | Direction     |
|------------------|-------|---------------|
| Project coverage | 62.4% | must not fall |

Also added: `check:fast`, `check:task`, `check:full` scripts in package.json, and one
line in AGENTS.md: "Read CONSTRAINTS.md before writing code. Do not weaken it."
```

*Illustrative sample, not a recorded run.*
