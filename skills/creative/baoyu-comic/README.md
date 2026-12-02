# baoyu-comic

Turns a topic, article, file or URL into a multi-page knowledge comic (educational, biography or tutorial). It analyses the content, confirms art style, tone and layout with you, writes a storyboard and character sheet, saves one prompt file per page, then renders each page with an image generation tool.

## Example prompts

- "Make a 6-page knowledge comic explaining how TCP's three-way handshake works, ohmsha preset, in English."
- "Create a biography comic of Alan Turing from `notes/turing.md`, ligne-claire art with a dramatic tone. Let me review the storyboard before you draw."
- "Storyboard only: a four-panel comic about why you should never commit API keys."

## Example output

No image: running this skill needs an image generation tool (the skill calls Hermes' `image_generate`), which is not available here. What the first prompt leaves on disk and reports back:

```
Comic Progress:
- [x] Step 1: Setup & Analyze
- [x] Step 2: Confirmation - Style & options
      Style: ohmsha preset (manga + neutral) | Layout: standard | Aspect: 3:4
- [x] Step 3: Generate storyboard + characters
- [x] Step 5: Generate prompts
- [x] Step 7: Generate images
- [x] Step 8: Completion report

comic/tcp-three-way-handshake/
  source-tcp-three-way-handshake.md
  analysis.md
  storyboard.md
  characters/characters.md
  characters/characters.png
  prompts/00-cover-tcp-handshake.md
  prompts/01-page-why-handshake.md
  ...
  00-cover-tcp-handshake.png
  01-page-why-handshake.png
  02-page-syn.png
  03-page-syn-ack.png
  04-page-ack.png
  05-page-connected.png
```

*Illustrative sample, not a recorded run.*
