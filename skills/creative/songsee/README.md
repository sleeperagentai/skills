# songsee

Renders spectrograms and other audio feature images (mel, chroma, MFCC, loudness, tempogram and more) from an audio file using the `songsee` CLI. Reach for it when you want to look at a track: compare two renders, debug a synth patch or document an audio pipeline.

## Example prompts

- "Make a mel spectrogram of ./mixes/demo-v3.mp3 in the magma palette and save it as demo-v3-mel.png."
- "Give me one image with spectrogram, chroma, loudness and tempogram panels for intro.wav."
- "Show me just the 8 seconds starting at 0:42 of podcast.mp3, limited to 80 to 8000 Hz, so I can see the hum."

## Example output

```text
$ songsee ./mixes/demo-v3.mp3 --viz mel --style magma --width 1600 --height 600 -o demo-v3-mel.png

Saved demo-v3-mel.png: a 1600x600 mel spectrogram of the full track.
Time runs left to right, frequency bottom to top, brighter means louder.

For a multi-panel grid of the same file:
$ songsee ./mixes/demo-v3.mp3 --viz spectrogram,mel,chroma,loudness -o demo-v3-grid.png
```

*Illustrative sample, not a recorded run.*

No image: running this skill needs the `songsee` command line tool (installed with `go install`), which is not present on the machine where these READMEs were generated.
