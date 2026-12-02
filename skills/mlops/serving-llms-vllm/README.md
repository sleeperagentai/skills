# serving-llms-vllm

A guide to serving LLMs with vLLM: an OpenAI-compatible server, offline batch inference, quantised models (AWQ, GPTQ, FP8), multi-GPU tensor parallelism and Prometheus metrics. Reach for it when you need to put a model behind an API on your own GPUs and care about throughput and latency.

## Example prompts

- "Deploy Llama-3-8B-Instruct as an OpenAI-compatible API on my single A10G with prefix caching and metrics, and show me how to test it."
- "I need to run 200k prompts from `prompts.txt` through a model on 2 GPUs. Write the batch inference script."
- "vLLM runs out of memory loading a 70B model on one 48 GB card. What are my options?"

## Example output

```
Deployment Progress:
- [x] Step 1: Configure server settings
- [ ] Step 2: Test with limited traffic
- [ ] Step 3: Enable monitoring
- [ ] Step 4: Deploy to production
- [ ] Step 5: Verify performance metrics
```

```bash
vllm serve meta-llama/Llama-3-8B-Instruct \
  --gpu-memory-utilization 0.9 \
  --max-model-len 8192 \
  --enable-prefix-caching \
  --enable-metrics \
  --metrics-port 9090 \
  --port 8000 \
  --host 0.0.0.0
```

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8000/v1", api_key="EMPTY")
print(client.chat.completions.create(
    model="meta-llama/Llama-3-8B-Instruct",
    messages=[{"role": "user", "content": "Hello!"}],
).choices[0].message.content)
```

```
Watch while load testing (curl http://localhost:9090/metrics | grep vllm):
- vllm:time_to_first_token_seconds   target: under 500 ms for short prompts
- vllm:num_requests_running
- vllm:gpu_cache_usage_perc
```

*Illustrative sample, not a recorded run.*
