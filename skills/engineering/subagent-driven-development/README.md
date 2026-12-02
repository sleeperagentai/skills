# subagent-driven-development

Executes an implementation plan by handing each task to a fresh subagent through `delegate_task`, then reviewing it twice: spec compliance first, code quality second, with a final integration review at the end. Written for Hermes Agent. Reach for it when you already have a plan with small, mostly independent tasks.

## Example prompts

- "Execute `docs/plans/2026-11-30-auth-feature.md` with subagents, one task at a time, and review each one before moving on."
- "Tasks 1 to 3 of the CSV export plan are done. Carry on from task 4 with a fresh subagent per task and the two-stage review."
- "The spec reviewer says the password task is missing the 8 character minimum. Send it back to an implementer and re-review."

## Example output

```
[Read plan: docs/plans/2026-11-30-auth-feature.md]
[Create todo list with 5 tasks]

--- Task 1: Create User model ---
[Dispatch implementer subagent]
  Implementer: "Should email be unique?"
  You: "Yes, email must be unique"
  Implementer: Implemented, 3/3 tests passing, committed.
[Dispatch spec reviewer]
  Spec reviewer: PASS, all requirements met
[Dispatch quality reviewer]
  Quality reviewer: APPROVED
[Mark Task 1 complete]

--- Task 2: Password hashing ---
[Dispatch implementer subagent]
  Implementer: No questions, implemented, 5/5 tests passing.
[Dispatch spec reviewer]
  Spec reviewer: Missing: password strength validation (spec says "min 8 chars")
[Implementer fixes]
  Implementer: Added validation, 7/7 tests passing.
[Dispatch spec reviewer again]
  Spec reviewer: PASS
[Dispatch quality reviewer]
  Quality reviewer: Important: magic number 8, extract to constant
  Implementer: Extracted MIN_PASSWORD_LENGTH constant
  Quality reviewer: APPROVED
[Mark Task 2 complete]

... (tasks 3 to 5)

[Dispatch final integration reviewer]
[Run full test suite: all passing]
```

*Illustrative sample, not a recorded run.*
