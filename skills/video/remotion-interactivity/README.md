# remotion-interactivity

Rules for writing Remotion markup so that Remotion Studio can understand it: elements become selectable and draggable, styles become editable, and keyframes show up in the timeline. Reach for it when a composition should stay editable by hand in the Studio after the agent has written it.

## Example prompts

- "Write the Orbit 2.0 title card in `src/LaunchTitle.tsx` so I can select the title in Remotion Studio and edit its keyframes in the timeline."
- "The values for my product card are grayed out in the Studio. Fix `src/ProductCard.tsx` so the scale and position are editable."
- "Make the `defaultProps` of my `Promo` composition editable in the Studio props editor."

## Example output

Each element is an `Interactive.*` component with a hardcoded `name`, a plain inline `style` object, inline `interpolate()` calls and `scale` / `translate` / `rotate` instead of `transform`:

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

![Remotion Studio with the "Orbit 2.0" title selected in the preview and the Title layer expanded in the timeline, showing editable Scale and Opacity keyframes](readme-media/studio-editable-keyframes.png)

Output of the first prompt above, captured from a real run of the skill: the Studio lists the named layers (Scene, Eyebrow, Title, Subtitle) and exposes the title's Scale and Opacity keyframes.
