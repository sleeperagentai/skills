# remotion-render

Exports a Remotion composition from the command line: `npx remotion render` for a video, `npx remotion still` for a single frame. It also covers the flags needed for videos with a transparent background (ProRes 4444 or VP9 WebM).

## Example prompts

- "Render the LaunchTitle composition to `out/launch-title.mp4`."
- "Export my `LowerThird` composition with a transparent background so I can drop it into Final Cut."
- "Save frame 100 of LaunchTitle as a PNG, I need a thumbnail."

## Example output

```text
$ npx remotion render src/index.ts LaunchTitle out/launch-title.mp4
Bundling 100%
Getting composition
Composition          LaunchTitle
Codec                h264
Output               out/launch-title.mp4
Concurrency          4x
Rendered 150/150
Encoded 150/150
+                    out/launch-title.mp4 221.7 kB
```

Output of the first prompt above, from a real run (progress lines trimmed).

For the second prompt the agent uses the transparent ProRes settings instead:

```bash
npx remotion render --image-format=png --pixel-format=yuva444p10le --codec=prores --prores-profile=4444 src/index.ts LowerThird out/lower-third.mov
```

For the third:

```bash
npx remotion still src/index.ts LaunchTitle out/thumbnail.png --frame=100
```
