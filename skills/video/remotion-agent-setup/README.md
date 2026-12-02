# remotion-agent-setup

A step-by-step recipe for starting a Remotion project that already has the official Remotion agent skills installed, so an agent can keep building and rendering videos in it. Use it once, at the start of a new Remotion project.

## Example prompts

- "Set up a new Remotion project called recipe-shorts in ~/Projects with the Remotion agent skills installed, and start the dev server."
- "I ran `npx remotion skills add` and got `Cannot find module '@remotion/tailwind-v4'`. What did I miss?"
- "Give me the exact commands to bootstrap a blank Remotion project with all the agent skills, no Tailwind."

## Example output

```text
$ node --version
v22.14.0

$ npx -y skills@latest add remotion-dev/skills -g -y
$ npx create-video@latest
  Template:              Blank
  Add TailwindCSS?       No
  Add agent skills?      Yes
  Select skills:         Select All (12)
  Created ./recipe-shorts

$ cd recipe-shorts
$ npm i
$ npx remotion skills add        # Select All, Enter
$ npm run dev
  Remotion Studio is running at http://localhost:3000

Done. The project is at ~/Projects/recipe-shorts with the skill packs under
.agents/skills/. Next steps you can hand to an agent: write a script,
add a voiceover, add captions with remotion-captions, render to output/.
```

*Illustrative sample, not a recorded run.*
