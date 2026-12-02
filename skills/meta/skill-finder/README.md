# skill-finder

Finds the right agent skill for a task and installs it. It searches the private `sleeperagentai/skills` catalog first and ranks the matches; if nothing fits, it searches skills.sh and GitHub, vets the best candidate, vendors it into the repo through a pull request, waits for you to merge it, then installs it.

## Example prompts

- "Is there a skill for making an interactive architecture diagram of my checkout service?"
- "/skill-finder write Playwright end-to-end tests for a Next.js app, install it for this project only"
- "Nothing in our catalog covers Terraform drift detection. Search skills.sh and GitHub, vet the best candidate and open a PR to add it."

## Example output

The catalog search step (Step 2) for the first prompt:

```text
$ python3 -I scripts/search.py "is there a skill for making an interactive architecture diagram of my checkout service" --top 3 --explain
 # score  name                               kind       category      description
 1  77.9  interactive-architecture-diagram   skill      knowledge     Create interactive, animated architecture diagrams in framework-free JS + SVG, delivered …
         matched: name:interactive, name:architecture, name:diagram, desc:service, trigger:interactive architecture diagram
 2  36.0  architecture-diagram               skill      knowledge     Create polished dark-themed architecture diagrams as self-contained HTML+SVG files. Use w…
         matched: name:architecture, name:diagram
 3  24.8  tailscale-service-access           skill      devops        Access local services via Tailscale MagicDNS
         matched: name:service

  interactive-architecture-diagram: npx -y skills add sleeperagentai/skills --skill interactive-architecture-diagram -g -y
  architecture-diagram: npx -y skills add sleeperagentai/skills --skill architecture-diagram -g -y
  tailscale-service-access: npx -y skills add sleeperagentai/skills --skill tailscale-service-access -g -y
```

Output of the first prompt above, from a real run of the search script against this repo's `catalog.json` (passed with `--catalog`; that flag is left out of the command shown).

A score of 60 or more is a strong match, so the agent presents the first result, asks whether to install it for this project or globally, and then runs `scripts/install.sh interactive-architecture-diagram --global` (or `--project`). The install step was not run for this README.
