# remotion-multimedia

Recipes for reading media files with Mediabunny, the multimedia library Remotion uses: get the duration of an audio or video file and the width and height of a video. Reach for it when a composition has to size or time itself from an asset.

## Example prompts

- "Write a script that prints the duration and dimensions of `intro.mp4` using Mediabunny."
- "Set the duration of my `Podcast` composition to the length of `public/episode-12.mp3`."
- "Make the composition the same width and height as the video at https://remotion.media/video.mp4."

## Example output

```js
// get-video-info.mjs
import {Input, ALL_FORMATS, FilePathSource} from 'mediabunny';

export const getVideoInfo = async (path) => {
  const input = new Input({
    formats: ALL_FORMATS,
    source: new FilePathSource(path),
  });

  const durationInSeconds = await input.computeDuration();
  const videoTrack = await input.getPrimaryVideoTrack();
  if (!videoTrack) {
    throw new Error('No video track found');
  }

  return {
    durationInSeconds,
    width: videoTrack.displayWidth,
    height: videoTrack.displayHeight,
  };
};

console.log(await getVideoInfo(process.argv[2]));
```

```text
$ node get-video-info.mjs intro.mp4
{ durationInSeconds: 5, width: 1280, height: 720 }
```

Output of the first prompt above, from a real run.

For a URL or a file in `public/`, the same code takes `new UrlSource(src)`, with the path wrapped in `staticFile()` inside Remotion.
