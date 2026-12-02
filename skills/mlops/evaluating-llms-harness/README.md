# evaluating-llms-harness

A guide to EleutherAI's lm-evaluation-harness (`lm_eval`) for benchmarking LLMs on standard tasks such as MMLU, GSM8K, HellaSwag, TruthfulQA and HumanEval. Reach for it when you need comparable scores for a model, want to compare several models, or want to track checkpoints during training.

## Example prompts

- "Benchmark my fine-tuned checkpoint in `./checkpoints/step-4000` on MMLU, GSM8K and HellaSwag with 5-shot prompts and save the results."
- "Compare Llama-2-7b, Mistral-7B and my model on the standard suite and give me a results table."
- "Set up a quick eval that runs after every 1000 training steps and plots the learning curve."

## Example output

```
Benchmark Evaluation:
- [x] Step 1: Choose benchmark suite   -> mmlu, gsm8k, hellaswag
- [x] Step 2: Configure model          -> local checkpoint, bfloat16
- [x] Step 3: Run evaluation
- [ ] Step 4: Analyze results
```

```bash
lm_eval --model hf \
  --model_args pretrained=./checkpoints/step-4000,dtype=bfloat16 \
  --tasks mmlu,gsm8k,hellaswag \
  --num_fewshot 5 \
  --device cuda:0 \
  --batch_size auto \
  --output_path results/step-4000.json \
  --log_samples
```

```json
{
  "results": {
    "mmlu":      { "acc": 0.459, "acc_stderr": 0.004 },
    "gsm8k":     { "exact_match": 0.142, "exact_match_stderr": 0.006 },
    "hellaswag": { "acc_norm": 0.765, "acc_norm_stderr": 0.004 }
  },
  "config": { "model": "hf", "num_fewshot": 5 }
}
```

*Illustrative sample, not a recorded run.*
