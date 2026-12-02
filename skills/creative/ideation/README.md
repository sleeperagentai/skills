# ideation

Generates project ideas by picking a creative constraint (for example "the CLI tool that should exist" or "make something that dies") and proposing three concrete projects that satisfy it. Use it when you want to build something but have no direction. If you pick an idea, the agent starts building it.

## Example prompts

- "I want to build something useful this weekend but I have no idea what. Give me project ideas."
- "I'm learning Rust. What should I make?"
- "I'm burned out. Inspire me with something weird and low effort."

## Example output

```
## Constraint: Automate the annoying thing
> What's the most tedious part of your workflow? Script it away.

### Ideas

1. **`standup` - write your daily update from yesterday's commits**
   Reads your commits and merged PRs across repos since the last working
   day and drafts a three-line standup note. Saves the morning scramble.
   Time: weekend | Stack: Python, git, GitHub CLI

2. **Downloads folder janitor**
   A launchd job that files screenshots, invoices and installers into dated
   folders and deletes anything untouched for 30 days. Boring and satisfying.
   Time: weekend | Stack: shell, launchd

3. **`envdiff` - what is missing from my .env**
   Compares `.env` with `.env.example` and prints the keys you still need
   to set, before the app crashes telling you one at a time.
   Time: weekend | Stack: Go, single binary
```

*Illustrative sample, not a recorded run.*

The skill's own format marks time and stack with emoji; they are written as "Time" and "Stack" here.
