---
name: product-brainstorm
description: Takes a raw product idea to an approved brief, principles and PRD by grilling the user at every step and recording each decision they make. Use when the user says "brainstorm an idea", "I have a product idea", "flesh this out", "help me think through a product", or wants to turn a vague idea into something ready to scaffold. Orchestrates interview-me, deep-research, idea-refine, grilling and spec-driven-development. The user makes every decision; nothing is assumed.
---

# Product brainstorm

Turns a raw idea into an approved `idea/` folder: brief, principles, PRD and a decision log. The folder is created inside the product's own project directory, `<project>/idea/`, and that same directory becomes the repository when `product-scaffold` runs. Nothing about the product is kept anywhere else.

This skill is an orchestrator. The thinking techniques live in other skills; this one fixes the order, the gates and the record.

## The contract

These rules hold for the whole run and override any habit of the skills it calls.

1. **The user decides. You ask.** Every choice about the product is put to the user as a question. You never pick for them, and a recommendation is never applied until they accept it.
2. **No assumptions.** Anything the user has not said in this run is unknown. Do not fill a gap with a sensible default, with what a similar product does, or with what the user chose for an earlier product. Ask.
3. **Grill at every step.** Each step opens with questions and ends with a gate. A short or vague answer gets a follow-up, not an interpretation.
4. **Facts are your job, decisions are theirs.** Look up anything that can be looked up (market, competitors, prices, what exists in the working folder). Never ask the user for a fact you can find. A fact you could not check against a primary source is marked `[verify]` wherever it is written.
5. **Everything is written down.** Each answer goes into `idea/decisions.md` as it is given, in the format in [references/decision-log.md](references/decision-log.md).
6. **The user does no manual work.** You write every file and run every command. The user only answers and approves.
7. **Do not block on a pending answer.** While a question is open, carry on with research and drafting that do not depend on it. Never draft past a gate.

## How to ask

- Use the question tool when there is one (for example `AskUserQuestion`); otherwise ask in the reply in the same shape.
- One decision per question. Give two to four concrete options, put your recommendation first with one line of reasoning, and always leave room for the user's own answer.
- Ask the questions that are answerable now in one round (at most four), then wait. A question that depends on an answer still open belongs to a later round.
- Use the user's words back to them. If two of their answers conflict, say so and ask which one stands.
- [references/question-bank.md](references/question-bank.md) lists what must be settled at each step. It is a floor, not a script: add every question the idea raises.

## Skills it uses

Before step 1, check which of these are available. For each missing one, ask once whether to install it (`npx -y skills add sleeperagentai/skills --skill <name> -g -y`, or through `skill-finder`). If the user says no, do that step with the fallback.

| Step | Skill | Fallback when it is missing |
|---|---|---|
| 1 | `interview-me` | Ask one question at a time until you can restate the intent and the user says "yes, that is it". |
| 2 | `deep-research` | Search the web yourself, cite every source, separate evidence from inference. |
| 3 | `idea-refine` | Produce three to five distinct product shapes, then compare them on the user's own criteria. |
| 4 | `grilling` | Walk the decision tree round by round until no branch is left unasked. |
| 5 | `spec-driven-development` | Write the PRD from the template in [references/outputs.md](references/outputs.md). |

`deep-research` ships with Claude and is not in this catalog; when it is absent, use the fallback. When a called skill would decide something by itself, or would move on without the user's answer, this contract wins.

## Steps

Each step ends with a **gate**: show a short summary of what was decided in the step, then ask "Approve and continue, or change something?". Move on only after an explicit approval. Record the gate in `decisions.md`.

### 0. Set up

Everything for the product lives in one project directory, and `idea/` is always inside it. Never put `idea/` in a separate location, a sibling folder, a temp folder or another repository.

- If the current directory is already the product's directory or repository (the user says so, or it holds an `idea/` folder), use it: `./idea/`.
- Otherwise ask for the working name and the parent directory, create `<parent>/<name>/`, and work in `<parent>/<name>/idea/`. Do not initialise git here; `product-scaffold` does that in this same directory.

State the full path back to the user before writing. If an `idea/` folder already exists there, ask whether to continue it, or archive it to `idea/archive/vN/` and start again. Create `idea/decisions.md`.

### 1. Intent

Capture the idea in the user's own words first, unedited, at the top of `brief.md`. Then run `interview-me` until these are settled in their words: who it is for, the pain, why now, what it replaces, what it is not, and what success looks like for the user personally.

Gate 1: the restated intent.

### 2. Research

Ask what the user already knows and which products they see as comparable. Then research: competitors and substitutes, how they are packaged and priced, prior art, open-source options, and any rule or platform limit that could stop the idea. Write `idea/research.md` with sources, and mark evidence and inference apart.

Present the findings and ask, finding by finding where it matters: does this change the idea, and does it count? The user decides which findings shape the product.

Gate 2: the findings that count and what they change.

### 3. Shapes

Run `idea-refine` to produce distinct product shapes (for example library, hosted service, app, marketplace), each with who buys it, how it reaches them and the hardest part. The user chooses the shape, the first segment and how it is packaged. Keep the rejected shapes and the reason in `decisions.md`.

Gate 3: the chosen shape and first segment.

### 4. Stress test and principles

Run `grilling` on the chosen shape: the riskiest assumption, the reason it fails, what the user will refuse to build, what a customer might mistake it for. From the answers, propose:

- **Principles**, numbered `P1…`: what must stay true however the product changes.
- **Non-goals**: "it is not a …" lines.
- **Glossary**: the product's own terms, one meaning each.

Each principle, non-goal and term is approved, reworded or dropped by the user one at a time. Write `idea/principles.md`.

Gate 4: the principles, non-goals and glossary.

### 5. MVP cut and PRD

List every capability raised so far. For each one ask: in the MVP, out for good, or deferred, and for deferred, until what. Then settle the remaining PRD questions (users and roles, key flows, success measures, constraints, business model, launch order). Write `idea/prd.md` with `spec-driven-development`.

Anything still open goes into an **Open decisions** section of the PRD with its options and your recommendation. It stays open until the user closes it.

Gate 5: the MVP scope and the PRD.

### 6. Final approval and handoff

Show the list of files, the count of decisions made and any open decisions. Ask for final approval of the brief. On approval, set `Status: approved` with the date at the top of `brief.md` and say:

> The brief is approved. Run `product-scaffold` in `<project path>` to set up the architecture, the repository and the build plan.

Do not start scaffolding from inside this skill.

## Output

```
<project>/            # becomes the repository in product-scaffold
└── idea/
    ├── brief.md          # raw idea, restated intent, shape, segment, status
    ├── research.md       # findings with sources, evidence vs inference
    ├── principles.md     # P1…, non-goals, glossary
    ├── prd.md            # scope (in / out / deferred), flows, measures, open decisions
    ├── decisions.md      # every question, options, answer, date; every gate
    └── archive/vN/       # earlier versions, when the idea is reworked
```

Templates are in [references/outputs.md](references/outputs.md). Keep every file short and in plain language; no filler sections.

## Before you finish

- Every line in the brief, principles and PRD traces to an entry in `decisions.md` or a source in `research.md`.
- No option you recommended was applied without a recorded "yes".
- Every unchecked fact carries `[verify]`.
- All six gates are recorded as approved.
