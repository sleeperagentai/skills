# llama-cpp

Covers running GGUF models locally with llama.cpp (`llama-cli`, `llama-server`, llama-cpp-python) and finding the right GGUF file and quantisation on the Hugging Face Hub. Reach for it when you want a local model on CPU, Apple Silicon or a consumer GPU and need the exact command to launch it.

## Example prompts

- "Which GGUF from bartowski/Llama-3.2-3B-Instruct-GGUF should I run on a 16 GB MacBook Air? Give me the llama-server command."
- "Start an OpenAI-compatible server on port 8080 for microsoft/Phi-3-mini-4k-instruct-gguf and show me a curl test."
- "Find trending llama.cpp-compatible Qwen models under 24B parameters and list their quant files with sizes."

## Example output

```text
Repo: bartowski/Llama-3.2-3B-Instruct-GGUF
Recommended quant from HF: Q4_K_M (2.02 GB)
llama-server: llama-server -hf bartowski/Llama-3.2-3B-Instruct-GGUF:Q4_K_M
Other GGUFs:
- Llama-3.2-3B-Instruct-Q5_K_M.gguf - 2.32 GB
- Llama-3.2-3B-Instruct-Q6_K.gguf - 2.64 GB
- Llama-3.2-3B-Instruct-Q8_0.gguf - 3.42 GB
Source URLs:
- https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-GGUF?local-app=llama.cpp
- https://huggingface.co/api/models/bartowski/Llama-3.2-3B-Instruct-GGUF/tree/main?recursive=true

Q4_K_M is the usual starting point for general chat and leaves plenty of
headroom in 16 GB. If you mostly write code with it, Q6_K also fits.

Check the server once it is up:
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "Say hello"}]}'
```

*Illustrative sample, not a recorded run.* File sizes are approximate.
