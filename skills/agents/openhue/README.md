# openhue

Controls Philips Hue lights, rooms and scenes from the terminal with the OpenHue CLI, through a Hue Bridge on the local network. Reach for it to switch lights, set brightness, colour or colour temperature, or apply a scene.

## Example prompts

- "Movie mode: dim the Living Room to 10% and turn the Office and Bedroom off."
- "Set the Bedroom Lamp to a warm white at half brightness."
- "Which scenes do I have? Apply Concentrate in the Office."

## Example output

```text
$ openhue get room
  Bedroom, Living Room, Office        # names are case-sensitive, so check first

$ openhue set room "Living Room" --on --brightness 10
$ openhue set room "Office" --off
$ openhue set room "Bedroom" --off

Done. Living Room is on at 10%, Office and Bedroom are off.
```

Other commands the skill uses:

```bash
openhue set light "Bedroom Lamp" --on --brightness 50 --temperature 450   # warm, 153-500 mirek
openhue set light "Bedroom Lamp" --on --rgb "#FF5500"                     # colour bulbs only
openhue set scene "Concentrate" --room "Office"
```

*Illustrative sample, not a recorded run.* Running it needs a Hue Bridge on the same network, paired once by pressing its button.
