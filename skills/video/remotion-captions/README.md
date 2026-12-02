# remotion-captions

Covers captions in Remotion: transcribing audio with Whisper.cpp, importing `.srt` files, and showing TikTok-style caption pages with the spoken word highlighted. Everything goes through the `Caption` JSON type from `@remotion/captions`.

## Example prompts

- "public/captions.json already has word-level captions in the Remotion Caption format. Show them TikTok-style in my composition, a few words at a time, with the current word highlighted in green."
- "Transcribe public/interview.mp4 with Whisper.cpp and save the result as public/interview.json so I can caption the video."
- "I have subtitles.srt from our editor. Import it into the Remotion project and burn the captions in over the video."

## Example output

The agent adds `@remotion/captions`, puts the caption logic in its own `src/Captions.tsx`, groups words into pages with `createTikTokStyleCaptions()`, and renders each page in a `<Sequence>`:

```tsx
const { pages } = useMemo(() => {
  return createTikTokStyleCaptions({
    captions,
    combineTokensWithinMilliseconds: SWITCH_CAPTIONS_EVERY_MS, // 1200
  });
}, [captions]);
```

![Caption pages such as "Sourdough needs three" and "and a lot of patience." appear in bold white text on a brown background, with the word being spoken turning green](readme-media/sourdough-captions.gif)

Output of the first prompt above, captured from a real run of the skill. The captions JSON was written by hand for this demo (no audio was transcribed), and the backdrop is a plain gradient standing in for the video.
