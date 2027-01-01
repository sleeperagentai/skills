# Question bank

What must be settled at each step. Ask every item the user has not answered in this run or in `idea/decisions.md`, and add what this product raises. An earlier product's choice may be offered as an option, never applied.

## Step 0: the brief

- Which open decisions in the PRD does the build depend on? Close each one.
- Has anything changed since the brief was approved?

## Step 1: build decisions

**Repository**
- Which GitHub owner? What is the repository name and description?
- Public or private? If private now, public when?
- Licence? Who holds the copyright line?
- One repository or several? If a monorepo, which tool runs the workspace?
- The repository is set up in the directory that holds `idea/`. Is its folder name right, or should the folder be renamed to match the repository?

**Stack**
- Language and runtime for each part (core, API, web, mobile, workers, CLI)?
- Frameworks and UI kit? Is there a design system to follow?
- Pin to the latest stable versions, or to something specific?
- Package manager and task runner?

**Layout**
- Which top-level folders: apps, packages, modules, services, docs, deploy?
- What is the uniform structure for each kind (app, package, module)?
- Does each module get its own CLI or test harness?
- Where do the docs live, and what is the docs folder called?
- `idea/` stays in the repository. Do the docs copy the principles and PRD from it, or link to them?

**Data and services**
- Which database, and does a second one need to be supported?
- ORM or query builder? How do migrations run?
- Which outside vendors (auth, payments, AI, storage, email)? Which must stay swappable?
- Does everything need a local alternative so it runs offline?

**Hosting and environments**
- Where does each part run? Is hosting set up now or later?
- Which environments (local, preview, staging, production)?
- Containers? Is there a domain, and is DNS set up now?

**Quality**
- Which test levels are required: unit, integration, end to end? Is there a coverage bar?
- Which checks run in CI, and which block a merge?
- Formatter and linter? Any code rules (comments, naming, error handling)?
- Secret scanning, dependency updates, release signing?
- Documentation rules: a README per unit, API docs, how short?

**Workflow**
- Trunk-based or something else? Commit message convention?
- Merge method: squash, merge commit or rebase?
- Is a "yes" in chat enough to merge, or must GitHub require a review from you?
- Does the default branch require pull requests and passing checks?
- Releases and versioning: now or later?

## Step 2: architecture

- For each boundary with more than one reasonable split: which one?
- Sync or async between each pair of components? Which contracts are public?
- What must never be coupled?
- Which diagram shape and style (the diagram skill asks this; pass the answer through)?
- Does the diagram match what the user has in their head? What is missing or wrong?

## Step 3: docs

- Which specs are needed, and in what reading order?
- Which decisions deserve an ADR? (Default answer to offer: every one from steps 1 and 2.)
- Are the principles from `idea/principles.md` copied as they are?

## Step 4: repository

- Are the settings in the plan exactly what was chosen?
- Approve the plan and the infrastructure merge?
- Approve the first push to the new repository?

## Step 5: scaffold

- Anything in the tree to rename or move before it is committed?
- Which agent instruction files (`AGENTS.md`, `CLAUDE.md`) and what must they say?

## Step 6: build plan

- What is the first milestone, and what proves it is done?
- Which part is built first? What is deliberately last?
- What is the quality gate for each module?
- What does "MVP done" mean, as a checklist?

## Step 7: landing

- Approve merging this pull request, with these checks green?
