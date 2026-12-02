# remotion-studio

Starts Remotion Studio, the browser preview for a Remotion project, without opening a window, and reports the URL. Reach for it when you want to look at a composition, scrub its timeline or check an edit before rendering.

## Example prompts

- "Start the Remotion Studio for this project and give me the link to the LaunchTitle composition."
- "Preview my video on port 3005 with verbose logging, I think an asset is failing to load."
- "Port 3000 is taken by a Studio from another checkout. Start a second one for this project."

## Example output

```text
$ npx remotion studio src/index.ts --no-open --port=3477
Server ready - Local: http://localhost:3477, Network: http://192.168.64.2:3477
Building...
Built in 1160ms
```

The agent replies with the composition URL, `http://localhost:3477/LaunchTitle`. Opened in a browser:

![Remotion Studio showing the LaunchTitle composition: an "Orbit 2.0" title card in the preview, the composition list on the left and a timeline with Scene, Eyebrow, Title and Subtitle layers](readme-media/studio-preview.png)

Output of the first prompt above, captured from a real run of the skill.
