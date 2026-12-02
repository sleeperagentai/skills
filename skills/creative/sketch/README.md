# sketch

Produces two or three throwaway HTML mockups of a screen, each taking a different design stance, so you can compare directions before building anything. Reach for it when you want to see a UI idea, not when you need production code.

## Example prompts

- "Sketch the home screen of a habit tracker. It should feel calm, like Things 3, and the main action is ticking off today's habits. Give me three takes."
- "Show me what our pricing page could look like as a comparison table versus three stacked cards."
- "Mock up the settings screen in a compact layout and an airy layout before I build it."

## Example output

Three standalone, clickable HTML files (tap a habit to tick it off in each):

```text
sketches/
├── 001-calm-editorial/index.html
├── 001-utilitarian-dense/index.html
└── 001-playful-cards/index.html
```

![Three habit tracker home screens side by side: a cream editorial list with serif type, a dark dense table with streak stats, and a bright layout of coloured cards with a progress ring](readme-media/habit-tracker-variants.png)

Output of the first prompt above, captured from a real run of the skill.

The agent then compares them and gives an opinion:

| Dimension | Calm editorial | Utilitarian dense | Playful cards |
|-----------|----------------|-------------------|---------------|
| Density | Low | High | Medium |
| Tick-off speed | High | High | Medium |
| Progress at a glance | Low | High | Medium |
| Feel | Quiet, unhurried | Sharp, tool-like | Friendly, energetic |

**My take:** Calm editorial fits the brief best. Borrow the seven-day streak strip from the dense variant and drop the cards.
