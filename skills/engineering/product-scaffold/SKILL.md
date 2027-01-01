---
name: product-scaffold
description: Takes an approved product brief to a created, scaffolded and merged repository - architecture and diagram, specs and ADRs, the GitHub repository through the cloud-infrastructure Terraform repo, workspace and CI, a build plan, and the pull requests merged. Use when the user says "scaffold this", "set up the repo", "architecture for this idea", "start the project", or after product-brainstorm approves a brief. Grills the user on every choice; the user only decides and approves, and Claude does all the work including merging.
---

# Product scaffold

Takes the approved `idea/` folder from `product-brainstorm` to a repository that exists on GitHub, has its architecture, specs, ADRs, tooling and CI merged into the default branch, and has a build plan ready to start.

This skill is an orchestrator. It fixes the order, the gates and the record, and calls other skills for the craft.

## The contract

These rules hold for the whole run and override any habit of the skills it calls.

1. **The user decides. You ask.** Stack, layout, names, licence, hosting, tooling, testing bar, merge method: every one is a question. A recommendation is never applied until the user accepts it.
2. **No assumptions.** What the user chose for an earlier product is not a decision for this one. You may offer it as an option ("as in your other repositories"), never apply it.
3. **Grill at every step.** Each step opens with questions and ends with a gate.
4. **Facts are your job.** Read the `idea/` folder, the infrastructure repository, tool versions and documentation yourself. Never ask the user for something you can look up. Look up current versions; do not trust memory for them.
5. **The user does no manual work.** You run every command, write every file, open and merge every pull request, and trigger every workflow. The user answers questions and gives approvals, nothing else. If a step seems to need the user's hands (a login, a token, a click), first look for a way to do it yourself; if there is none, ask for the smallest possible action, say exactly what it is and why, and continue with everything else meanwhile.
6. **Approvals are explicit and narrow.** The approvals are: each step gate, each Terraform plan before it is applied, and each merge. An approval covers only what was shown. Ask again for the next one.
7. **Do not block.** While an answer, an approval or a CI run is pending, keep working on whatever does not depend on it. Never stop with work owed and nothing asked.
8. **Everything is written down.** Decisions continue in `idea/decisions.md` with the same numbering and format; each one that shapes the architecture also becomes an ADR.

## How to ask

- Use the question tool when there is one (for example `AskUserQuestion`); otherwise ask in the reply in the same shape.
- One decision per question, two to four concrete options, your recommendation first with one line of reasoning, room for the user's own answer.
- Ask what is answerable now in one round (at most four), then wait for those answers. A question that hangs off an open one goes in a later round.
- [references/question-bank.md](references/question-bank.md) lists what must be settled at each step. It is a floor: add every question this product raises.

## Skills it uses

Before step 1, check which are available. For each missing one, ask once whether to install it (`npx -y skills add sleeperagentai/skills --skill <name> -g -y`, or through `skill-finder`). If the user declines, do the step by hand to the same standard.

| Step | Skills |
|---|---|
| 1 Build decisions | `grilling` |
| 2 Architecture | `api-and-interface-design`, `interactive-architecture-diagram` (or `architecture-diagram`) |
| 3 Docs | `spec-driven-development`, `documentation-and-adrs` |
| 4 Repository | `github-repo-management`, `gitbutler` |
| 5 Scaffold | `ci-cd-and-automation`, `security-and-hardening`, `technical-environment-setup`, and the stack's own skill when one exists (for example `go-workspace-monorepo`) |
| 6 Build plan | `planning-and-task-breakdown`, `test-driven-development` |
| 7 Landing | `gitbutler`, `github-pr-workflow`, `ci-pipeline-remediation` |

`gitbutler` is listed in this catalog as `but`. Use `skill-finder` to look for a skill for anything else the chosen stack needs before writing it from scratch. When a called skill would decide something by itself or skip an approval, this contract wins.

## Steps

Each step ends with a **gate**: a short summary of what was decided and produced, then "Approve and continue, or change something?". Record it in `decisions.md`.

### 0. Read the brief

