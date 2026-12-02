# spotify

Controls a Spotify account through the Hermes Spotify tools: play, pause, skip, search, queue tracks, manage playlists, save to the library and move playback between devices. Reach for it for any "play this" or "add that to my playlist" request.

## Example prompts

- "Play Kind of Blue by Miles Davis."
- "Add whatever is playing right now to my Late Night Jazz playlist."
- "Make a playlist called Focus 2026 with the last three songs I listened to, then move playback to my kitchen speaker."

## Example output

```text
spotify_search({"query": "miles davis kind of blue", "types": ["album"], "limit": 1})
-> album uri: spotify:album:1weenld61qoidwYuZ1GESA

spotify_playback({"action": "play", "context_uri": "spotify:album:1weenld61qoidwYuZ1GESA"})
-> ok

Playing Kind of Blue by Miles Davis.
```

If no device is active, the agent does not retry. It replies:

```text
Spotify returned "403 Forbidden: No active device found".
Open Spotify on your phone, desktop or the web player, start any track for a second, then ask again.
```

*Illustrative sample, not a recorded run.*
