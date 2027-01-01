# Docs layout

A layout that keeps "what", "why" and "how" apart. Offer it as the recommended option in step 1; the user chooses the folder name (`docs/` or `design/`) and may drop or add parts.

```
<docs>/
├── README.md            # what each part is for and the order to read them
├── principles.md        # from idea/principles.md: P1…, non-goals, glossary
├── product/prd.md       # from idea/prd.md
├── specs/
│   ├── README.md        # reading order and changelog
│   ├── 00-overview.md
│   ├── 01-domain-model.md
│   └── NN-<area>.md     # one standalone document per area
├── adr/
│   ├── README.md        # index
│   ├── 0000-template.md
│   ├── 0001-record-architecture-decisions.md
│   └── NNNN-<decision>.md
├── engineering/
│   ├── stack.md
│   ├── project-structure.md
│   ├── code-style.md
│   ├── testing.md
│   └── development-workflow.md
├── diagrams/
│   └── architecture.html
└── plan/
    └── implementation-plan.md
```

## How the parts relate

- `principles.md` says what must stay true. Changing one needs a written reason and usually an ADR.
- `specs/` says what the MVP is, normatively (MUST, MUST NOT, SHOULD). Specs cite principles by ID.
- `adr/` says why. One decision per record: context, options considered, decision, consequences. ADR titles state the decision ("Postgres with Drizzle"), not the topic ("Database").
- `engineering/` says how the code is built and checked.
- `diagrams/` are pictures of the specs, updated with them.
- `plan/` says in what order it gets built.

## Rules

- Every decision from `idea/decisions.md` that shapes the architecture or the workflow gets an ADR, with the user's reason in their words.
- Short, plain language. No section without content, no document nobody will read.
- Dates are absolute. Unchecked facts are marked `[verify]`.
- Nothing private (names, tokens, internal notes) goes into a repository that is or will be public; ask where such notes should live instead.
