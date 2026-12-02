# obliteratus

Drives the OBLITERATUS command-line tool, which locates the internal "refusal direction" in an open-weight LLM and projects it out of the weights (abliteration), with analysis modules for studying how refusal is represented. It is for interpretability and model-modification research on models you run yourself; the result is a model with its refusal behaviour removed, so treat it accordingly.

## Example prompts

- "Check what my GPU can handle, then tell me which method OBLITERATUS recommends for Qwen2.5-1.5B-Instruct. Do not run it yet."
- "Run the alignment_imprint and logit_lens analysis modules on Llama 3.2 3B and tell me which layers carry the refusal direction."
- "The run finished with perplexity up 22%. What should I change to keep the model coherent?"

## Example output

```
$ obliteratus --version 2>/dev/null && echo "INSTALLED" || echo "NOT INSTALLED"
INSTALLED

Hardware check:
GPU: NVIDIA GeForce RTX 3060
VRAM: 12.0 GB
TIER: medium (models 4-9B with 4bit quant)

$ obliteratus info Qwen/Qwen2.5-1.5B-Instruct
$ obliteratus recommend Qwen/Qwen2.5-1.5B-Instruct

Plan (nothing has been run):
- Method: advanced (the default: multi-direction SVD, norm-preserving)
- Direction extraction: diff_means
- Command:
    obliteratus obliterate Qwen/Qwen2.5-1.5B-Instruct \
      --method advanced --output-dir ./abliterated-models

What to check afterwards:
| Metric            | Good            | Warning |
| Refusal rate      | < 5%            | > 10%   |
| Perplexity change | < 10% increase  | > 15%   |
| KL divergence     | < 0.1           | > 0.5   |

Note: the tool is AGPL-3.0, so it is only ever called through the CLI,
never imported. Models this small often keep 20-40% of refusals.
```

*Illustrative sample, not a recorded run.*
