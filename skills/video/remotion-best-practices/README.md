# remotion-best-practices

The entry point for Remotion work. It routes the agent to the right bundled reference: creating a video, React markup and animation rules, transitions, captions, maps, media handling, Studio, rendering, SaaS setups, docs lookup and upgrades. Use it for any Remotion task when you do not know which narrower skill applies.

## Example prompts

- "Make a two-scene Remotion video for our quarterly update: an intro card saying 'Q3 in numbers', then a scene where three stats (48k active users, 99.95% uptime, 312 releases) count up. Join them with a slide transition and render it."
- "My fade-in uses a CSS transition and it flickers in the render. Fix src/Title.tsx so it renders correctly."
- "Add a light leak between the second and third scene of ProductLaunch, and tell me the new total duration."

## Example output

For the first prompt the router loads the create, markup, multi-scene and transitions references. The result is one file per scene, each also registered as its own composition, joined in a `<TransitionSeries>`:

```tsx
<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={60} name="Intro">
    <Intro />
  </TransitionSeries.Sequence>
  <TransitionSeries.Transition
    presentation={slide({ direction: "from-right" })}
    timing={linearTiming({ durationInFrames: 15 })}
  />
  <TransitionSeries.Sequence durationInFrames={105} name="Stats">
    <Stats />
  </TransitionSeries.Sequence>
</TransitionSeries>
```

![A cream intro card reading "Q3 in numbers" slides away to a dark scene where 48k active users, 99.95% uptime and 312 releases count up](readme-media/q3-update.gif)

Output of the first prompt above, captured from a real run of the skill. The MP4 was converted to a GIF at a reduced size and frame rate for this page.
