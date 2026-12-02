# llm-wiki

Builds and maintains a personal knowledge base as a folder of interlinked markdown files, following Andrej Karpathy's LLM Wiki pattern. Use it to start a wiki, ingest a source into it, ask questions against it, or lint it for broken links and stale pages.

## Example prompts

- "Ingest https://arxiv.org/abs/2106.09685 into my wiki."
- "Start a wiki at ~/wiki for tracking open-weight LLM releases and the labs behind them."
- "Based on my wiki, how does LoRA compare with full fine-tuning on cost? File the answer if it is worth keeping."
- "Lint my wiki and tell me what needs fixing."

## Example output

```text
Oriented: read SCHEMA.md, index.md (41 pages) and the last 30 log entries.

Ingested "LoRA: Low-Rank Adaptation of Large Language Models"

Created
  raw/papers/lora-low-rank-adaptation-2021.md   source_url, ingested, sha256 set
  concepts/lora.md                              tags: [fine-tuning, optimization]
  entities/microsoft-research.md                tags: [lab]

Updated
  concepts/parameter-efficient-fine-tuning.md   new section on low-rank updates, links to [[lora]]
  concepts/fine-tuning.md                       added [[lora]] under related concepts
  comparisons/adapters-vs-prefix-tuning.md      added LoRA row, confidence: medium (single source)
  index.md                                      +2 entries, total pages: 43
  log.md                                        ## [2026-12-02] ingest | LoRA: Low-Rank Adaptation...

Skipped
  No page for "GPT-3 175B": passing mention, below the page threshold in SCHEMA.md.

Flagged for you
  concepts/fine-tuning.md says full fine-tuning is "always required for best quality".
  The paper reports parity on several tasks. Both positions kept with dates and sources,
  and the page is marked contested: true.
```

*Illustrative sample, not a recorded run.*
