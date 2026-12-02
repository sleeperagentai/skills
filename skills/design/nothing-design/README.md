# nothing-design

A monochrome, type-driven design system inspired by Nothing's hardware and software: OLED black or warm off-white, Space Grotesk and Space Mono with a Doto dot-matrix headline, ALL CAPS instrument labels, segmented progress bars, and red used only as a signal. It runs only when you ask for it by name ("Nothing style", "Nothing design" or `/nothing-design`).

## Example prompts

- "Nothing style, dark mode: design the overview screen of a home solar dashboard as a single HTML file. Current output as the hero number, battery level, today's stats and two actions."
- "/nothing-design restyle `src/screens/WorkoutSummary.tsx` (React and Tailwind) in light mode, with the distance as the one hero metric."
- "Apply the Nothing design system to my SwiftUI settings screen and give me the `Color` and `Font` extensions it needs."

## Example output

![Dark solar dashboard: a large dot-matrix 4820 W reading on the left, a segmented battery bar at 78 percent, and a column of monospace stat rows with two pill buttons on the right](readme-media/solar-dashboard.png)

Output of the first prompt above, captured from a real run of the skill.

Before writing code the skill declares the Google Fonts it needs (Doto, Space Grotesk, Space Mono) and asks which mode to start with. Dark mode was chosen here. The screen then follows its three-layer rule:

```text
PRIMARY    4820 W             Doto, display size, unboxed, one per screen
SECONDARY  sentence, battery  Space Grotesk body, segmented bar with a numeric readout
TERTIARY   nav, labels, time  Space Mono, ALL CAPS, 11px, pushed to the edges
```

Status color is applied to values only (green for self-powered, amber for grid import), and the single red dot is the live indicator. There are no shadows, gradients or cards around the hero number.
