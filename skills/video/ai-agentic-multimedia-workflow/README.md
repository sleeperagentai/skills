# ai-agentic-multimedia-workflow

Guidance for orchestrating several AI models (text, speech, image, video) in one generation pipeline, split into fast System 1 triage and slower System 2 creative work, with an optional human approval step before assembly. Use it when choosing models per stage and laying out the flow in Prefect or Airflow.

## Example prompts

- "Plan the model lineup for an explainer-video generator on a zero budget: which model handles triage, script, voiceover, visuals and captions, and what is the paid fallback for each?"
- "We use a small fast model to write scripts and they come out weak. Restructure the pipeline so each stage uses the right kind of model."
- "Write the Prefect flow for prompt to finished video with an approval checkpoint before assembly and quality gates between stages."

## Example output

```text
Pipeline plan: explainer-video generator

System 1 (fast triage only, never creative work)
  safety check, topic and tone classification, complexity -> routing metadata

System 2 (generation)             first choice (free)        fallback
  Script     prompt -> screenplay   Llama 3 8B                 low-cost paid LLM
  Voiceover  script -> audio        Coqui TTS                  Bark, then premium TTS
  Visuals    scenes -> keyframes    Stable Diffusion XL        SVD for motion
  Captions   audio -> timed text    Whisper.cpp                Whisper

Quality gates between stages
  script: length, coherence   voiceover: clarity, duration match
  visuals: resolution, relevance   captions: timing accuracy

Approval checkpoint (use_approval=True)
  pause after System 2, before assembly; accept, modify or regenerate each part

Assembly
  Remotion composes narration, visuals and styled captions; FFmpeg for audio

Notes
  check each model's licence for commercial use; log cost per generated item;
  keep every stage behind one interface so models can be swapped or A/B tested
```

*Illustrative sample, not a recorded run.*
