# huggingface-hub

A reference for the `hf` command-line tool (the replacement for `huggingface-cli`): searching, downloading and uploading models and datasets, managing repos, cache, Spaces, jobs and endpoints on the Hugging Face Hub. Reach for it when a task involves getting something from the Hub or putting something on it.

## Example prompts

- "Download only the Q4_K_M GGUF from bartowski/Llama-3.2-3B-Instruct-GGUF into `./models`."
- "Upload the `./out/my-lora` folder to a new private model repo called `my-lora-v1` under my account."
- "My disk is full. Show me what is in the Hugging Face cache and remove revisions nothing points to."

## Example output

```
I'll use `hf download` with an include pattern so only the one file is fetched.

$ hf download bartowski/Llama-3.2-3B-Instruct-GGUF \
    --include "*Q4_K_M.gguf" \
    --local-dir ./models
Fetching 1 files: 100%|##########| 1/1 [00:41<00:00]
/Users/you/project/models

$ ls -lh ./models
-rw-r--r--  2.0G  Llama-3.2-3B-Instruct-Q4_K_M.gguf

Done. The file is at ./models/Llama-3.2-3B-Instruct-Q4_K_M.gguf.
This repo is public, so no HF_TOKEN was needed. For a gated or private
repo, set HF_TOKEN first or run `hf auth login`.
```

*Illustrative sample, not a recorded run.*
