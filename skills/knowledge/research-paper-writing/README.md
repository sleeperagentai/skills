# research-paper-writing

Walks an ML research paper from idea to submission for NeurIPS, ICML, ICLR, ACL, AAAI or COLM: literature review, experiment design and monitoring, analysis, LaTeX drafting from the bundled venue templates, simulated review and the submission checklist. Reach for it at any stage, including a rebuttal or a format conversion.

## Example prompts

- "Draft an ICLR 2026 paper from this repo. The results are in `results/` and the method is in `code/sparse_probe.py`."
- "Reviewer 2 says our baselines are weak. Plan the extra experiments and write the rebuttal."
- "Convert `paper/main.tex` from the NeurIPS template to ICML 2026 and check it against the page limit and anonymization rules."

## Example output

```text
Contribution (one sentence)
  Sparse probes trained on 2% of residual-stream dimensions recover 94% of full-probe
  accuracy, which makes layer-wise probing cheap enough to run on every checkpoint.

Claim -> experiment map
  Sparse probes match dense probes     Main comparison (Table 1)     results/main.json, 5 seeds
  Gap shrinks with model size          Scaling study (Figure 2)      results/scaling/, 4 sizes
  Selection method matters             Ablation (Table 2)            MISSING: random-selection baseline

Draft written to paper/ (templates/iclr2026)
  Abstract      5-sentence formula, leads with the 94% result
  Figure 1      results teaser: accuracy vs. fraction of dimensions kept
  Sections      intro, method, experiments, related work, limitations, conclusion
  Citations     23 fetched and verified, 2 marked [CITATION NEEDED]

Flagged with the draft
  - Framed the contribution as cost reduction, not interpretability. Adjust if needed.
  - Table 2 needs the random-selection baseline: about 3 GPU-hours, script in
    experiments/run_ablation.py.
  - Seeds 3 and 4 of the scaling study have no stderr in the logs. Confirm they finished.

Next: run the missing ablation, then the simulated review pass (Phase 6).
```

*Illustrative sample, not a recorded run.*
