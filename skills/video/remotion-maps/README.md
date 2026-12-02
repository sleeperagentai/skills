# remotion-maps

Map animations for Remotion videos. The skill picks one technique for the shot (a static map image, Mapbox, MapLibre, MapTiler or CesiumJS) and follows that technique's rules for routes, markers, labels, camera moves and flicker-free rendering.

## Example prompts

- "Animate a flight route from London to Nairobi on a map. Use MapLibre so I don't need an API key, with a dot and label on both cities and a line that draws as the camera follows it."
- "Make a geographic explainer that traces the Yarlung Tsangpo river across the borders it crosses, with country labels, using MapTiler."
- "I want a flight-simulator style flyover through the Alps along the GeoJSON path in `public/route.geojson`."

## Example output

For the first prompt the agent chooses the MapLibre technique: Turf builds the great-circle route and slices it per frame, GeoJSON layers draw the line, dots and labels, and each frame waits for the map to be idle before it is captured.

```tsx
const trace = map.getSource('trace') as GeoJSONSource | undefined;

trace?.setData(getPartialTargetRoute(travelProgress));
map.jumpTo(
  getCameraOptions(map, travelProgress, cameraAltitudeMeters, cameraLatitudeOffset),
);

map.once('idle', () => continueRender(handle));
map.triggerRepaint();
```

```bash
npx remotion render src/index.ts FlightRoute out/flight-route.mp4 --gl=angle --concurrency=1
```

![Political map that starts over London, zooms out across Europe while a black route line draws south-east over the Mediterranean and Africa, then zooms in on a labelled red dot at Nairobi](readme-media/london-nairobi-route.gif)

Output of the first prompt above, captured from a real run of the skill (MapLibre demo tiles, rendered to MP4 and converted to GIF).
