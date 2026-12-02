# remotion-create

Scaffolds a blank Remotion project with `create-video`, builds a new composition in React, and opens it in Remotion Studio. Reach for it when you want a new video made in code, whether or not a Remotion project exists yet.

## Example prompts

- "Create a 4-second 1280x720 Remotion title card for 'Parcel Tracker 2.0': dark background, the title springs in, a tagline fades up under it, and a progress bar fills along the bottom. Render it to out/title.mp4."
- "Start a new Remotion project in this empty folder and make a 9:16 countdown from 5 to 1 with each digit scaling in."
- "Add a new composition called PricingExplainer to my Remotion project, with Tailwind, and give me the Studio URL to preview it."

## Example output

The agent scaffolds the project, then writes the composition with frame-driven animation (`useCurrentFrame()` plus `interpolate()`, no CSS transitions) and video-sized type:

```bash
npx create-video@latest --yes --blank --no-tailwind .
npm i
# edit src/Composition.tsx: <Composition id="ParcelTrackerTitle" ... durationInFrames={120} fps={30} />
npx remotion studio --no-open
npx remotion render ParcelTrackerTitle out/title.mp4
```

![Dark title card: "Parcel Tracker 2.0" springs in, the tagline "Every delivery, live on one map" fades up, and a blue progress bar fills along the bottom](readme-media/parcel-tracker-title.gif)

Output of the first prompt above, captured from a real run of the skill. The MP4 was converted to a GIF at a reduced size and frame rate for this page.

The skill only renders when you ask for it. Otherwise it stops at the Studio preview URL.
