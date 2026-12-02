# ascii-art

Makes ASCII art in the terminal: large text banners (pyfiglet or the asciified API), cowsay speech bubbles, decorative `boxes` borders, image-to-ASCII conversion, ready-made art from ascii.co.uk, and QR codes or weather via curl. Reach for it when you want a banner for a script or README, or a bit of text art in chat.

## Example prompts

- "Make an ASCII banner that says DEPLOY for the top of my release script. Show me a few fonts so I can pick."
- "Convert `logo.png` to ASCII art, 60 columns wide, and save it as `logo.txt`."
- "Put 'Tests passed' in a cowsay bubble with the tux penguin, inside a stone border."

## Example output

![Terminal showing the word DEPLOY rendered as ASCII banners in the slant, doom and small pyfiglet fonts](readme-media/deploy-banners.png)

Output of the first prompt above, captured from a real run of the skill. The same output as text:

```
$ python3 -m pyfiglet "DEPLOY" -f slant
    ____  __________  __    ______  __
   / __ \/ ____/ __ \/ /   / __ \ \/ /
  / / / / __/ / /_/ / /   / / / /\  /
 / /_/ / /___/ ____/ /___/ /_/ / / /
/_____/_____/_/   /_____/\____/ /_/

$ python3 -m pyfiglet "DEPLOY" -f doom
______ ___________ _     _______   __
|  _  \  ___| ___ \ |   |  _  \ \ / /
| | | | |__ | |_/ / |   | | | |\ V /
| | | |  __||  __/| |   | | | | \ /
| |/ /| |___| |   | |___\ \_/ / | |
|___/ \____/\_|   \_____/\___/  \_/

$ python3 -m pyfiglet "DEPLOY" -f small
 ___  ___ ___ _    _____   __
|   \| __| _ \ |  / _ \ \ / /
| |) | _||  _/ |_| (_) \ V /
|___/|___|_| |____\___/ |_|
```
