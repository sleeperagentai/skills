# remotion-markup

Guidance for writing the React markup of a Remotion video: frame-driven animation with `interpolate()`, media components, sequencing, transitions, fonts, effects, text highlights and more. Reach for it whenever an agent is writing or editing the scenes of a Remotion composition.

## Example prompts

- "Make a 5-second 1280x720 title card for the Orbit 2.0 launch: the title fades and scales in, a subtitle slides up after it, and '3x faster' gets a yellow marker highlight."
- "My logo intro uses CSS transitions and looks frozen in the rendered MP4. Convert `src/Intro.tsx` so it animates correctly in Remotion."
- "Add a 15-frame fade transition between the three scenes in `src/Promo.tsx` and load Inter from Google Fonts."

## Example output

The agent writes a composition where every animated value is an inline `interpolate()` call driven by `useCurrentFrame()`:

```tsx
<Interactive.Div
  name="Title"
  style={{
    color: 'white',
    fontSize: 150,
    opacity: interpolate(frame, [10, fps], [0, 1], {
      extrapolateLeft: 'clamp',
      extrapolateRight: 'clamp',
      easing: Easing.bezier(0.16, 1, 0.3, 1),
    }),
    scale: interpolate(frame, [10, 2 * fps], [0.8, 1], {
      extrapolateLeft: 'clamp',
      extrapolateRight: 'clamp',
      easing: Easing.spring({damping: 200}),
      output: 'perceptual-scale',
    }),
  }}
>
  Orbit 2.0
</Interactive.Div>
```

![Dark title card where "NOW AVAILABLE" and "Orbit 2.0" fade and scale in, the line "Deploys that are 3x faster" slides up, and a yellow marker highlight draws over "3x faster"](readme-media/orbit-launch-title.gif)

Output of the first prompt above, captured from a real run of the skill (rendered with `npx remotion render`, then converted to GIF).
