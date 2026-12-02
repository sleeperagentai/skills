# technical-environment-setup

Sets up a technical work environment in three parts: an Oh My Zsh shell with autosuggestion and completion plugins, an Obsidian-style knowledge vault with a phase-based folder layout, and a learning plan with a daily task that a scheduled script can send you. Use it on a new machine or when starting a structured self-study programme.

## Example prompts

- "Create a knowledge vault at `~/Vaults/rust-systems` for a 16-week Rust systems programming plan, with phase folders, a daily log template and a resources section."
- "Set up zsh on this new Mac with Oh My Zsh, autosuggestions and better tab completion."
- "Write the script and cron entry that sends me today's learning task on Telegram at 6:00 every morning, starting from 12 January."

## Example output

```text
Created ~/Vaults/rust-systems

rust-systems/
├── README.md
├── learning-plan.md
├── TEMPLATES/
│   └── Daily-Log-Template.md
├── LEARNING/
│   ├── Phase0-Foundations/
│   │   └── daily-task-log.md
│   ├── Phase1-Ownership/
│   ├── Phase2-Concurrency/
│   ├── Phase3-AsyncIO/
│   └── Phase4-Capstone/
└── RESOURCES/
    ├── books.md
    ├── courses.md
    └── tools.md

learning-plan.md: 5 phases over 16 weeks, one deliverable per phase.
Daily session, 2 hours: 30% concepts, 30% practice, 20% review, 20% project work.

Daily-Log-Template.md sections: What I Learned Today, Hands-On / Coding,
Questions / Blockers, Next Steps, Time Spent.

Each day, copy the template to YYYY-MM-DD.md and fill it in. Do a 30 minute
review at the end of each week and adjust the plan if you are behind.
```

*Illustrative sample, not a recorded run.*
