# hermes-agent-skill-authoring

A walkthrough for writing or editing a `SKILL.md` that is committed inside the hermes-agent repo (`skills/` or `optional-skills/`), covering the frontmatter, section order, tests and docs that reviewers require. Use it for skills that ship with the repo, not for personal skills in `~/.hermes/skills/`.

## Example prompts

- "Add a skill to this branch of hermes-agent that wraps the `restic` CLI for backups. Decide whether it is bundled or optional."
- "Review skills/productivity/meeting-notes/SKILL.md against the repo's authoring standards and fix whatever a reviewer would reject."
- "My new skill's description is 180 characters and the docs generator crashes on it. Rewrite the frontmatter so it passes."

## Example output

```text
Tier: optional (niche, one CLI). Path: optional-skills/devops/restic-backup/SKILL.md
Peers read: two existing SKILL.md files in the same category.

---
name: restic-backup
description: Back up and restore directories with restic.
version: 0.1.0
author: Jane Doe (janedoe), Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Backup, Restic, DevOps]
    related_skills: []
---
# Restic Backup Skill
## When to Use / Prerequisites / How to Run / Procedure / Pitfalls / Verification

Checks:
  description 44 chars, one sentence, ends with a period      ok
  frontmatter starts at byte 0, parses as a YAML mapping      ok
  commands framed as terminal(command="restic ...", timeout=) ok
  tests/skills/test_restic_backup_skill.py                    passing
  docs regenerated, unrelated pages reverted, 1 sidebar entry ok
Note: this session will not list the new skill until a new session starts.
```

*Illustrative sample, not a recorded run.*
