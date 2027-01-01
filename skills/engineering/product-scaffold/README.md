# product-scaffold

Takes an approved product brief (from `product-brainstorm`) to a repository that exists on GitHub and has its architecture diagram, specs, ADRs, tooling, CI and build plan merged. It asks you about every choice and does all the work itself: it creates the repository through the `cloud-infrastructure` Terraform repository, opens the pull requests, fixes CI and merges. You only decide and approve.

## Example prompts

- "The brief in `idea/` is approved. Scaffold it."
- "Set up the repo and architecture for this product."
- "Run product-scaffold; I want to choose the stack and the layout with you first."

## Example output

Illustrative, not from a real run. The approvals asked during a run:

```text
Gate 1  Build decisions (owner, name, private, MIT, stack, layout, squash merges)   approved
Gate 2  Architecture diagram                                                        approved
Gate 3  9 specs, 14 ADRs                                                            approved
Plan    cloud-infrastructure: 1 to add (repository), 0 to change, 0 to destroy      approved
Gate 4  Repository created with the approved settings                               approved
Gate 5  Scaffold tree; lint, test and build pass locally                            approved
Gate 6  Build plan: 4 phases, first milestone "walking skeleton in CI"              approved
Merge   Pull request 1 "Scaffold, docs and CI", all checks green                    approved
```

The handover at the end:

```text
Repository   github.com/<owner>/<name> (private)
Merged       infrastructure PR, scaffold PR
Decisions    D24–D61 in idea/decisions.md, ADR 0001–0014
Open         hosting provider (deferred to first deploy)
Next         Phase 1, task 1: domain model and its tests
```
