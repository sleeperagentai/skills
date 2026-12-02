# pokemon-player

Plays Pokemon (Red, Blue, Yellow, FireRed and similar) in a headless emulator through the `pokemon-agent` HTTP server, combining RAM state with screenshots to decide each move. Reach for it when you have your own ROM file and want an agent to play, save and resume a game while you watch on a dashboard.

## Example prompts

- "Play Pokemon Red from roms/pokemon_red.gb. Pick Squirtle and get as far as delivering Oak's Parcel."
- "Resume my save before_brock and beat the Pewter gym."
- "Save the game as mt_moon_entrance and stop playing."

## Example output

```text
$ pokemon-agent serve --rom roms/pokemon_red.gb --port 9876 &
GET /health                -> ok
Dashboard: https://<random>.lhr.life/dashboard/

Turn 1
  GET /state               -> Pallet Town, player (5, 6), no battle, dialog open
  GET /screenshot          -> vision: "Oak's lab, three Poke Balls on the table to the right"
  POST /action             ["hold_b_120", "press_a"]            # clear dialog
Turn 2
  POST /action             ["walk_right", "walk_right", "walk_up", "press_a"]
  GET /screenshot          -> vision: "Prompt: 'So! You want the water POKEMON, SQUIRTLE?'"
  POST /action             ["press_a", "a_until_dialog_end"]
Turn 3
  GET /state               -> party: SQUIRTLE Lv5 HP 20/20, rival battle starting
  POST /save               {"name": "got_squirtle"}

Memory
  PKM:TEAM       Squirtle Lv5, Tackle + Tail Whip
  PKM:OBJECTIVE  Get Parcel from Viridian Mart
  PKM:PROGRESS   Chose starter, rival battle next

Game saved as got_squirtle! Say 'play pokemon' to resume.
```

The loop is observe, decide, act 2 to 4 steps, verify with a screenshot, and save every 15 to 20 turns and before any risky fight.

*Illustrative sample, not a recorded run.* Running it needs a ROM file that you supply; the skill never downloads one.
