# product-brainstorm

Takes a raw product idea to an approved brief, principles and PRD. It asks the questions and you make every decision: nothing is assumed, each answer is logged, and each step ends with an approval gate. It runs `interview-me`, `deep-research`, `idea-refine`, `grilling` and `spec-driven-development` in a fixed order, then hands over to `product-scaffold`.

## Example prompts

- "I want to brainstorm an idea: a tool that turns long videos into short clips automatically."
- "I have a product idea, flesh it out with me before we build anything."
- "Rework the idea in `idea/`; I have changed my mind about who it is for."

## Example output

Illustrative, not from a real run. One round of questions in step 3:

```text
Q1  Shape: which form does the product take first?
    (a) Hosted service  <- recommended: your first users will not self-host
    (b) Open-source library
    (c) Desktop app
Q2  First segment: who gets it first?
    (a) Internal-tools teams  (b) Platform teams  (c) Agencies
```

The matching entries in `idea/decisions.md`:

```markdown
## D7 · Step 3 · Shape
- Date: 2027-01-14
- Question: Which form does the product take first?
- Options: (a) hosted service, (b) open-source library, (c) desktop app
- Recommended: (a)
- Answer: (b), "I want people to trust it before they pay for it"

## G3 · Gate: Shapes
- Date: 2027-01-14
- Summary: open-source library first, internal-tools teams, free (D7–D9)
- Result: approved
```

At the end the folder holds `brief.md`, `research.md`, `principles.md`, `prd.md` and `decisions.md`.