The project directory is the one that holds `idea/`; the repository is set up in that same directory, and `idea/` stays in it and is committed with everything else. Never move the product to another folder or copy `idea/` elsewhere. If the current directory has no `idea/`, look for the project directory and confirm the path with the user. Check `brief.md` says `Status: approved`; if there is no approved brief, say so and offer to run `product-brainstorm` first. Read every file. List the open decisions from the PRD and ask the user to close each one that the build depends on. Do not guess past an open decision.

### 1. Build decisions

Run `grilling` over the build, using the step 1 list in the question bank: owner and repository name, visibility, licence, stack and versions, repository layout, data, hosting, environments, CI, testing bar, code and doc rules, branching and merge method, who may approve merges. Research each option before offering it so the recommendation is grounded.

Gate 1: the full list of build decisions.

### 2. Architecture

Define the components, their boundaries and the contracts between them with `api-and-interface-design`. Ask about every boundary where more than one split is reasonable. Then draw it with `interactive-architecture-diagram`: follow that skill's own confirm step, and save the result under the docs folder chosen in step 1 (for example `diagrams/architecture.html`).

Gate 2: the user has looked at the diagram and approved it.

### 3. Docs

Write the docs skeleton described in [references/docs-layout.md](references/docs-layout.md): numbered specs with a reading order (`spec-driven-development`), an ADR for each decision from steps 1 and 2 (`documentation-and-adrs`), and the engineering pages (stack, structure, code style, testing, workflow). Specs cite principles by ID. `idea/` stays where it is in the repository as the source record; the docs link to it or take copies of the principles and PRD, as the user chose.

Gate 3: the spec list and the ADR list.

### 4. Repository

Create the GitHub repository through the infrastructure repository, never by hand. The full procedure is in [references/repo-setup.md](references/repo-setup.md). In short: add the repository (and its branch rules, if chosen) to the owner's Terraform var-file on a branch, open the pull request, show the user the plan, and after approval merge it and run the apply. Then set up the local repository with `gitbutler` and connect it to the new remote.

Gate 4: the repository exists with the settings that were approved.

### 5. Scaffold

Build the skeleton following [references/scaffold-checklist.md](references/scaffold-checklist.md): workspace and package layout, formatter and linter, task runner, environment example, secret scanning, CI, pull-request template, agent instructions, and a README for every app, package and module. Everything uses the choices from step 1 and current versions. Finish with one walking-skeleton test that runs in CI and passes.

Gate 5: the tree, and the local checks passing.

### 6. Build plan

Break the MVP into phases and tasks with `planning-and-task-breakdown`. Each module or service gets defined inputs and outputs, its tests and a quality gate that says when it is done. Ask about the order, the first milestone and what "done" means for the MVP. Write the plan into the docs folder.

Gate 6: the build plan.

### 7. Land it

Commit with `gitbutler` in coherent commits (docs, scaffold, CI, plan), push, and open the pull request with `github-pr-workflow`. Watch CI and fix failures yourself (`ci-pipeline-remediation`) until it is green. Then show the user the pull request summary and the check results and ask for approval to merge. On approval, merge with the method chosen in step 1, confirm the default branch is green, and delete the branch.

If the repository's rules require a review on GitHub that you cannot give, ask the user for that one approval there and say so plainly; everything else stays with you.

Gate 7: merged, default branch green.

### 8. Handover

Report: the repository URL, what was merged, the decisions made in this run, anything still open, and the first task of the build plan. Ask whether to start on it.

## When something is in the way

- A missing tool: install it after asking, or use an alternative.
- A missing token, secret or permission: check the environment, the infrastructure repository's documented setup and the CLI's own login state first. Ask the user only for the specific grant that is missing.
- A failing plan, apply or CI run: read the log, fix the cause, run again. Never skip a check, never use `--no-verify`, never force-push.
- A safeguard that blocks on purpose (a protected branch, a required review): do not work around it. Ask for the approval it exists to collect.

## Before you finish

- Every choice in the repository traces to an entry in `decisions.md` and, where it shapes the architecture, an ADR.
- The repository was created by the infrastructure repository's apply, not by hand.
- No plan was applied and no pull request merged without a recorded approval for that exact one.
- CI is green on the default branch and the walking-skeleton test runs in it.
- No secrets are committed; the secret scan passes.
- The user was asked to do nothing except decide and approve.
