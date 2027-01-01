# Decision log

`decisions.md` is the record that nothing was assumed. Append to it as answers arrive; never rewrite an old entry. A changed mind is a new entry that names the one it replaces.

## Entry format

```markdown
## D7 · Step 3 · First segment
- Date: 2027-01-14
- Question: Who is the first segment?
- Options: (a) platform teams at fintechs, (b) internal-tools teams, (c) agencies
- Recommended: (a), because they already pay for comparable tools
- Answer: (b), "they feel the pain weekly and I can reach them"
- Replaces: none
```

- Number entries `D1, D2, …` across the whole run.
- `Answer` quotes the user where their wording matters.
- If the user accepted the recommendation, the answer still says which option and that they chose it.
- If the user declined to decide, write `Answer: open` and list it under Open decisions in the PRD.

## Gate format

```markdown
## G3 · Gate: Shapes
- Date: 2027-01-14
- Summary: hosted service first, internal-tools teams, free during beta (D5–D9)
- Result: approved
```

`Result` is `approved` or `changes requested: <what>`. After changes, ask the gate again and add a new gate entry.

## Rules

- No entry, no decision. If a line in the brief, principles or PRD has no entry and no research source, ask about it or remove it.
- Do not record something as decided because a called skill chose it or because it was your recommendation.
- Keep entries short. The reasoning that matters is the user's.
