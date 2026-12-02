# claude-code-skill-management

Installs, updates and removes third-party skills for the Claude Code CLI by downloading each `SKILL.md` into `~/.claude/skills/<name>/`, so they show up as slash-commands. Reach for it when you want to install a batch of skills from a curated list, or when a download keeps returning a bot-protection page instead of the skill file.

## Example prompts

- "Install the skills listed in the Skills section of the awesome-ai-tools-for-ui README into Claude Code."
- "The SKILL.md I downloaded from typeui.sh is an HTML page that mentions Vercel Security Checkpoint. How do I get the real file?"
- "Remove the impeccable skill from Claude Code and re-download taste-skill from its GitHub raw URL."

## Example output

```text
$ mkdir -p ~/.claude/skills
$ while IFS='|' read -r name url; do ... done < skill_list.txt
Installing Impeccable -> impeccable
Installing Taste Skill -> taste-skill
Installing TypeUI Design Skills -> typeui-design-skills

$ ls ~/.claude/skills/
impeccable/  taste-skill/  typeui-design-skills/

$ head -c 15 ~/.claude/skills/typeui-design-skills/SKILL.md
<!DOCTYPE html>

Installed 2 of 3. impeccable and taste-skill are available as /impeccable
and /taste-skill after you restart Claude Code.

typeui-design-skills did not install: the site returned a Vercel Security
Checkpoint page instead of the skill, so the saved file is HTML. Options:
  1. Open the URL in a browser, pass the check, and paste the content into
     ~/.claude/skills/typeui-design-skills/SKILL.md
  2. Give me a raw.githubusercontent.com URL for the same skill and I will
     download from there instead.
```

*Illustrative sample, not a recorded run.*

To update a skill, repeat the download. To remove one, delete its folder under `~/.claude/skills/`.
