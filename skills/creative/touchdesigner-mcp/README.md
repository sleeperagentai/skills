# touchdesigner-mcp

Drives a running TouchDesigner instance through the twozero MCP plugin: creates operators, sets parameters, wires networks, runs Python, takes screenshots and records video. Reach for it when you want real-time visuals (generative, GLSL, audio-reactive) built inside TouchDesigner by the agent.

## Example prompts

- "In my open TouchDesigner project, build an animated noise background at 1280x720 with a level adjustment and show me a screenshot of the output."
- "Make an audio-reactive GLSL shader driven by ~/Music/set-intro.wav and record 10 seconds to a ProRes .mov."
- "Something in /project1 is throwing errors and the frame rate dropped. Find out which operator and fix it."

## Example output

```text
td_get_par_info(op_type="noiseTOP")          # confirm parameter names first
td_get_hints(topic="noise")
td_get_network(path="/project1")             # see what already exists

td_create_operator(type="noiseTOP", parent="/project1", name="bg",
                   parameters={"resolutionw": 1280, "resolutionh": 720})
td_create_operator(type="levelTOP", parent="/project1", name="brightness")
td_create_operator(type="nullTOP",  parent="/project1", name="out")

td_execute_python:
    op('/project1/bg').outputConnectors[0].connect(op('/project1/brightness').inputConnectors[0])
    op('/project1/brightness').outputConnectors[0].connect(op('/project1/out').inputConnectors[0])
    op('/project1/bg').par.tz.expr = "absTime.seconds * 0.2"

td_get_errors(path="/project1", recursive=true)   -> no errors
td_get_perf()                                     -> 60 fps
td_get_screenshot(path="/project1/out")           -> saved screenshot of the output

Built bg -> brightness -> out in /project1. The noise scrolls over time; no errors, 60 fps.
```

*Illustrative sample, not a recorded run.*

No image: running this skill needs the TouchDesigner desktop app with the twozero plugin installed and its MCP server enabled.
