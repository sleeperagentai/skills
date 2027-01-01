# Scaffold checklist

What a finished scaffold contains. Each item is built from a step 1 decision; if an item has no decision behind it, ask before adding it. Use current stable versions and check them, and prefer each tool's own generator over hand-written config.

## Root

- [ ] `README.md`: what it is, how to run it, where the docs are. Short.
- [ ] Licence file, as chosen.
- [ ] `.gitignore`, `.editorconfig`.
- [ ] `.env.example` with every variable named and no real value.
- [ ] Workspace config for the chosen tool, with pinned runtime and tool versions.
- [ ] Formatter and linter config, one for the whole repository.
- [ ] Task runner with the same commands CI runs (`lint`, `test`, `build`, `dev`).
- [ ] Agent instructions (`AGENTS.md`, and `CLAUDE.md` pointing at it): commands, rules, what never to touch.

## Structure

- [ ] The top-level folders chosen in step 1, and nothing else.
- [ ] One uniform internal structure per kind (app, package, module), written down in `engineering/project-structure.md`.
- [ ] Shared code in its own place, not copied between units.
- [ ] A README in every app, package and module: purpose, setup, use, how to test it.
- [ ] Where modules have defined inputs and outputs, a typed contract for each and a way to run it alone.
- [ ] No directory name that the ignore file swallows: run `git check-ignore -v` on each new directory.

## Quality

- [ ] Test runner set up for each chosen level, with one real test per level.
- [ ] A walking skeleton: the thinnest path through the real components, with a test that passes locally and in CI.
- [ ] Secret scanning as a pre-commit hook and in CI.
- [ ] Coverage or other bars from step 1 enforced, not just reported.

## CI and repository

- [ ] CI workflow: install, lint, type-check, test, build; cached; runs only what a change needs where the tool allows.
- [ ] Pull-request template and, if chosen, issue templates and code owners.
- [ ] Dependency update automation, if chosen.
- [ ] Required checks named to match the branch rules declared in the infrastructure repository.

## Data and services (when the product has them)

- [ ] Local database or service setup that starts with one command.
- [ ] Migrations wired to the chosen tool, with the first migration.
- [ ] Each outside vendor behind an interface where the user said it must stay swappable.

## Verify before the gate

- [ ] A fresh clone installs, lints, tests and builds with the documented commands.
- [ ] The secret scan is clean.
- [ ] Nothing in the tree lacks a decision behind it.
