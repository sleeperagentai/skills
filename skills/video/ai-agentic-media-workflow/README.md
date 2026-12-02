# ai-agentic-media-workflow

Design patterns for a multi-stage AI media pipeline (prompt, script, narration, captions, visuals, assembly) with human approval checkpoints, template libraries for voices and caption styles, and custom uploads. Covers the status model, storage layout, API shape and Prefect 2.x orchestration.

## Example prompts

- "Design the Prefect flow for our shorts generator: enhance the prompt, write a script, pause for my approval, then narration, captions, visuals and assembly. Include the status values the API should report."
- "Users should be able to pick a narration voice from a template library or upload their own audio. How should the tables and the narration task handle both?"
- "Sketch the REST endpoints for starting a generation, checking progress and approving or rejecting the script."

## Example output

```python
@flow(task_runner=SequentialTaskRunner())
def media_generation_flow(media_id: int, prompt: str, use_approval: bool = True,
                          narration_character_id: int | None = None,
                          custom_audio_s3_key: str | None = None):
    set_status(media_id, "SYSTEM1_PROCESSING")
    s1 = system1_process_prompt(prompt)            # fast triage, under 2 s

    set_status(media_id, "SCRIPT_GENERATING")
    script = generate_script(s1["enhanced_prompt"])

    if use_approval:
        set_status(media_id, "AWAITING_APPROVAL")  # POST /media/{id}/approve or /reject
        if not wait_for_approval(media_id):
            return set_status(media_id, "FAILED")

    set_status(media_id, "NARRATION_GENERATING")
    narration = generate_narration(script, narration_character_id, custom_audio_s3_key)
    set_status(media_id, "CAPTION_GENERATING")
    captions = generate_captions(narration)
    set_status(media_id, "VISUALS_GENERATING")
    visuals = generate_visuals(script)

    set_status(media_id, "ASSEMBLING")
    video_key = assemble(script, narration, captions, visuals)  # /videos/{user_id}/{video_id}.mp4
    return set_status(media_id, "COMPLETED", video_s3_key=video_key)
```

*Illustrative sample, not a recorded run.*
