# pretext

Builds single-file browser demos with `@chenglou/pretext`, a small library that measures and breaks text into lines without touching the DOM. Reach for it when you want text that reflows around moving shapes, games made of words, per-glyph kinetic typography or ASCII-style art made from real prose.

## Example prompts

- "Make a pretext demo where the opening of Moby-Dick flows around a moon that drifts across the page and follows my mouse."
- "Build a Breakout game with pretext where every brick is a word from the README of this repo."
- "I want a headline that shatters into individual letters when I click it, then reassembles. Use pretext for the glyph positions."

## Example output

A self-contained `loomings.html` that imports pretext from `esm.sh`, prepares the text once, and on every frame asks `layoutNextLineRange` for a line in each free lane beside the moon:

![Paragraphs of Moby-Dick set in a serif face on a dark page, re-wrapping line by line around a glowing moon as it drifts, with nearby words tinted warm](readme-media/loomings-moon-reflow.gif)

Output of the first prompt above, captured from a real run of the skill. The GIF plays at a reduced frame rate to keep the file small; the page itself animates smoothly.

The agent finishes by giving you the path to the HTML file and a one-line `python3 -m http.server` command to open it. Moving the pointer drags the moon; left alone, it drifts by itself.
