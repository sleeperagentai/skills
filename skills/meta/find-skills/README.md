# find-skills

Helps you discover and install skills from the open agent skills ecosystem with the Skills CLI (`npx skills`) and the skills.sh leaderboard. Reach for it when you ask "how do I do X" or "is there a skill for X" and the answer is probably an installable skill.

## Example prompts

- "How do I make my React app faster? Is there a skill for that?"
- "Find a skill that helps with reviewing pull requests, and only suggest ones from well-known publishers."
- "I keep writing changelogs by hand. Search for a changelog skill and install it globally if it looks trustworthy."

## Example output

```text
$ npx skills find react performance

I found a skill that might help. The "react-best-practices" skill provides
React and Next.js performance optimization guidelines from Vercel Engineering.

  Source:    vercel-labs/agent-skills (official Vercel publisher)
  Installs:  185K

To install it:
  npx skills add vercel-labs/agent-skills@react-best-practices

Learn more: https://skills.sh/vercel-labs/agent-skills/react-best-practices

Want me to install it for you? I would run:
  npx skills add vercel-labs/agent-skills@react-best-practices -g -y
```

*Illustrative sample, not a recorded run.*

Before recommending anything, the skill checks install count (1K or more preferred), the publisher's reputation and the source repo's GitHub stars. If nothing matches, it says so, offers to do the task directly and suggests `npx skills init` for creating your own.
