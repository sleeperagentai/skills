# pixel-art

Converts any image into retro pixel art using era presets (NES, Game Boy, PICO-8, C64, arcade, SNES and more), and can animate the result into a short MP4 or GIF with scene effects such as rain, snow, stars or fireflies. Reach for it when you want a photo or illustration restyled as a sprite, poster or looping retro scene.

## Example prompts

- "Turn ~/Pictures/cabin.png into NES-style pixel art, then animate it with the night scene and give me a GIF."
- "Make a Game Boy version of my avatar at ./me.jpg, just the still image."
- "Convert cover.png to PICO-8 colours with 6px blocks and add falling snow for a 6 second loop."

## Example output

The agent runs the two bundled scripts:

```bash
python scripts/pixel_art.py cabin.png cabin_nes.png --preset nes
python scripts/pixel_art_video.py cabin_nes.png cabin_night.mp4 --scene night --duration 4 --seed 42 --gif
```

Source image (left) and the `nes` preset result (right):

![A flat illustration of a cabin by a lake under a full moon, next to the same scene converted to chunky dithered NES-palette pixel art](readme-media/cabin-nes-before-after.png)

The `night` scene animation, with twinkling stars, fireflies and drifting leaves:

![Looping pixel-art animation of the cabin scene with stars twinkling and fireflies drifting](readme-media/cabin-nes-night.gif)

Output of the first prompt above, captured from a real run of the skill. The source picture is a small illustration drawn for this example.
