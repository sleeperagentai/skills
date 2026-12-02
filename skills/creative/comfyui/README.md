# comfyui

Drives ComfyUI to generate images, video and audio. It uses the official `comfy-cli` to install and launch ComfyUI and manage nodes and models, and bundled scripts to inject parameters into a workflow JSON, submit it over the REST or WebSocket API, and download the results. Works against a local server or Comfy Cloud.

## Example prompts

- "Generate an SDXL image of a lighthouse at dusk in watercolor style, 30 steps, and save it to `./outputs`."
- "Can this machine run ComfyUI locally, or should I use Comfy Cloud? Check the hardware and set it up."
- "Run `workflows/sdxl_img2img.json` on `photo.png` with the prompt 'make it cyberpunk' and give me 8 variations with random seeds."

## Example output

No image: running this skill needs a ComfyUI server with downloaded model checkpoints and a capable GPU, or a paid Comfy Cloud API key. What the first prompt looks like:

```
$ python3 scripts/check_deps.py workflows/sdxl_txt2img.json
{"is_ready": true, ...}

$ python3 scripts/run_workflow.py \
    --workflow workflows/sdxl_txt2img.json \
    --args '{"prompt": "a lighthouse at dusk, watercolor", "seed": -1, "steps": 30}' \
    --output-dir ./outputs
{
  "status": "success",
  "prompt_id": "abc-123",
  "outputs": [
    {"file": "./outputs/sdxl_00001_.png", "node_id": "9",
     "type": "image", "filename": "sdxl_00001_.png"}
  ]
}
```

*Illustrative sample, not a recorded run.*
